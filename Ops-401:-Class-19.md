# Cloud Detective Controls
[What is Amazon GuardDuty?](https://docs.aws.amazon.com/guardduty/latest/ug/what-is-guardduty.html)
[AWS re:Inforce 2019: Threat Detection on AWS: An Introduction to Amazon GuardDuty (FND216)](https://www.youtube.com/watch?v=czsuZXQvD8E&ab_channel=AmazonWebServices)
1. What are some of the IoCs that GuardDuty can detect?
- GuardDuty is a managed threat detecion service that constinuously monitors for malicious or unusual behavior to help you protect your AWS accounts and workloads. GuardDuty monitors Unusual API calls, potential unsuthorized deployments that indicate a possible account compromise, potentially compromised instances or reconnaissance by attackers. 
2. What are some of the data sources which GuardDuty can use?
- VCP flow logs, DNS logs, and AWS CloudTrail events
3. How does GuardDuty use access behavior to spot potential malicious activity?
- Detecting known threats using threat intelligence. Unknown threats using machine learning. Algoruithms to detect unusual behavior like inspecting signal patterns for heuristics, profiling normal and looking deviations, machine learning classifiers.