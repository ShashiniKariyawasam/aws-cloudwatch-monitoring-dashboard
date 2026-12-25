# AWS CloudWatch Monitoring Dashboard and Alerting System

## Project Overview

This project demonstrates how to monitor an Amazon EC2 instance using AWS CloudWatch. I created a monitoring dashboard to visualize important EC2 metrics, configured CloudWatch alarms to detect potential issues, and integrated Amazon SNS to send email notifications.

The project helped me gain practical experience with AWS monitoring, alerting, and notification services.

## Technologies Used

- Amazon EC2
- Amazon CloudWatch
- Amazon SNS (Simple Notification Service)
- Ubuntu Linux
- AWS Management Console

## Architecture

The monitoring workflow:

1. Amazon EC2 generates monitoring metrics.
2. Amazon CloudWatch collects and displays the metrics.
3. CloudWatch alarms evaluate metric values against configured thresholds.
4. When an alarm enters the ALARM state, it is configured to publish a notification through Amazon SNS.
5. Amazon SNS sends email notifications to the subscribed email address.

## CloudWatch Monitoring Dashboard

I created a CloudWatch dashboard to monitor five important EC2 metrics.

| Metric | Purpose |
|---|---|
| CPUUtilization | Monitors CPU usage. |
| NetworkIn | Monitors incoming network traffic. |
| NetworkOut | Monitors outgoing network traffic. |
| StatusCheckFailed | Monitors EC2 status check failures. |
| EBSReadBytes | Monitors bytes read from attached EBS volumes. |

### Dashboard Screenshot

![CloudWatch Monitoring Dashboard](screenshots/cloudwatch-dashboard.png)

## CloudWatch Alarms

### 1. High CPU Utilization Alarm

- Alarm Name: `High-CPU-Utilization`
- Metric: `CPUUtilization`
- Statistic: Average
- Evaluation Period: 5 minutes
- Threshold: Greater than 70%
- Datapoints to Alarm: 1 out of 1

I tested this alarm using `stress-ng` to generate CPU load on the EC2 instance. The alarm successfully transitioned from OK to ALARM when CPU utilization exceeded the configured threshold.

![CPU Utilization Alarm](screenshots/cpu-utilization-alarm.png)

### 2. EC2 Status Check Failure Alarm

- Alarm Name: `EC2-Status-Check-Failure`
- Metric: `StatusCheckFailed`
- Statistic: Average
- Evaluation Period: 5 minutes
- Threshold: Greater than 0
- Datapoints to Alarm: 1 out of 1

This alarm monitors EC2 status check failures and helps identify potential instance or underlying system health issues.

![EC2 Status Check Alarm](screenshots/ec2-status-check-alarm.png)

## Amazon SNS Email Notifications

I created an Amazon SNS topic named `EC2-Monitoring-Alerts` to receive notifications from CloudWatch alarms.

Configuration:

- Topic Type: Standard
- Protocol: Email
- Subscription Status: Confirmed
- CloudWatch alarm actions: Configured to publish notifications when alarms enter the ALARM state.

I also manually published a test message to the SNS topic and confirmed that the email notification was successfully received.

**Note:** SNS email delivery was tested separately. The complete CloudWatch alarm-to-SNS notification workflow was configured but was not independently tested end-to-end.

![SNS Topic and Email Subscription](screenshots/sns-topic-subscription.png)

## Key Learnings

Through this project, I gained practical experience in:

- Creating and customizing AWS CloudWatch dashboards.
- Monitoring EC2 performance metrics.
- Configuring CloudWatch alarms and threshold conditions.
- Testing CPU utilization alarms using Linux stress-testing tools.
- Creating SNS topics and confirming email subscriptions.
- Configuring CloudWatch alarm notification actions.
- Understanding how AWS monitoring and alerting services work together.

## Conclusion

This project improved my understanding of AWS monitoring and alerting. It provided hands-on experience with CloudWatch dashboards, EC2 alarms, and SNS email notifications, which are important concepts in cloud operations and DevOps engineering.
