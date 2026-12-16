CCF AWS PRACTICAL SOLUTIONS - REFERENCE-MATCHED TEXT FILE PACK
=============================================================

This folder contains one .txt file for every DISTINCT statement in the supplied CCF practical-examination question list. Repeated question numbers are mapped to the same solution. The five practical reports uploaded with this revision were used to align the corresponding solutions to your own setup and sequence.

QUESTION NUMBER INDEX
---------------------
1, 14   EC2 Key pair recovery
4, 17   VPC Components using Console
5, 18   VPC Components using Commands (AWS CLI)
6, 19   All types of IAM operations using Console
7, 20   All types of IAM operations using commands (AWS CLI)
8, 21   S3 Multipart upload (AWS CLI multipart API procedure)
9, 22   Application load balancer using Console
10, 23  Autoscaling Groups using Console
11, 24  S3 operations using console and commands
12, 25  Application load balancer using commands (AWS CLI)
13, 26  Autoscaling Groups using commands (AWS CLI)

MATCHED TO YOUR UPLOADED PRACTICAL REPORTS
-----------------------------------------
Practical 2 - AWS Access Recovery:
  01 - EC2 Key pair recovery.txt
  Matches the lost-key / new-key flow, t4g.micro Amazon Linux instance, EBS root-volume swap through a same-AZ helper instance, reattachment to the original root device, EC2 Instance Connect alternative, and final SSH restriction to your public IP /32.

Practical 3 - Internet Connectivity to Private EC2 Instance:
  04 - VPC Components using Console.txt
  05 - VPC Components using Commands.txt
  Matches VPC221B (10.221.0.0/16), PUBLIC-SUBNET221B (10.221.1.0/24), PRIVATE-SUBNET221B (10.221.2.0/24), IGW, public/private route tables, NAT221B + Elastic IP, EC2-PUBLIC221B bastion, and EC2-PRIVATE221B without a public IP.

Practical 4 - S3 Multipart Upload:
  08 - S3 Multipart upload.txt
  Matches the CCF CLI profile, Mumbai region, example bucket name, 20 MiB file, four 5 MiB parts (part-aa through part-ad), Upload ID, saved ETags, jq completion manifest, 20,971,520-byte final-object check, interrupted upload and abort.

Practical 5 - EC2 Load Balancer:
  09 - Application load balancer using Console.txt
  12 - Application load balancer using commands.txt
  Matches paras-alb-sg, paras-ec2-sg, paras-web-a / paras-web-b, Amazon Linux 2023, t3.micro, ec2-lb-assignment-key, paras-web-tg, paras-ec2-alb, HTTP:80, health path /, and stop/restart fault-tolerance test.

Practical 6 - EC2 Auto Scaling Group:
  10 - Autoscaling Groups using Console.txt
  13 - Autoscaling Groups using commands.txt
  Matches paras-asg-sg, paras-asg-lt version 1, Amazon Linux 2023, t3.micro, ec2-lb-assignment-key, paras-asg, three default-VPC AZ subnets, paras-asg-alb, paras-asg-tg, min 2 / desired 2 / max 4, CPU target 50%, and 60-second warmup.

TOPICS NOT COVERED BY THE FIVE UPLOADED REPORTS
-----------------------------------------------
The uploaded PDFs covered Practical 2, 3, 4, 5 and 6. They did not include your own practical reports for the IAM operations tasks (questions 6/7 and 19/20) or the separate S3 operations task (questions 11/24). Those three files remain general exam-preparation solutions based on the task titles; they have not been verified against a personal practical report:
- 06 - All types of IAM operations using Console.txt
- 07 - All types of IAM operations using commands.txt
- 11 - S3 operations using console and commands.txt

HOW TO USE THIS PACK
--------------------
1. Open the .txt file matching the exact practical title.
2. For statements saying "using Console", follow the click-by-click AWS Management Console procedure.
3. For statements saying "using Commands", use the AWS CLI v2 code blocks. These are written for Bash (Linux, macOS, AWS CloudShell or WSL) unless stated otherwise.
4. Replace account-specific placeholders such as VPC IDs, subnet IDs, instance IDs, AMI IDs and your public IP /32. The resource names/CIDRs from your own reports are kept where applicable.
5. Run aws sts get-caller-identity before CLI work to confirm the intended account. Use an approved IAM identity, not root credentials.
6. Read the cleanup section. NAT Gateways, ALBs, running EC2 instances, EBS volumes and Elastic IPs can continue to incur charges.

IMPORTANT SAFETY / ACCURACY NOTES
---------------------------------
- Never upload AWS access keys, passwords, private key files (.pem) or MFA secrets into this folder or submit them with the practical.
- AWS cannot give you the old EC2 private key again. The recovery practical creates a replacement key and installs its public key on the instance.
- The example S3 bucket name in your Practical 4 report is globally unique. Use it only if it is still owned by your AWS account; otherwise choose a new globally unique name.
- The NAT Gateway's observed Elastic IP in your Practical 3 report (3.111.80.121) is not guaranteed to be reused in a new build. The new NAT Gateway receives its own Elastic IP.
- Requested private IP addresses from your report can be reused only if they are free in the corresponding subnet.
- The Practical 5/6 CLI files create load-balancing resources using the instance/VPC/subnet IDs you must supply from your account. The instance user-data scripts are included for the matching configurations.
- Practical reports show successful past runs. These scripts have not been executed against your AWS account; account permissions, quotas, AMI availability and AWS resource state can affect execution.

VALIDATION PERFORMED FOR THIS REVISION
--------------------------------------
- Compared the five uploaded practical reports (Practical 2–6) with their corresponding solution files.
- Replaced generic examples with your reported names, CIDRs, region, instance types, key-pair name, scaling thresholds and multipart upload sizes where the reports specified them.
- Reviewed the Bash code blocks for shell syntax. Syntax checks do not execute AWS API calls and do not guarantee that account-specific IDs or permissions are valid.
- IAM Console, IAM CLI and general S3 operations files remain unverified against a personal report because those reports were not part of this upload.

OFFICIAL DOCUMENTATION STARTING POINTS
--------------------------------------
EC2 key pair recovery:
https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/replacing-key-pair.html
VPC and NAT Gateway:
https://docs.aws.amazon.com/vpc/latest/userguide/create-vpc.html
https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html
S3 Multipart Upload:
https://docs.aws.amazon.com/AmazonS3/latest/userguide/mpuoverview.html
Application Load Balancer:
https://docs.aws.amazon.com/elasticloadbalancing/latest/application/create-application-load-balancer.html
Auto Scaling:
https://docs.aws.amazon.com/autoscaling/ec2/userguide/create-asg-launch-template.html

End of pack.
