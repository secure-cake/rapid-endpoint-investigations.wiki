### Purpose/Use Case for this Scenario
As mentioned in the README, the Velociraptor Offline Collector can be configured for automatic upload to an S3 bucket. As long as the "endpoint/s" you are investigating have outbound Internet connectivity to your S3 bucket, this is a very effective way to acquire and stage triage data for processing and investigations, especially if you perform investigations from an AWS EC2 instance. 

### High-Level Components/Workflow
1. Create an AWS tenant and credentials with programmatic access (access/secret keys)
2. Install the AWS PowerShell module and authenticate to your AWS tenant
3. Create/modify the setup script
4. Create and stage a "generic" Velociraptor Offline Collector
5. Create and stage a generic YAML file for IAM S3 inline policy
6. Run the script (creates an IAM User with inline policy and access keys, creates a "folder" in an S3 bucket, creates custom VR Offline Collector)

### S3 and IAM Configuration Details
If you want to use automatic upload to S3 for your Velociraptor Offline Collector, configure the following: 
-  S3 Bucket: I create a "triage upload" bucket and then create a "sub-folder:"
  -  Bucket: your-company-dfir-uploads (Use SSE, do not specify Key)
  -  Folder in Bucket: 2023-11-case-xyz
-  IAM Console:
   -  Create a User: Users\Create User\2023-11-case-xyz (I name the User based on the "case")
   -  Create Inline Policy: Click user (2023-11-case-xyz"), Add Permissions, Create Inline Policy, JSON (copy/paste policy below, changing SID and bucket/folder names:
```
{ 
    "Version": "2012-10-17", 
    "Statement": [ 
      { 
        "Sid": "yourcompanyuploadonly", 
        "Effect": "Allow", 
        "Action": [ 
          "s3:PutObject" 
        ], 
        "Resource": [ 
            "arn:aws:s3:::your-company-dfir-uploads/2023-11-case-xyz", 
            "arn:aws:s3::: your-company-dfir-uploads/2023-11-case-xyz /*" 
        ] 
      } 
  ] 
} 
```
- IAM Console (continued):
  - Save Changes
  - Click the "Security Credentials" tab, "Create Access Key," select "Application running outside AWS," Next, provide descriptive name tag
  - Copy/paste Access Key and Secret Key (see "Collection Type: AWS Bucket" config above) [save/record securely as required]

**IMPORTANT:** The IAM Keys are easily extracted from the VR Offline Collector, so make certain the policy is narrow and applies ONLY to the "triage" bucket/folder




