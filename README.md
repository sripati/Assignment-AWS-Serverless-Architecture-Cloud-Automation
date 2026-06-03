# Assignment-AWS-Serverless-Architecture-Cloud-Automation
Assignment of AWS: Serverless Architecture and Cloud Automation

# Assignment - 1

### EC2 Instances
<img width="1470" height="220" alt="Pasted Graphic 8" src="https://github.com/user-attachments/assets/87ca4658-cae2-4cad-9db3-910d1b420059" />

### AutoSart-Instance with Auto-Start Tag
<img width="1470" height="662" alt="Pasted Graphic 6" src="https://github.com/user-attachments/assets/4666986e-b7e5-4bf6-b0b0-91b149b9e175" />

### AutoStop-Instance with Auto-Stop Tag
<img width="1470" height="670" alt="Pasted Graphic 7" src="https://github.com/user-attachments/assets/a743c906-c631-4049-9bfb-93eb67474601" />

### IAM -> Roles -> Lambda-EC2-Manager-Role
<img width="1470" height="697" alt="Pasted Graphic 5" src="https://github.com/user-attachments/assets/c19f641c-0b0d-4266-a571-b64969d84d5f" />

### Lambda
<img width="1468" height="218" alt="667 byte" src="https://github.com/user-attachments/assets/59a29c3e-b443-4d35-9109-5fe925eb1b56" />

### Lambda -> Functions
<img width="1469" height="232" alt="Pasted Graphic 4" src="https://github.com/user-attachments/assets/d160c81e-4ddd-4c52-a2c4-73348959e8f0" />

### Lambda -> Functions -> EC2InstanceManager
<img width="1470" height="518" alt="Pasted Graphic 2" src="https://github.com/user-attachments/assets/0a310de7-d430-484f-9c0b-475a3523e117" />

### Source Code: lambda_function.py
```
import boto3

def lambda_handler(event, context):
ec2 = boto3.client('ec2', region_name='us-east-1')  # Change region if needed

# ── Find & Stop Auto-Stop instances ──────────────────────────────────────
stop_response = ec2.describe_instances(
    Filters=[
        {'Name': 'tag:Action', 'Values': ['Auto-Stop']},
        {'Name': 'instance-state-name', 'Values': ['running']}
    ]
)

stop_ids = [
    instance['InstanceId']
    for reservation in stop_response['Reservations']
    for instance in reservation['Instances']
]

if stop_ids:
    ec2.stop_instances(InstanceIds=stop_ids)
    print(f"[AUTO-STOP]  Stopping instances: {stop_ids}")
else:
    print("[AUTO-STOP]  No running instances found with 'Auto-Stop' tag.")

# ── Find & Start Auto-Start instances ────────────────────────────────────
start_response = ec2.describe_instances(
    Filters=[
        {'Name': 'tag:Action', 'Values': ['Auto-Start']},
        {'Name': 'instance-state-name', 'Values': ['stopped']}
    ]
)

start_ids = [
    instance['InstanceId']
    for reservation in start_response['Reservations']
    for instance in reservation['Instances']
]

if start_ids:
    ec2.start_instances(InstanceIds=start_ids)
    print(f"[AUTO-START] Starting instances: {start_ids}")
else:
    print("[AUTO-START] No stopped instances found with 'Auto-Start' tag.")

# ── Summary ───────────────────────────────────────────────────────────────
return {
    'statusCode': 200,
    'body': {
        'stopped': stop_ids,
        'started': start_ids
    }
}
```
### TEST Result
<img width="1457" height="695" alt="Pasted Graphic" src="https://github.com/user-attachments/assets/37c39de0-ac64-422c-b1f6-b65b380df189" />

### EC2 Before Test Result 
<img width="1470" height="252" alt="Pasted Graphic 9" src="https://github.com/user-attachments/assets/5d9e0659-f8b7-4b2a-8155-e6c268bb4149" />

### EC2 After Test Result 
<img width="1470" height="296" alt="Pasted Graphic 1" src="https://github.com/user-attachments/assets/fd46f965-1d40-4300-b141-5a0d10688ade" />

### How It Works:
**Lambda Triggered**
      │
      ├─► Filter EC2 by tag Action=Auto-Stop  AND state=running  → stop_instances()
      │
      └─► Filter EC2 by tag Action=Auto-Start AND state=stopped → start_instances()

# Assignment - 2

### Amazons3 -> Buckets
<img width="1470" height="479" alt="Pasted Graphic 15" src="https://github.com/user-attachments/assets/ae7db34f-4e72-4cee-9000-600aa276acce" />

### IAM -> Roles
<img width="1470" height="525" alt="Pasted Graphic 10" src="https://github.com/user-attachments/assets/5e567da3-85a9-4ec2-9c35-670db09a5c0d" />
<img width="1468" height="667" alt="Pasted Graphic 11" src="https://github.com/user-attachments/assets/73e9a848-2a44-4604-9d93-3c34b1e599bc" />

### Lambda -> Functions
<img width="1470" height="697" alt="Pasted Graphic 14" src="https://github.com/user-attachments/assets/776774b3-a0a0-43c1-ace9-a412abe4265f" />

### Source Code - lambda_function.py
```

import boto3
from datetime import datetime, timezone, timedelta

# ── Configuration ─────────────────────────────────────────────────────────────
BUCKET_NAME    = 'assignment2-202077789702-s3-bucket'
MINUTES_THRESHOLD = 60   # Files older than this will be deleted

def lambda_handler(event, context):
s3 = boto3.client('s3')
cutoff_minutes = datetime.now(timezone.utc) - timedelta(minutes=MINUTES_THRESHOLD)

print(f"Scanning bucket : {BUCKET_NAME}")
print(f"Deleting objects older than: {cutoff_minutes.strftime('%Y-%m-%d %H:%M:%S')} UTC")
print("-" * 60)

deleted_objects  = []
retained_objects = []
errors           = []
total_scanned    = 0

# ── Paginate through ALL objects (handles buckets with >1000 objects) ──────
paginator = s3.get_paginator('list_objects_v2')
pages     = paginator.paginate(Bucket=BUCKET_NAME)

objects_to_delete = []

for page in pages:
    if 'Contents' not in page:
        print("Bucket is empty — nothing to process.")
        break

    for obj in page['Contents']:
        total_scanned += 1
        key           = obj['Key']
        last_modified = obj['LastModified']   # already timezone-aware
        age_days      = (datetime.now(timezone.utc) - last_modified).days

        if last_modified < cutoff_minutes:
            objects_to_delete.append({'Key': key})
            deleted_objects.append({
                'key':           key,
                'last_modified': last_modified.strftime('%Y-%m-%d %H:%M:%S'),
                'age_days':      age_days
            })
        else:
            retained_objects.append(key)

# ── Batch-delete in chunks of 1000 (S3 API limit) ────────────────────────
CHUNK_SIZE = 1000
for i in range(0, len(objects_to_delete), CHUNK_SIZE):
    chunk = objects_to_delete[i:i + CHUNK_SIZE]
    try:
        response = s3.delete_objects(
            Bucket=BUCKET_NAME,
            Delete={
                'Objects': chunk,
                'Quiet':   False     # False = return details on each deletion
            }
        )

        # Log any per-object errors returned by S3
        if 'Errors' in response:
            for err in response['Errors']:
                errors.append(err)
                print(f"  [ERROR] Could not delete {err['Key']}: {err['Message']}")

    except Exception as e:
        print(f"[FATAL] Batch delete failed: {str(e)}")
        raise

# ── Print Summary ─────────────────────────────────────────────────────────
print(f"\n{'='*60}")
print(f"  CLEANUP SUMMARY")
print(f"{'='*60}")
print(f"  Total objects scanned  : {total_scanned}")
print(f"  Objects deleted        : {len(deleted_objects)}")
print(f"  Objects retained       : {len(retained_objects)}")
print(f"  Errors                 : {len(errors)}")

if deleted_objects:
    print(f"\n  Deleted Files:")
    for obj in deleted_objects:
        print(f"    ✗  {obj['key']:<40} "
              f"(Last Modified: {obj['last_modified']}, Age: {obj['age_days']} days)")

if retained_objects:
    print(f"\n  Retained Files (< {MINUTES_THRESHOLD} minutes old):")
    for key in retained_objects:
        print(f"    ✔  {key}")

print(f"{'='*60}\n")

return {
    'statusCode': 200,
    'body': {
        'bucket':          BUCKET_NAME,
        'threshold_minutes':  MINUTES_THRESHOLD,
        'total_scanned':   total_scanned,
        'deleted_count':   len(deleted_objects),
        'retained_count':  len(retained_objects),
        'error_count':     len(errors),
        'deleted_objects': [o['key'] for o in deleted_objects]
    }
}
```
### Test Results
<img width="1470" height="636" alt="Pasted Graphic 16" src="https://github.com/user-attachments/assets/1d74b571-13e9-44a1-ab8d-bb30e2ac1ff8" />
<img width="1470" height="507" alt="Pasted Graphic 18" src="https://github.com/user-attachments/assets/48443d5f-3f3e-484e-a2f4-7a2fb5760e1c" />
<img width="1470" height="566" alt="Pasted Graphic 17" src="https://github.com/user-attachments/assets/f452b36d-6dad-4cb2-a648-08b55c46fb34" />

### S3 Bucket After Test Results
<img width="1470" height="556" alt="Pasted Graphic 19" src="https://github.com/user-attachments/assets/ac97c8d0-2916-46ee-9929-7d96dca50064" />

### How It Works

Lambda Triggered
      │
      ▼
List all objects in S3 bucket (paginated)
      │
      ▼
For each object:
  LastModified < (now - 60 minutes)?
      │
     YES ──► Add to delete batch
      │
      NO ──► Retain (log only)
      │
      ▼
Batch delete in chunks of 1000 (S3 API limit)
      │
      ▼
Print summary to  Log output

# Assignment - 3







