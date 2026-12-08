# Running a Weekly Job on EC2 Without Anyone Touching It

This repo documents one problem and how to solve it: a long job that has to run
once a week on an EC2 instance, without anyone starting it, watching it or
switching the server off afterwards. The server starts itself on Monday
morning, does the work, and switches itself off, so you only pay for the hours
it actually runs.

The repo has four parts:

| File | What is in it |
|---|---|
| `README.md` (this file) | The problem, the possible solutions, the chosen solution, and the AWS services and tools used |
| [`docs/console-steps.md`](docs/console-steps.md) | The whole setup done by clicking through the AWS Console |
| [`docs/cli-steps.md`](docs/cli-steps.md) | The same setup done with the AWS CLI, so it can be repeated |
| [`images/weekly-scraper-flowchart.png`](images/weekly-scraper-flowchart.png) | A flowchart of what happens every Monday, from the schedule firing to the server stopping, and how the AWS pieces connect |

All names, IDs, IPs and the account number in this repo are placeholders. The
IPs use `203.0.113.x`, a range kept for documentation. The instance ID is
`i-0123456789abcdef0` and the account is `111122223333`.

## The problem

The job is a set of 15 web scrapers written in Python and Playwright, so each
one drives a real Chromium browser. They run one after another from a single
shell script, `run_all.sh`, and a full run takes five to six hours. The data is
needed once a week, so the run happens every Monday.

The scrapers live on an EC2 instance, a `t3.xlarge` in the Mumbai region
(`ap-south-1`). Run by hand, the Monday routine looks like this: start the
instance from the console, SSH in, start the run, wait most of the day for it to
finish, then stop the instance. If nobody does it, the run does not happen. If
someone forgets to stop the instance afterwards, it keeps running and billing
for nothing.

The goal is to take the person out of the loop. The job should start on time
every Monday, the server should switch off as soon as the job is done, and it
should cost as little as possible the rest of the week.

A few things make this less simple than it sounds.

1. **The job is long.** Five to six hours rules out AWS Lambda straight away,
   because a Lambda function is stopped after 15 minutes.
2. **The job needs a full browser and files on disk.** Chromium, its system
   libraries, Python packages, input files and output folders all live on that
   server. Moving it all somewhere else is a project of its own.
3. **The job needs a fixed public IP.** The scrapers pull their list of target
   sites from a third-party API that only accepts calls from an allowlisted IP.
   A normal EC2 public IP changes every time the instance is stopped and
   started, so the allowlist would break every week.
4. **The server must not delete itself.** If the instance shuts itself down
   from inside, EC2 either stops it or terminates it, depending on a setting. If
   that setting is wrong, the first Monday run would wipe the server.

## Possible solutions

| Option | Why it does or does not fit |
|---|---|
| Lambda | Out. The 15 minute limit is far shorter than a 5-6 hour run, and packaging Chromium into Lambda is painful. |
| ECS Fargate scheduled task | A good fit later, but not now. It means putting the scrapers into a container first. It also gets a new public IP on every run, and a fixed IP for Fargate needs a NAT gateway, which costs more per month than this whole server. |
| Leave the server on 24x7 with a cron job | Works, but costs about $130 a month for a machine that is busy 6 hours a week. |
| **Keep the EC2 instance, start and stop it on a schedule** | Chosen. The code stays exactly where it is, nothing is containerised, and you only pay for compute while the job runs. |

Fargate stays a sensible next step once the scrapers are in a container.

## The solution

![Weekly Monday scraper workflow](images/weekly-scraper-flowchart.png)

The solution has two halves. One lives outside the server and decides *when*
it runs. The other lives inside the server and decides *what* happens once it
is up.

**Outside the server: EventBridge Scheduler.** Two schedules:

- `scraper-start-monday` fires at 06:00 every Monday (India time) and calls the
  EC2 `StartInstances` API for this one instance.
- `scraper-stop-monday-cap` fires at 16:00 on Monday and calls `StopInstances`.
  This is a safety cap. In a normal week the server has already switched itself
  off by then and the call does nothing. If a scraper hangs, this makes sure the
  instance is not billed for the rest of the week.

The schedules call EC2 directly. There is no Lambda function in the middle,
because EventBridge Scheduler can call almost any AWS API by itself.

Both schedules use one IAM role. The role can do exactly two things,
`ec2:StartInstances` and `ec2:StopInstances`, and only on this one instance.
Its trust policy lets only the EventBridge Scheduler service in your own account
use it. Create this role in IAM before creating the schedules: calling
`StartInstances` uses the Scheduler's "All APIs" (universal) target, and for
that target the Scheduler console cannot create the role for you. The steps are
in [`docs/console-steps.md`](docs/console-steps.md).

**Inside the server: a systemd service.** A unit called
`weekly-scraper.service` is enabled to start at boot. When the instance comes
up, systemd waits for the network, then runs `run_all.sh`. When the script
ends, whether it passed or failed, systemd runs `shutdown -h +2`, and the
operating system powers off two minutes later. Because the instance's shutdown
behaviour is set to **Stop**, powering off from inside puts it in the stopped
state, not terminated.

The unit has one more important line: `ConditionPathExists=!/etc/skip-scraper`.
If that file exists, the run does not start at boot. Without it, anyone who
starts the server on another day to look at logs or fix something would set off
a full six-hour run and then have the server shut down underneath them. So the
rule is: touch the file before working on the box by hand, and remove it when
you are done. If a Monday ever produces no data, check for this file first.

**A fixed IP: an Elastic IP.** To keep the same public IP across every stop and
start, an Elastic IP is allocated and attached to the instance. That is the
address you give to the API provider for their allowlist.

### How it was tested

First the systemd unit is tested on its own, with `ExecStart` pointed at
`sleep 120` instead of the real script. That proves the instance boots, the
unit runs and ends, and the instance stops by itself, in a few minutes instead
of six hours. Then the real command goes back in.

Next the schedules are tested end to end. Set the start schedule to fire a few
minutes ahead and the stop schedule a few minutes after that. The start
schedule fires and the instance goes from stopped to running, then the stop
schedule fires and stops it. Finally both schedules go back to their Monday
times, with the real `run_all.sh` in the unit.

### Cost

Rough numbers for Mumbai, on-demand pricing. Check Cost Explorer for real ones.

| Item | Per month |
|---|---|
| `t3.xlarge` running about 6 hours every Monday (about 26 hours a month) | about $5 |
| 38 GB EBS disk, billed even while stopped | about $3.50 |
| Elastic IP, billed every hour including while stopped | about $3.65 |
| EventBridge Scheduler (about 9 calls a month, well inside the free tier) | $0 |
| IAM role | $0 |
| **Total** | **about $12-13** |

The same instance left on all month would be about $130.

## AWS services and tools used

**Amazon EC2.** The virtual server that runs the scrapers. The important
setting here is the *instance-initiated shutdown behaviour*, which decides what
happens when the operating system shuts itself down: Stop keeps the server and
its disk, Terminate deletes it. It must be Stop. A stopped instance costs
nothing for CPU and memory; you still pay for its disk.

**Amazon EBS.** The disk attached to the instance. It keeps the code, the
browser and the output files between runs, and it is billed whether the
instance is running or stopped.

**Elastic IP.** A static public IPv4 address that belongs to your account
until you release it. Attached to an instance, it stays the same through every
stop and start, which is what an IP allowlist needs.

**Amazon EventBridge Scheduler.** A managed scheduler that runs a target on a
cron or rate expression, in the time zone you pick. Its universal targets can
call almost any AWS API directly, so it can start and stop an EC2 instance
without a Lambda function. It also has retries built in if a call fails.

**AWS IAM.** Controls who can do what. Here it is one role with two parts: a
*trust policy*, which says only EventBridge Scheduler in this account may use
the role, and a *permission policy*, which says the role may only start and
stop this one instance.

**AWS CloudTrail.** Records every API call made in the account. It is the
quickest way to prove that the scheduler, and not a person, started and stopped
the instance.

**systemd.** The service manager on Ubuntu. A unit file tells it to run the
job at boot, to wait for the network first, to skip the run if a switch file
exists, and to shut the machine down once the job ends.

**AWS CLI.** Everything done in the console can also be done from the command
line. `docs/cli-steps.md` has the full set of commands.
