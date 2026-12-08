# Setup Using the AWS CLI

This is the same setup as the console guide, with every AWS step written as an
AWS CLI command so it can be repeated. Everything in the console guide can be
done here except the systemd part, which is done on the server itself and is the
same either way.

A note on how to read this: a block marked **Command** is what you type. A block
marked **Output** is what the CLI prints back, so you know what to expect. The
outputs here are written by hand in the CLI's real format with placeholder
values; your IDs and timestamps will be different. Commands that print nothing
on success have no output block.

You need AWS CLI v2 and a profile with enough rights to change EC2, IAM and
EventBridge Scheduler.

## Variables

Set every value once so the commands below can be copied as they are.

**Command:**

```bash
export AWS_REGION="ap-south-1"
ACCOUNT_ID="111122223333"
INSTANCE_ID="i-0123456789abcdef0"
ROLE_NAME="scheduler-weekly-scraper-ec2"
POLICY_NAME="start-stop-weekly-scraper"
TZ_NAME="Asia/Kolkata"
```

Check you are in the right account before changing anything.

**Command:**

```bash
aws sts get-caller-identity --query Account --output text
```

**Output:**

```text
111122223333
```

## Step 1: Shutdown behaviour = stop

**Command:**

```bash
aws ec2 modify-instance-attribute \
  --instance-id "$INSTANCE_ID" \
  --instance-initiated-shutdown-behavior Value=stop
```

Confirm it took.

**Command:**

```bash
aws ec2 describe-instance-attribute \
  --instance-id "$INSTANCE_ID" \
  --attribute instanceInitiatedShutdownBehavior
```

**Output:**

```text
{
    "InstanceId": "i-0123456789abcdef0",
    "InstanceInitiatedShutdownBehavior": {
        "Value": "stop"
    }
}
```

## Step 2: Elastic IP

Allocate the address.

**Command:**

```bash
aws ec2 allocate-address \
  --domain vpc \
  --tag-specifications 'ResourceType=elastic-ip,Tags=[{Key=Name,Value=weekly-scraper-ip}]'
```

**Output:**

```text
{
    "AllocationId": "eipalloc-0abc1234def567890",
    "PublicIpv4Pool": "amazon",
    "NetworkBorderGroup": "ap-south-1",
    "Domain": "vpc",
    "PublicIp": "203.0.113.10"
}
```

Attach it to the instance.

**Command:**

```bash
ALLOC_ID="eipalloc-0abc1234def567890"

aws ec2 associate-address \
  --instance-id "$INSTANCE_ID" \
  --allocation-id "$ALLOC_ID"
```

**Output:**

```text
{
    "AssociationId": "eipassoc-0123abcd4567ef890"
}
```

Check the instance now reports the Elastic IP.

**Command:**

```bash
aws ec2 describe-instances \
  --instance-ids "$INSTANCE_ID" \
  --query 'Reservations[0].Instances[0].PublicIpAddress' \
  --output text
```

**Output:**

```text
203.0.113.10
```

## Step 3: The systemd service

This part happens on the server, not through the AWS CLI. Follow Part 3 of
[`console-steps.md`](console-steps.md): create `/etc/skip-scraper`, write
`/etc/systemd/system/weekly-scraper.service`, test it with `sleep 120`, put the
real `ExecStart` back, and `systemctl enable` it.

If you prefer to write the unit from your laptop without opening an editor on
the box, this does the same thing in one go:

**Command:**

```bash
ssh -i ~/.ssh/my-key.pem ubuntu@203.0.113.10 'sudo tee /etc/systemd/system/weekly-scraper.service >/dev/null' <<'EOF'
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
EOF
```

## Step 4: IAM role for the schedules

Write the trust policy. It lets only EventBridge Scheduler in this account take
on the role.

**Command:**

```bash
cat > trust-policy.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "scheduler.amazonaws.com" },
      "Action": "sts:AssumeRole",
      "Condition": {
        "StringEquals": { "aws:SourceAccount": "${ACCOUNT_ID}" }
      }
    }
  ]
}
EOF
```

Create the role.

**Command:**

```bash
aws iam create-role \
  --role-name "$ROLE_NAME" \
  --assume-role-policy-document file://trust-policy.json \
  --description "Lets EventBridge Scheduler start and stop the weekly scraper instance"
```

**Output:**

```text
{
    "Role": {
        "Path": "/",
        "RoleName": "scheduler-weekly-scraper-ec2",
        "RoleId": "AROAEXAMPLEROLEID1234",
        "Arn": "arn:aws:iam::111122223333:role/scheduler-weekly-scraper-ec2",
        "CreateDate": "2026-12-02T06:45:10+00:00",
        "AssumeRolePolicyDocument": {
            "Version": "2012-10-17",
            "Statement": [
                {
                    "Effect": "Allow",
                    "Principal": {
                        "Service": "scheduler.amazonaws.com"
                    },
                    "Action": "sts:AssumeRole",
                    "Condition": {
                        "StringEquals": {
                            "aws:SourceAccount": "111122223333"
                        }
                    }
                }
            ]
        }
    }
}
```

Write the permission policy. It allows only start and stop, and only on this one
instance.

**Command:**

```bash
cat > start-stop-policy.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ec2:StartInstances",
        "ec2:StopInstances"
      ],
      "Resource": "arn:aws:ec2:${AWS_REGION}:${ACCOUNT_ID}:instance/${INSTANCE_ID}"
    }
  ]
}
EOF
```

Attach it to the role as an inline policy.

**Command:**

```bash
aws iam put-role-policy \
  --role-name "$ROLE_NAME" \
  --policy-name "$POLICY_NAME" \
  --policy-document file://start-stop-policy.json
```

Keep the role ARN for the schedules.

**Command:**

```bash
ROLE_ARN=$(aws iam get-role --role-name "$ROLE_NAME" --query Role.Arn --output text)
echo "$ROLE_ARN"
```

**Output:**

```text
arn:aws:iam::111122223333:role/scheduler-weekly-scraper-ec2
```

A new role can take a few seconds to be usable everywhere. If the next step
fails with an error saying the role cannot be assumed, wait ten seconds and run
it again.

## Step 5: The start schedule

The target ARN `arn:aws:scheduler:::aws-sdk:ec2:startInstances` is the
universal target: EventBridge Scheduler calls the EC2 `StartInstances` API
directly. The `Input` is the API's request body as a JSON string.

**Command:**

```bash
aws scheduler create-schedule \
  --name scraper-start-monday \
  --schedule-expression "cron(0 6 ? * MON *)" \
  --schedule-expression-timezone "$TZ_NAME" \
  --flexible-time-window Mode=OFF \
  --target "{
    \"Arn\": \"arn:aws:scheduler:::aws-sdk:ec2:startInstances\",
    \"RoleArn\": \"${ROLE_ARN}\",
    \"Input\": \"{\\\"InstanceIds\\\":[\\\"${INSTANCE_ID}\\\"]}\",
    \"RetryPolicy\": {\"MaximumEventAgeInSeconds\": 86400, \"MaximumRetryAttempts\": 185}
  }"
```

**Output:**

```text
{
    "ScheduleArn": "arn:aws:scheduler:ap-south-1:111122223333:schedule/default/scraper-start-monday"
}
```

## Step 6: The safety stop schedule

Same thing, ten hours later, calling `stopInstances`.

**Command:**

```bash
aws scheduler create-schedule \
  --name scraper-stop-monday-cap \
  --schedule-expression "cron(0 16 ? * MON *)" \
  --schedule-expression-timezone "$TZ_NAME" \
  --flexible-time-window Mode=OFF \
  --target "{
    \"Arn\": \"arn:aws:scheduler:::aws-sdk:ec2:stopInstances\",
    \"RoleArn\": \"${ROLE_ARN}\",
    \"Input\": \"{\\\"InstanceIds\\\":[\\\"${INSTANCE_ID}\\\"]}\",
    \"RetryPolicy\": {\"MaximumEventAgeInSeconds\": 86400, \"MaximumRetryAttempts\": 185}
  }"
```

**Output:**

```text
{
    "ScheduleArn": "arn:aws:scheduler:ap-south-1:111122223333:schedule/default/scraper-stop-monday-cap"
}
```

Read one back to check it was stored the way you meant.

**Command:**

```bash
aws scheduler get-schedule --name scraper-start-monday \
  --query '{Name:Name,State:State,Expr:ScheduleExpression,TZ:ScheduleExpressionTimezone,Target:Target.Arn}'
```

**Output:**

```text
{
    "Name": "scraper-start-monday",
    "State": "ENABLED",
    "Expr": "cron(0 6 ? * MON *)",
    "TZ": "Asia/Kolkata",
    "Target": "arn:aws:scheduler:::aws-sdk:ec2:startInstances"
}
```

## Step 7: Test end to end

Stop the instance first.

**Command:**

```bash
aws ec2 stop-instances --instance-ids "$INSTANCE_ID"
aws ec2 wait instance-stopped --instance-ids "$INSTANCE_ID"
```

**Output:**

```text
{
    "StoppingInstances": [
        {
            "InstanceId": "i-0123456789abcdef0",
            "CurrentState": {
                "Code": 64,
                "Name": "stopping"
            },
            "PreviousState": {
                "Code": 16,
                "Name": "running"
            }
        }
    ]
}
```

Make two throwaway one-time schedules a few minutes ahead, rather than editing
the real ones. `at()` takes a time in the schedule's own time zone.

**Command:**

```bash
START_AT=$(TZ="$TZ_NAME" date -d '+5 minutes' +%Y-%m-%dT%H:%M:00)
STOP_AT=$(TZ="$TZ_NAME" date -d '+13 minutes' +%Y-%m-%dT%H:%M:00)

aws scheduler create-schedule \
  --name test-start \
  --schedule-expression "at(${START_AT})" \
  --schedule-expression-timezone "$TZ_NAME" \
  --flexible-time-window Mode=OFF \
  --action-after-completion DELETE \
  --target "{
    \"Arn\": \"arn:aws:scheduler:::aws-sdk:ec2:startInstances\",
    \"RoleArn\": \"${ROLE_ARN}\",
    \"Input\": \"{\\\"InstanceIds\\\":[\\\"${INSTANCE_ID}\\\"]}\"
  }"

aws scheduler create-schedule \
  --name test-stop \
  --schedule-expression "at(${STOP_AT})" \
  --schedule-expression-timezone "$TZ_NAME" \
  --flexible-time-window Mode=OFF \
  --action-after-completion DELETE \
  --target "{
    \"Arn\": \"arn:aws:scheduler:::aws-sdk:ec2:stopInstances\",
    \"RoleArn\": \"${ROLE_ARN}\",
    \"Input\": \"{\\\"InstanceIds\\\":[\\\"${INSTANCE_ID}\\\"]}\"
  }"
```

**Output:**

```text
{
    "ScheduleArn": "arn:aws:scheduler:ap-south-1:111122223333:schedule/default/test-start"
}
{
    "ScheduleArn": "arn:aws:scheduler:ap-south-1:111122223333:schedule/default/test-stop"
}
```

`--action-after-completion DELETE` makes each test schedule delete itself after
it fires, so there is nothing to clean up.

Watch the state change. Run this a few times over the next fifteen minutes.

**Command:**

```bash
aws ec2 describe-instances --instance-ids "$INSTANCE_ID" \
  --query 'Reservations[0].Instances[0].State.Name' --output text
```

**Output:**

```text
running
```

Then, after the stop time:

**Output:**

```text
stopped
```

Finally, prove it was the scheduler that did it.

**Command:**

```bash
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=EventName,AttributeValue=StartInstances \
  --max-results 1 \
  --query 'Events[0].{Time:EventTime,User:Username,Event:EventName}'
```

**Output:**

```text
{
    "Time": "2026-12-02T12:40:03+05:30",
    "User": "a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6",
    "Event": "StartInstances"
}
```

The user name is the Scheduler's session name, not a person. The full event
(`CloudTrailEvent` in the same result) shows the role
`scheduler-weekly-scraper-ec2` as the caller and `scheduler.amazonaws.com` as
the source.

## Step 8: Go live

Remove the skip switch on the server, then stop it. This is the same as Part 8
in the console guide.

**Command:**

```bash
aws ec2 start-instances --instance-ids "$INSTANCE_ID" >/dev/null
aws ec2 wait instance-running --instance-ids "$INSTANCE_ID"
ssh -i ~/.ssh/my-key.pem ubuntu@203.0.113.10 'sudo rm -f /etc/skip-scraper && ls /etc/skip-scraper'
```

**Output:**

```text
ls: cannot access '/etc/skip-scraper': No such file or directory
```

**Command:**

```bash
aws ec2 stop-instances --instance-ids "$INSTANCE_ID" >/dev/null
```

## Pausing and removing

Skip a week by disabling the start schedule. `update-schedule` replaces the
whole schedule, so it needs every field again, not just the state.

**Command:**

```bash
aws scheduler update-schedule \
  --name scraper-start-monday \
  --state DISABLED \
  --schedule-expression "cron(0 6 ? * MON *)" \
  --schedule-expression-timezone "$TZ_NAME" \
  --flexible-time-window Mode=OFF \
  --target "{
    \"Arn\": \"arn:aws:scheduler:::aws-sdk:ec2:startInstances\",
    \"RoleArn\": \"${ROLE_ARN}\",
    \"Input\": \"{\\\"InstanceIds\\\":[\\\"${INSTANCE_ID}\\\"]}\"
  }"
```

Run it again with `--state ENABLED` to turn it back on.

To remove the whole setup, delete in reverse order. Releasing the Elastic IP
is the step people forget, and it keeps billing until you do.

**Command:**

```bash
aws scheduler delete-schedule --name scraper-start-monday
aws scheduler delete-schedule --name scraper-stop-monday-cap
aws iam delete-role-policy --role-name "$ROLE_NAME" --policy-name "$POLICY_NAME"
aws iam delete-role --role-name "$ROLE_NAME"
aws ec2 disassociate-address --association-id eipassoc-0123abcd4567ef890
aws ec2 release-address --allocation-id "$ALLOC_ID"
```
