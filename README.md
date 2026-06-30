# Event-Driven S3 Notification System ⚡

This project deploys a clean, event-driven infrastructure on AWS using CloudFormation. When files are uploaded to an S3 bucket, a serverless Lambda function automatically triggers to publish email notification alerts via Amazon SNS. It also includes an EC2 instance with safe S3 access privileges.

## Architecture Diagram

```mermaid
graph LR
    EC2[EC2 Instance] -- Uploads file --> S3[Amazon S3 Bucket]
    S3 -- ObjectCreated Event --> Lambda[AWS Lambda Function]
    Lambda -- Publish Message --> SNS[Amazon SNS Topic]
    SNS -- Email Alert --> Email[Subscriber Inbox]
```

## Infrastructure Components
- **Amazon S3**: Acts as the data landing zone.
- **AWS Lambda**: A Python serverless function that catches S3 upload events and parses the metadata.
- **Amazon SNS**: Receives notification payloads from Lambda and forwards them to a configured email subscription.
- **Amazon EC2**: Representing a compute resource with an attached **IAM Instance Profile** allowing secure S3 API read/write operations (avoiding hardcoded access credentials).
- **IAM Policies**: Employs least-privilege principles to isolate Lambda and EC2 permissions.

## Deployment Steps
1. Navigate to the **CloudFormation** console in AWS.
2. Select **Create stack** (With new resources).
3. Upload `template.yaml`.
4. Provide a stack name and enter your email address for the `NotificationEmail` parameter.
5. Click through the steps, check the box to acknowledge IAM resource creations, and click **Submit**.
6. **IMPORTANT:** Check your email inbox. You will receive an subscription confirmation email from AWS SNS. Click **Confirm subscription** to start receiving alerts.
7. Upload any file to the created S3 bucket to test the flow!
