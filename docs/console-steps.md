# Setup Using the AWS Console

This is the whole setup done by clicking through the AWS Console. The order
matters a little: the server side goes first, so that by the time a
schedule starts the instance, the instance knows what to do and knows to switch
itself off.

Every step is done in the region the instance lives in. This guide uses Asia
Pacific (Mumbai), `ap-south-1`. Check the region picker in the top right before each
part, because EventBridge schedules are regional too.

Placeholders used below:

| Placeholder | Meaning |
|---|---|
| `i-0123456789abcdef0` | The instance ID |
| `111122223333` | The AWS account ID |
| `203.0.113.10` | The Elastic IP |
| `/home/ubuntu/scrapers` | The folder where the job's code lives |

## Part 1: Make the instance stop, not terminate, when it shuts itself down

1. Open **EC2**, then **Instances**.
2. Tick the instance.
3. Click **Actions**, then **Instance settings**, then **Change shutdown
   behavior**.
4. Set **Shutdown behavior** to **Stop**.
5. Click **Save**.

This is the most important click in the whole setup. If it is left on
Terminate, the first time the job ends and the server shuts itself down, AWS
deletes the instance.

## Part 2: Give the instance a fixed public IP

1. In **EC2**, open **Network & Security**, then **Elastic IPs**.
2. Click **Allocate Elastic IP address**.
3. Leave **Amazon's pool of IPv4 addresses** selected and the network border
   group as the region. Add a tag `Name = weekly-scraper-ip` if you like.
4. Click **Allocate**. Note the new IP, for example `203.0.113.10`.
5. With the new IP selected, click **Actions**, then **Associate Elastic IP
   address**.
6. **Resource type**: Instance. **Instance**: pick `i-0123456789abcdef0`.
   **Private IP address**: pick the instance's private IP.
7. Click **Associate**.

From now on SSH to the instance on the Elastic IP. The old public IP is gone.

The Elastic IP is billed every hour, also while the instance is stopped, so
release it if this setup is ever removed.

## Part 3: The systemd service on the instance

SSH to the instance.

**Command:**

```bash
ssh -i ~/.ssh/my-key.pem ubuntu@203.0.113.10
```

Before anything else, create the skip switch. While this file exists, the
service will not start a run at boot, so nothing can start a run while you set
things up.

**Command:**

```bash
sudo touch /etc/skip-scraper
```

Create the unit file.

**Command:**

```bash
sudo nano /etc/systemd/system/weekly-scraper.service
```

Put this in it:

```ini
[Unit]
Description=Weekly scraper run, then power off
After=network-online.target
Wants=network-online.target
ConditionPathExists=!/etc/skip-scraper

[Service]
Type=exec
User=ubuntu
WorkingDirectory=/home/ubuntu/scrapers
Environment=PYTHONPATH=/home/ubuntu/.local/lib/python3.12/site-packages
LimitNOFILE=65536
ExecStartPre=-/usr/bin/pkill -f "[c]hromium"
ExecStart=/bin/bash ./run_all.sh --no-email
ExecStopPost=+/sbin/shutdown -h +2

[Install]
WantedBy=multi-user.target
```

What each line is for:

- `After=` and `Wants=network-online.target` make systemd wait until the
  network is really up. The scrapers are useless without it.
- `ConditionPathExists=!/etc/skip-scraper` is the safety switch. The `!` means
  "only run if this file does *not* exist".
- `Type=exec` means systemd treats the service as started as soon as the script
  is launched, so the boot is not held up for six hours waiting on it.
- `User=ubuntu` runs the job as the normal user, not as root.
- `Environment=` and `LimitNOFILE=` set what the job needs: where the Python
  packages live, and a higher open-file limit, which Chromium needs.
- `ExecStartPre=-/usr/bin/pkill ...` kills any Chromium left over from a
  crashed run. The `-` means "don't fail if there was nothing to kill". The
  `[c]` trick stops `pkill` from matching its own command line.
- `ExecStart=` is the real job.
- `ExecStopPost=+/sbin/shutdown -h +2` runs after the job ends, whether it
  passed or failed, and powers off two minutes later. The `+` runs this one line
  as root, because the `ubuntu` user cannot shut the machine down. The two
  minutes give someone who happens to be logged in time to cancel it with
  `sudo shutdown -c`.

### Test the shutdown path with a dummy job first

Do not test with the real script. A full run takes about six hours. Point the
unit at a two-minute sleep instead.

Edit the unit and change only the `ExecStart` line to:

```ini
ExecStart=/bin/sleep 120
```

Then reload systemd, remove the skip switch for the test, and start the unit by
hand.

**Command:**

```bash
sudo systemctl daemon-reload
sudo rm /etc/skip-scraper
sudo systemctl start weekly-scraper.service
systemctl status weekly-scraper.service --no-pager
```

**Output:**

```text
● weekly-scraper.service - Weekly scraper run, then power off
     Loaded: loaded (/etc/systemd/system/weekly-scraper.service; disabled; preset: enabled)
     Active: active (running) since Wed 2026-12-02 12:20:04 IST; 3s ago
   Main PID: 2741 (sleep)
      Tasks: 1 (limit: 18964)
     Memory: 220.0K
        CPU: 2ms
     CGroup: /system.slice/weekly-scraper.service
             └─2741 /bin/sleep 120
```

About two minutes later the sleep ends, the shutdown is scheduled, and the SSH
session prints a broadcast message. Two minutes after that the connection drops.
In the console the instance goes to **Stopping**, then **Stopped**. That proves
the instance stops itself and is not terminated.

Start the instance again from the console, SSH back in, put the skip switch
back, and put the real `ExecStart` line back:

```ini
ExecStart=/bin/bash ./run_all.sh --no-email
```

Then enable the unit so it starts at every boot.

**Command:**

```bash
sudo touch /etc/skip-scraper
sudo systemctl daemon-reload
sudo systemctl enable weekly-scraper.service
```

**Output:**

```text
Created symlink /etc/systemd/system/multi-user.target.wants/weekly-scraper.service → /etc/systemd/system/weekly-scraper.service.
```

Leave the skip switch in place for now. It comes out at the very end.

## Part 4: The IAM role for the schedules

The Scheduler console can create a role by itself for many targets, but not for
the "All APIs" universal target that `StartInstances` uses. So the role is made
by hand.

### 4a. Create the role

1. Open **IAM**, then **Roles**, then **Create role**.
2. **Trusted entity type**: Custom trust policy.
3. Paste this trust policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "scheduler.amazonaws.com" },
      "Action": "sts:AssumeRole",
      "Condition": {
        "StringEquals": { "aws:SourceAccount": "111122223333" }
      }
    }
  ]
}
```

The `aws:SourceAccount` condition means only schedules in your own account can
use this role.

4. Click **Next**. Do not attach any managed policy. Click **Next** again.
5. **Role name**: `scheduler-weekly-scraper-ec2`.
6. Click **Create role**.

### 4b. Add the permission

1. Open the new role.
2. On the **Permissions** tab, click **Add permissions**, then **Create inline
   policy**.
3. Switch to **JSON** and paste:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ec2:StartInstances",
        "ec2:StopInstances"
      ],
      "Resource": "arn:aws:ec2:ap-south-1:111122223333:instance/i-0123456789abcdef0"
    }
  ]
}
```

4. Click **Next**. **Policy name**: `start-stop-weekly-scraper`.
5. Click **Create policy**.

One role is used by both schedules.

If the instance's EBS volume is encrypted with a customer managed KMS key, the
role also needs `kms:CreateGrant` on that key, or the start call fails. With
the default AWS managed key this is not needed.

## Part 5: The start schedule

1. Open **Amazon EventBridge**, then **Scheduler**, then **Schedules**.
2. Click **Create schedule**.
3. **Schedule name**: `scraper-start-monday`. Leave the group as `default`.
4. **Occurrence**: Recurring schedule. **Schedule type**: Cron-based schedule.
5. **Cron expression**: `0 6 ? * MON *`. That is 06:00 every Monday.
6. **Flexible time window**: Off.
7. **Timeframe**: set **Time zone** to `(UTC+05:30) Asia/Calcutta`. Leave start
   and end dates empty.
8. Click **Next**.
9. **Target detail**: choose **All APIs**. Search for and pick **Amazon EC2**,
   then pick the **StartInstances** API.
10. **Input**:

```json
{
  "InstanceIds": ["i-0123456789abcdef0"]
}
```

11. Click **Next**.
12. **Action after schedule completion**: NONE.
13. **Retry policy**: leave it on, with the default retry settings.
14. **Permissions**: choose **Use existing role** and pick
    `scheduler-weekly-scraper-ec2`.
15. Click **Next**, check the summary, click **Create schedule**.

## Part 6: The safety stop schedule

Repeat Part 5 with these changes:

| Field | Value |
|---|---|
| Schedule name | `scraper-stop-monday-cap` |
| Cron expression | `0 16 ? * MON *` |
| API | **StopInstances** |
| Input | the same JSON as the start schedule |
| Role | the same `scheduler-weekly-scraper-ec2` |

16:00 is ten hours after the start. A normal run is done in six, so in a normal
week the instance is already stopped and this call changes nothing. It only
matters when a scraper hangs.

## Part 7: Test the schedules end to end

The unit is still pointed at the real script, and the skip switch is still
there, so this test only checks that the schedules can start and stop the
instance. It will not set off a real run.

1. Stop the instance from the console and wait for **Stopped**.
2. Edit `scraper-start-monday`. Change it to a **One-time schedule** a few
   minutes from now, or change the cron to the current day and a time a few
   minutes ahead. Save.
3. Do the same for `scraper-stop-monday-cap`, about eight minutes after the
   start time.
4. Watch **EC2 > Instances**. At the start time the instance should go to
   **Pending**, then **Running**. At the stop time it should go to
   **Stopping**, then **Stopped**.
5. To prove it was the scheduler and not a person, open **CloudTrail**, then
   **Event history**. Filter by **Event name** = `StartInstances`. The event's
   user name is the role session from `scheduler-weekly-scraper-ec2`, and the
   source is the Scheduler service.
6. Put both schedules back to `0 6 ? * MON *` and `0 16 ? * MON *`, recurring,
   Asia/Calcutta time zone.

## Part 8: Go live

Start the instance one last time from the console, SSH in, and remove the skip
switch. Then stop the instance.

**Command:**

```bash
sudo rm /etc/skip-scraper
ls /etc/skip-scraper
```

**Output:**

```text
ls: cannot access '/etc/skip-scraper': No such file or directory
```

That is it. From the next Monday the schedule starts the instance, the unit runs
the job, and the instance switches itself off.

## Day-to-day use

**Working on the server on any other day.** Starting the instance by hand also
starts the run, because the unit runs at every boot. So as soon as you are
logged in, stop the run, cancel the power-off it schedules, and put the skip
switch in place while you work:

**Command:**

```bash
sudo systemctl stop weekly-scraper.service
sudo shutdown -c
sudo touch /etc/skip-scraper
```

When you are done, remove the switch before you stop the instance, or next
Monday's run will be skipped:

**Command:**

```bash
sudo rm /etc/skip-scraper
sudo shutdown -h now
```

**Skipping one Monday.** Start the instance, touch `/etc/skip-scraper`, stop
it. Remove the file the following week. Or simply disable the start schedule in
the Scheduler console for that week.

**A Monday produced no data.** Check the skip switch first, then the journal:

**Command:**

```bash
journalctl -u weekly-scraper.service -b -1 --no-pager | tail -n 20
```

`-b -1` means the previous boot, because the box has been stopped and started
since. If the switch was left behind, you will see:

**Output:**

```text
Dec 07 06:01:12 ip-172-31-5-20 systemd[1]: weekly-scraper.service - Weekly scraper run, then power off was skipped because of an unmet condition check (ConditionPathExists=!/etc/skip-scraper).
```
