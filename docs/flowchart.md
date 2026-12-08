# Flowchart

## What happens every Monday

```mermaid
flowchart TD
    A([Monday 06:00 IST]) --> B[EventBridge Scheduler<br/>scraper-start-monday fires]
    B --> C[Scheduler assumes IAM role<br/>scheduler-weekly-scraper-ec2]
    C --> D[Calls EC2 StartInstances<br/>on the one instance]
    D --> E{Call succeeded?}
    E -- No --> F[Scheduler retries<br/>built-in retry policy]
    F --> D
    E -- Yes --> G[Instance boots<br/>Elastic IP stays the same]
    G --> H[systemd waits for<br/>network-online.target]
    H --> I{Does /etc/skip-scraper<br/>exist?}
    I -- Yes --> J[Unit is skipped<br/>journal: unmet condition check]
    J --> K[Instance stays running<br/>until the 16:00 safety stop]
    I -- No --> L[ExecStartPre:<br/>kill leftover Chromium]
    L --> M[ExecStart: run_all.sh<br/>15 scrapers, about 5-6 hours]
    M --> N{Finished before 16:00?}
    N -- Yes, pass or fail --> O[ExecStopPost:<br/>shutdown -h +2]
    O --> P[OS powers off]
    P --> Q[Shutdown behaviour = Stop<br/>instance goes to Stopped]
    Q --> R([Billing: only EBS disk<br/>and Elastic IP until next Monday])
    N -- No, a scraper hung --> S[16:00 IST<br/>scraper-stop-monday-cap fires]
    K --> S
    S --> T[Calls EC2 StopInstances]
    T --> Q
```

## How the pieces connect

```mermaid
flowchart LR
    subgraph AWS["AWS account, region ap-south-1"]
        subgraph SCH["EventBridge Scheduler"]
            S1[scraper-start-monday<br/>cron 0 6 ? * MON *]
            S2[scraper-stop-monday-cap<br/>cron 0 16 ? * MON *]
        end
        R[IAM role<br/>ec2:StartInstances<br/>ec2:StopInstances<br/>this instance only]
        subgraph EC2["EC2 instance t3.xlarge"]
            U[systemd<br/>weekly-scraper.service]
            J[run_all.sh<br/>Playwright + Chromium]
            U --> J
        end
        EBS[(EBS disk<br/>code, browser, output)]
        EIP[Elastic IP<br/>203.0.113.10]
        CT[CloudTrail<br/>records every start/stop]
    end
    API[Third-party API<br/>allowlists 203.0.113.10]
    WEB[Public websites]

    S1 -- assumes --> R
    S2 -- assumes --> R
    R -- start / stop --> EC2
    EC2 --- EBS
    EC2 --- EIP
    R -. logged in .-> CT
    J -- outbound via Elastic IP --> API
    J -- outbound via Elastic IP --> WEB
```
