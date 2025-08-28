# Shuffle to Windmill Conversion Plan

## **Shuffle App Structure Analysis**

### **Current Shuffle App Architecture:**
1. **App Definition (`api.yaml`)**: Defines app metadata, actions, parameters, and return schemas
2. **Implementation (`src/app.py`)**: Python class inheriting from `AppBase` with methods for each action
3. **Dependencies (`requirements.txt`)**: Python packages needed
4. **Authentication**: Built into each action method with credentials as parameters
5. **Actions**: Each app exposes multiple actions as class methods

### **App Categories Identified** (44 total apps):

**AWS Services (10 apps):**
- aws-s3, aws-ec2, aws-lambda, aws-iam, aws-cloudwatch, aws-dynamodb, aws-guardduty, aws-securityhub, aws-ses, aws-waf

**Communication/Messaging (4 apps):**
- email, twilio, google-chat, outlook-exchange

**Security Tools (6 apps):**
- cortex, gitguardian, harfanglab-edr, secureworks, checkpoint, breachsense

**Utilities/Core (4 apps):**
- http, shuffle-tools, shuffle-ai, shuffle-subflow

**Databases (4 apps):**
- mysql, postgress, redis, databasemanager

**Analysis/Security Analytics (5 apps):**
- sigma, yara, sooty, vader, velociraptor

**Archives/Storage (2 apps):**
- archive-org, archive-today

**Microsoft Ecosystem (3 apps):**
- microsoft-excel, exchange-powershell, active-directory

**Network/Infrastructure (3 apps):**
- snort3, netcraft, gws

**Data Processing (3 apps):**
- gpg-tools, rss, siemonster

## **Windmill Conversion Strategy**

### **1. Action → Script Mapping**

**For each Shuffle action, create a separate Windmill script:**

```python
# Example: AWS S3 create_bucket action becomes:
# Script: aws_s3_create_bucket.py

import boto3
from botocore.config import Config
import wmill

def main(
    access_key: str,
    secret_key: str, 
    region: str,
    bucket_name: str,
    access_type: str = "private"
):
    """Create an S3 bucket"""
    
    # Authentication setup
    my_config = Config(
        region_name=region,
        signature_version="s3v4",
        retries={'max_attempts': 10, 'mode': 'standard'}
    )
    
    s3_client = boto3.client(
        's3',
        config=my_config,
        aws_access_key_id=access_key,
        aws_secret_access_key=secret_key
    )
    
    # Action logic
    try:
        result = s3_client.create_bucket(
            Bucket=bucket_name,
            ACL=access_type,
            CreateBucketConfiguration={'LocationConstraint': region}
        )
        return result
    except Exception as e:
        raise Exception(f"Error creating bucket: {str(e)}")
```

### **2. App-Level Organization**

**Create folder structure in Windmill:**
```
/aws/
  /s3/
    - create_bucket.py
    - list_buckets.py
    - upload_file.py
    - delete_file.py
    - block_ip_access.py
    - etc.
  /ec2/
    - list_instances.py
    - start_instance.py
    - stop_instance.py
    - etc.
/email/
  - send_smtp.py
  - send_shuffle.py
  - get_imap.py
  - parse_eml.py
  - etc.
```

### **3. Flow Creation for Complex Workflows**

**Example: Email Security Analysis Flow**
```python
# Flow: email_security_analysis
# Links multiple scripts together

def main(email_file_id: str):
    # Step 1: Parse email
    parsed_email = wmill.run_script_sync(
        "f/email/parse_eml",
        {"filedata": email_file_id, "extract_attachments": True}
    )
    
    # Step 2: Analyze with Yara
    yara_results = wmill.run_script_sync(
        "f/security/yara_scan", 
        {"data": parsed_email["attachments"]}
    )
    
    # Step 3: Send alert if threats found
    if yara_results["threats_found"]:
        wmill.run_script_sync(
            "f/communication/send_alert",
            {"message": f"Threats detected: {yara_results['summary']}"}
        )
    
    return {"analysis_complete": True, "threats": yara_results}
```

### **4. Parameter Mapping Strategy**

**Shuffle → Windmill parameter mapping:**

| Shuffle Parameter | Windmill Equivalent |
|-------------------|-------------------|
| `required: true` | Function parameter without default |
| `required: false` | Function parameter with default value |
| `multiline: true` | `str` with longer text input |
| `options: [...]` | `Literal["opt1", "opt2"]` type hint |
| `schema.type: string` | `str` |
| `schema.type: bool` | `bool` |

### **5. Authentication Handling**

**Convert Shuffle's per-action auth to Windmill resources:**

```python
# Create Windmill resources for credentials
# Resource: aws_credentials
{
    "access_key": "AKIA...",
    "secret_key": "...", 
    "region": "us-east-1"
}

# In scripts, use wmill.get_resource()
def main(bucket_name: str):
    creds = wmill.get_resource("aws_credentials")
    # Use creds.access_key, creds.secret_key, etc.
```

### **6. Error Handling & Returns**

**Standardize error handling:**
```python
try:
    result = perform_action()
    return {"success": True, "data": result}
except Exception as e:
    return {"success": False, "error": str(e)}
```

### **7. Dependencies Management**

**Convert `requirements.txt` to Windmill script dependencies:**
- Add imports at script level
- Use Windmill's dependency management
- Create shared utility scripts for common functions

## **Implementation Priority**

### **Phase 1: Core Utilities (High Impact)**
1. **HTTP app** → Multiple HTTP method scripts
2. **Email app** → SMTP/IMAP/parsing scripts  
3. **Shuffle-tools** → Utility functions

### **Phase 2: AWS Services (High Value)**
1. **AWS S3** → Storage operations
2. **AWS EC2** → Instance management
3. **AWS Lambda** → Function management
4. **AWS IAM** → Access management

### **Phase 3: Security Tools (Security Focus)**
1. **Sigma** → Rule management
2. **Yara** → Malware detection
3. **Cortex** → Analysis orchestration

### **Phase 4: Communication & Integration**
1. **Email** → Enhanced email operations
2. **Twilio** → SMS/voice operations
3. **Microsoft ecosystem** → Office integration

### **Phase 5: Specialized Tools**
1. **Databases** → Database operations
2. **Network tools** → Infrastructure management
3. **Analysis tools** → Specialized analytics

## **Migration Benefits**

1. **Granular Scripts**: Each action becomes an independently callable script
2. **Better Resource Management**: Centralized credential management
3. **Flow Orchestration**: Visual flow builder for complex workflows  
4. **Type Safety**: Better parameter validation with type hints
5. **Monitoring**: Built-in execution monitoring and logging
6. **Scalability**: Auto-scaling script execution
7. **Version Control**: Script versioning and rollback capabilities

## **Estimated Conversion Stats**

- **Total Apps**: 44
- **Estimated Actions**: ~300-400 individual scripts
- **Complex Flows**: ~50-100 multi-step workflows
- **Timeline**: 3-6 months for complete migration
- **Priority Scripts**: ~50 most-used actions (Phase 1-2)

This conversion plan maintains the functionality of Shuffle apps while leveraging Windmill's strengths in script management, resource handling, and flow orchestration.