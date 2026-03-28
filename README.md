Cloud Cost Optimization Dashboard

Cloud environments often accumulate unused resources such as EBS snapshots, unattached Elastic IPs, and inactive S3 buckets — leading to increased costs.

This project provides an automated solution to identify, analyze, and optimize these resources using Python and AWS SDK (Boto3).

Problem Statement
-Managing cloud resources manually is inefficient and error-prone.
-Unused resources continue to incur costs without providing value.

Solution:
This project automates cost optimization by:
* Identifying unused AWS resources
* Providing a **safe DRY RUN mode**
* Generating detailed reports
* Enabling easy cleanup of unnecessary resources

Key Highlights:
* Automated detection of unused AWS resources
* Helps reduce unnecessary cloud costs
* Safe execution using DRY RUN mode
* Generates structured reports for analysis
* Modular and scalable design

Impact:
* Reduced manual effort in cloud resource management
* Identifies cost-leaking resources instantly
* Improves cloud efficiency and governance
* Can potentially save significant AWS costs

Features:
* EBS Snapshot Cleanup
* Elastic IP Release
* S3 Bucket Activity Analysis
* DRY RUN Mode (Safe Execution)
* CSV Report Generation
* Modular & Scalable Code

Tech Stack
* Python
* Boto3 (AWS SDK)
* AWS EC2
* AWS S3
* AWS Lambda (optional)
* CloudWatch (optional)

Execution Flow:
Start
↓
Fetch AWS Resources
↓
Analyze Usage
↓
DRY RUN Check
↓
Cleanup / Log
↓
Generate Report
↓
End

Project Workflow:
1. Fetch AWS resources using Boto3
2. Analyze usage of EBS, EIP, and S3
3. Apply cleanup logic
4. Log actions
5. Generate CSV report

Project Structure:
Cloud-Cost-Optimization-Dashboard/
│── lambda_function.py
│── cleanup_report.csv
│── images/
│   ├── output.png
│   ├── architecture.png
│   ├── report.png
│── README.md

Output:
* Script Execution
* Generated Report

How to Run:
* Clone Repository-
git clone https://github.com/your-username/Cloud-Cost-Optimization-Dashboard.git
cd Cloud-Cost-Optimization-Dashboard
* Install Dependencies-
pip install boto3
* Configure AWS Credentials
aws configure
* Run Script
python lambda_function.py

Configuration:
| Variable    | Description                      |
| ----------- | -------------------------------- |
| REGION      | AWS region (default: ap-south-1) |
| DRY_RUN     | Enables safe testing mode        |
| REPORT_FILE | Output CSV file                  |

Sample Report:
| Timestamp  | Resource Type | Resource ID | Action   |
| ---------- | ------------- | ----------- | -------- |
| 2026-03-28 | Snapshot      | snap-123    | Deleted  |
| 2026-03-28 | EIP           | 13.x.x.x    | Released |
| 2026-03-28 | S3            | my-bucket   | Inactive |

Example Logs:
[SNAPSHOT] snap-123 → DELETE (unused volume)
[EIP] 13.x.x.x → RELEASE
[S3] my-bucket → INACTIVE >30 days

IAM Permissions Required:
* ec2:DescribeSnapshots
* ec2:DeleteSnapshot
* ec2:DescribeVolumes
* ec2:DescribeAddresses
* ec2:ReleaseAddress
* s3:ListBucket
* s3:ListAllMyBuckets

Testing Strategy:
* Tested using DRY RUN mode
* Verified logs before actual execution
* Ensured no critical resources were affected

Safety Notice:
* DRY RUN mode enabled by default
* Prevents accidental deletion
* Always review logs before actual execution

 Use Cases:
* Cloud cost optimization in startups
* DevOps automation workflows
* Scheduled cleanup using AWS Lambda
* Enterprise cloud governance

Why This Project Stands Out:
* Solves real-world cloud cost issues
* Demonstrates AWS + Python integration
* Production-like automation approach
* Includes safety and reporting

Future Enhancements:
* AWS Lambda deployment
* CloudWatch scheduling
* Email alerts using AWS SES
* Dashboard using Streamlit
* Cost savings estimation

Author:
Atul Chaudhary
BTech CSE | Cloud & DevOps Enthusiast
