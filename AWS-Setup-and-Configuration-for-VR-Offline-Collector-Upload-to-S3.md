### Purpose/Use Case for this Scenario
As mentioned in the README, the Velociraptor Offline Collector can be configured for automatic upload to an S3 bucket. As long as the "endpoint/s" you are investigating have outbound Internet connectivity to your S3 bucket, this is a very effective way to acquire and stage triage data for processing and investigations, especially if you perform investigations from an AWS EC2 instance. 

### High-Level Components/Workflow
1. Create an AWS tenant and credentials with programmatic access (access/secret keys)
2. Install the AWS PowerShell module and authenticate to your AWS tenant
3. Create/modify the setup script
4. Create and stage a "generic" Velociraptor Offline Collector
5. Create and stage a generic YAML file for IAM S3 inline policy
6. Run the script (creates an IAM User with inline policy and access keys, creates a "folder" in an S3 bucket, creates custom VR Offline Collector)

 




