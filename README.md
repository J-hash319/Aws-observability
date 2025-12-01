INTRODUCTION: 

Observability is a core requirement in modern cloud-based applications to ensure system reliability, performance, and operational visibility. AWS provides 
multiple free-tier services that help organizations monitor infrastructure without additional cost. This report explains how to configure a complete observability 
setup using EC2, CloudWatch, Systems Manager (SSM), IAM roles, CloudWatch Agent, Metric Filters, and Dashboards—all within the AWS Free Tier. The goal is to collect performance metrics, analyze logs, receive alerts on issues, and visualize the health of the EC2 instance running an application such as Apache HTTP Server.

STEP 1: Launching the EC2 Instance 

The foundation of the observability setup is an Amazon EC2 instance. A freetier–eligible configuration is used to avoid additional charges. The instance is 
launched using Amazon Linux 2, which comes pre-packaged with the SSM Agent. A t2.micro instance type is selected because it supports basic workloads 
while remaining within the free tier limits. Network configurations include placing the instance in a public subnet with a public IP, enabling SSH access 
from a trusted IP, and allowing HTTP traffic to serve web applications. A dedicated security group is created to regulate inbound connections. The instance uses a newly generated key pair for secure SSH authentication. Overall, the EC2 environment is configured to support log generation, access logging, and interaction with AWS monitoring services. 

STEP 2: Configuring IAM Roles and SSM Access 

To enable monitoring and remote configuration, an IAM role is created with two essential AWS-managed policies: 
• CloudWatchAgentServerPolicy, which allows CloudWatch Agent to send metrics and logs. 
• AmazonSSMManagedInstanceCore, which enables Systems Manager to manage the instance. 
Attaching this role allows the EC2 instance to interact with CloudWatch and SSM—without storing any credentials directly on the machine. Once the role is 
assigned, the instance automatically appears as a Managed Instance in AWS Systems Manager, confirming its readiness for remote automation. Installation of Apache server: 
• Install Apache on EC2 (via that SSM session) 
• If it’s Amazon Linux 2: 
• sudo yum update -y 
• sudo yum install -y httpd 
• sudo systemctl start httpd 
• sudo systemctl enable httpd 

STEP 3: Installing and Configuring the CloudWatch Agent 

AWS Systems Manager provides a secure and cost-free way to install packages remotely. Using State Manager, the AmazonCloudWatchAgent package is installed on the EC2 instance. This is followed by configuration using the CloudWatch Agent wizard, accessed via Session Manager, eliminating the need for SSH access. 
The wizard allows selection of performance metrics such as CPU, disk, memory, network, and Apache process statistics. Additionally, application log files—such as Apache access log and error log—are integrated into CloudWatch Logs through dedicated log groups. The configuration file is automatically uploaded to Parameter Store, enabling centralized storage and versioning. 

STEP 4: CloudWatch Metrics and Log Monitoring 

Once the agent is active, detailed system metrics begin flowing into CloudWatch. These include: 
• CPU utilization 
• Memory and disk usage 
• Network I/O 
• Web server logs 
Log groups are created to store access and error logs, enabling historical log review, debugging, and filtering. The setup remains within free-tier limits: 10 custom metrics and 5GB of log ingestion per month. 

STEP 5: Metric Filters, Alarms, and Notifications 

CloudWatch Log Metric Filters transform log patterns into actionable metrics. A filter is defined to capture ERROR and 5xx server failures in web application logs. The resulting metric, enables creation of a CloudWatch Alarm .alarm triggers if error events exceed a threshold (e.g., >5 errors within 5 minutes). When triggered, AWS SNS sends a real-time email notification. This feature helps detect failures early and respond quickly. 

STEP 6: CloudWatch Dashboard 

A consolidated CloudWatch Dashboard is created to visualize system health. Widgets include CPU usage, memory utilization, error metrics, and log insights. The dashboar denables quick contextual understanding of application health and performance trends. Even with multiple widgets, usage remains within the AWS Free Tier allowances. 

Conclusion

This report demonstrates a complete and cost-efficient observability workflow using AWS services. By integrating EC2, IAM roles, CloudWatch Agent, Systems Manager, Log Groups, Metric Filters, Alarms, and Dashboards, it is possible to achieve end-to-end monitoring without exceeding free-tier limits. The setup enables real-time insights into system performance, proactive alerting, structured logging, and centralized configuration management. Such an observability model is ideal for student projects, small deployments, and prototype environments while maintaining professional-grade monitoring capabilities.
