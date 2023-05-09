# Cloud Identity and Access Management (IAM) with AWS
[Lessons Learned from the Capital One Data Breach (PDF)](https://www.zscaler.com/resources/white-papers/capital-one-data-breach.pdf)

1. What were the three commands used for the attack?
- Get Credentials: - First command when executed obtained security
credentials known as ****-WAF-Role account (an IAM account) for an
elevated role access AWS Web Application Firewall (WAF)
- List Buckets: Second command, when executed, used the security
credentials *****-WAF-Role account to list files and folders (aka S3 buckets)
- Download Files: - Third command, when executed used the *****-WAF-Role
account to download files that were accessible by the credentials.
2. What misconfiguration of AWS components allowed the attacker to access sensitive data?
- A misconfiguration of AWS Web Application Firewall.
- The attacker identified a misconfigured WAF that enabled accessing the corresponding AWS EC2 instance/ ECS task *metadata* using Server-side Request Forgery (SSRF) and call the metadata service endpoint using http://169.254.169.254/iam/security-credentials command. The endpoint must have returned a role (according to the indictment ‘*****-WAF-Role’)
- Using the role name, the attacker then queried the specific endpoint to gain access to temporary credentials
- Gain access to S3 buckets by calling AWS S3 list and Sync 

3. What are two of the AWS Governance practices that could have prevented such attack?
- Use CloudTrail, CloudWatch, and/or AWS lambda services to review and automate specific actions taken on S3 resources.
- Ensure each application, EC2 instance, or autoscaling group has its own IAM role. Do not share roles across unrelated applications.