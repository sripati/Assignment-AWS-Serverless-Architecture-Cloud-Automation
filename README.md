# Assignment-AWS-Serverless-Architecture-Cloud-Automation
Assignment of AWS: Serverless Architecture and Cloud Automation

# Assignment - 1 (Automated Instance Management Using AWS Lambda and Boto3)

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
<img width="552" height="96" alt="image" src="https://github.com/user-attachments/assets/b9601615-a83e-4586-8d91-0f45d45e51ed" />

# Assignment - 2 (Automated S3 Bucket Cleanup Using AWS Lambda and Boto3)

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
<img width="345" height="315" alt="image" src="https://github.com/user-attachments/assets/996c52bf-159a-4d0b-8064-519b5bd41934" />


# Assignment - 4 (Automatic EBS Snapshot and Cleanup Using AWS Lambda and Boto3)

### EC2 Volume
<img width="1470" height="627" alt="Pasted Graphic 23" src="https://github.com/user-attachments/assets/fb39dff5-ae47-40f6-a67b-12a514962709" />
<img width="1470" height="710" alt="Pasted Graphic 20" src="https://github.com/user-attachments/assets/39dc9194-8c37-4294-9401-ecd762752810" />

### Volume Status Check
<img width="1470" height="374" alt="Pasted Graphic 21" src="https://github.com/user-attachments/assets/a7b56e43-cd90-4aca-90b2-95ed73af1321" />

### Volume Tags
<img width="1430" height="301" alt="Pasted Graphic 24" src="https://github.com/user-attachments/assets/5aacb8ea-118e-42da-bf58-81878c20d54c" />

### Snapshots
<img width="1470" height="325" alt="Pasted Graphic 25" src="https://github.com/user-attachments/assets/a78d94ad-ae4b-4116-8399-d111a867d8a7" />

### IAM Role
<img width="1469" height="683" alt="Pasted Graphic 26" src="https://github.com/user-attachments/assets/c883397f-2de5-455e-b1f0-8f35bf9574de" />

### Lambda Function
<img width="1470" height="504" alt="= a n c" src="https://github.com/user-attachments/assets/dc0d33eb-7aca-4d15-94be-0f1b9b4aa2af" />
<img width="1468" height="502" alt="General configuration -" src="https://github.com/user-attachments/assets/542445b7-2e20-472f-8bfd-5f6c20147483" />

### Source Code

```
import boto3
from datetime import datetime, timezone, timedelta

#── Configuration ──────────────────────────────────────

REGION            = 'us-east-1'   #Change to your region
RETENTION_DAYS    = 30            #Snapshots older than this will be deleted
BACKUP_TAG_KEY    = 'Backup'      #Tag key to identify volumes
BACKUP_TAG_VALUE  = 'true'        #Tag value to identify volumes

def lambda_handler(event, context):
    ec2       = boto3.client('ec2', region_name=REGION)
    account   = boto3.client('sts').get_caller_identity()['Account']
    now       = datetime.now(timezone.utc)
    cutoff    = now - timedelta(days=RETENTION_DAYS)
    timestamp = now.strftime('%Y-%m-%d %H:%M:%S')

    print(f"{'='*65}")
    print(f"  EBS SNAPSHOT MANAGER")
    print(f"  Run Time  : {timestamp} UTC")
    print(f"  Account   : {account}")
    print(f"  Region    : {REGION}")
    print(f"  Retention : {RETENTION_DAYS} days (cutoff: {cutoff.strftime('%Y-%m-%d')})")
    print(f"{'='*65}\n")

    created_snapshots = []
    deleted_snapshots = []
    error_log         = []

    # ── PHASE 1: Discover volumes tagged for backup ───────────────────────────
    print(f"📦  PHASE 1: Discovering volumes tagged [{BACKUP_TAG_KEY}={BACKUP_TAG_VALUE}]")
    print(f"{'-'*65}")

    volumes_response = ec2.describe_volumes(
        Filters=[
            {'Name': f'tag:{BACKUP_TAG_KEY}', 'Values': [BACKUP_TAG_VALUE]},
            {'Name': 'status',                'Values': ['available', 'in-use']}
        ]
    )
    volumes = volumes_response.get('Volumes', [])

    if not volumes:
        print("  ⚠️  No volumes found with the backup tag. Exiting phase 1.\n")
    else:
        print(f"  Found {len(volumes)} volume(s) to snapshot.\n")

    #── PHASE 2: Create snapshots ───────────────────────────────────
    print(f"📸  PHASE 2: Creating Snapshots")
    print(f"{'-'*65}")

    for vol in volumes:
        vol_id    = vol['VolumeId']
        vol_size  = vol['Size']
        vol_state = vol['State']
        vol_az    = vol['AvailabilityZone']

        # Pull the Name tag if present
        name_tag = next(
            (t['Value'] for t in vol.get('Tags', []) if t['Key'] == 'Name'),
            'Unnamed'
        )

        snap_description = (
            f"AutoBackup | Vol: {vol_id} | {name_tag} | {now.strftime('%Y-%m-%d')}"
        )

        try:
            snap = ec2.create_snapshot(
                VolumeId    = vol_id,
                Description = snap_description,
                TagSpecifications=[{
                    'ResourceType': 'snapshot',
                    'Tags': [
                        {'Key': 'Name',        'Value': f"AutoBackup-{name_tag}-{now.strftime('%Y%m%d')}"},
                        {'Key': 'VolumeId',    'Value': vol_id},
                        {'Key': 'CreatedBy',   'Value': 'Lambda-EBSSnapshotManager'},
                        {'Key': 'BackupDate',  'Value': now.strftime('%Y-%m-%d')},
                        {'Key': 'Retention',   'Value': f'{RETENTION_DAYS} days'}
                    ]
                }]
            )

            snap_id = snap['SnapshotId']
            created_snapshots.append({
                'snapshot_id': snap_id,
                'volume_id':   vol_id,
                'volume_name': name_tag,
                'volume_size': vol_size,
                'volume_az':   vol_az,
                'volume_state': vol_state,
            })

            print(f"  ✅  Created  : {snap_id}")
            print(f"      Volume  : {vol_id} ({name_tag})")
            print(f"      Size    : {vol_size} GiB | AZ: {vol_az} | State: {vol_state}")
            print(f"      Desc    : {snap_description}\n")

        except Exception as e:
            error_log.append({'volume_id': vol_id, 'error': str(e)})
            print(f"  ❌  FAILED   : {vol_id} — {str(e)}\n")

    #── PHASE 3: Cleanup old snapshots ────────────────────────────────────────
    print(f"🧹  PHASE 3: Cleaning Up Snapshots Older Than {RETENTION_DAYS} Days")
    print(f"{'-'*65}")

    #Only fetch snapshots created by this Lambda (tagged with CreatedBy)
    old_snaps_response = ec2.describe_snapshots(
        OwnerIds = ['self'],
        Filters  = [
            {'Name': 'tag:CreatedBy', 'Values': ['Lambda-EBSSnapshotManager']},
            {'Name': 'status',        'Values': ['completed']}
        ]
    )
    all_managed_snaps = old_snaps_response.get('Snapshots', [])
    print(f"  Total managed snapshots found: {len(all_managed_snaps)}")

    snaps_to_delete = [
        s for s in all_managed_snaps
        if s['StartTime'] < cutoff
    ]
    print(f"  Snapshots older than {RETENTION_DAYS} days: {len(snaps_to_delete)}\n")

    for snap in snaps_to_delete:
        snap_id   = snap['SnapshotId']
        snap_date = snap['StartTime'].strftime('%Y-%m-%d')
        snap_vol  = snap.get('VolumeId', 'N/A')
        snap_desc = snap.get('Description', '')
        age_days  = (now - snap['StartTime']).days

        try:
            ec2.delete_snapshot(SnapshotId=snap_id)
            deleted_snapshots.append({
                'snapshot_id': snap_id,
                'volume_id':   snap_vol,
                'created':     snap_date,
                'age_days':    age_days
            })
            print(f"  🗑️   Deleted : {snap_id}")
            print(f"       Volume : {snap_vol}")
            print(f"       Date   : {snap_date} ({age_days} days old)\n")

        except Exception as e:
            error_log.append({'snapshot_id': snap_id, 'error': str(e)})
            print(f"  ❌  FAILED to delete {snap_id} — {str(e)}\n")

    if not snaps_to_delete:
        print("  ✔️   No old snapshots to clean up.\n")

    #── Final Summary ─────────────────────────────────────────────────────────
    print(f"{'='*65}")
    print(f"  SUMMARY")
    print(f"{'='*65}")
    print(f"  Volumes discovered  : {len(volumes)}")
    print(f"  Snapshots created   : {len(created_snapshots)}")
    print(f"  Snapshots deleted   : {len(deleted_snapshots)}")
    print(f"  Errors              : {len(error_log)}")

    if created_snapshots:
        print(f"\n  Newly Created:")
        for s in created_snapshots:
            print(f"    📸  {s['snapshot_id']}  ←  {s['volume_id']} ({s['volume_name']})")

    if deleted_snapshots:
        print(f"\n  Cleaned Up:")
        for s in deleted_snapshots:
            print(f"    🗑️   {s['snapshot_id']}  |  {s['age_days']} days old")

    if error_log:
        print(f"\n  Errors:")
        for e in error_log:
            print(f"    ❌  {e}")

    print(f"{'='*65}")

    return {
        'statusCode': 200,
        'body': {
            'volumes_found':      len(volumes),
            'snapshots_created':  [s['snapshot_id'] for s in created_snapshots],
            'snapshots_deleted':  [s['snapshot_id'] for s in deleted_snapshots],
            'errors':             error_log
        }
    }
```
### After Test Run
<img width="1470" height="423" alt="Pasted Graphic 29" src="https://github.com/user-attachments/assets/d0db3256-ec9c-4884-9003-b8e029065f71" />
<img width="753" height="360" alt="Pasted Graphic" src="https://github.com/user-attachments/assets/f6252f9e-21a0-4a84-9788-aaf3e1225167" />
<img width="830" height="200" alt="Pasted Graphic 1" src="https://github.com/user-attachments/assets/3305516b-f13b-41f8-9903-0c58599f4de2" />
<img width="747" height="353" alt="Pasted Graphic 2" src="https://github.com/user-attachments/assets/55cc7b52-54a3-4957-945f-59a910c892d4" />
<img width="759" height="142" alt="Pasted Graphic 3" src="https://github.com/user-attachments/assets/f5ddad25-597e-45e7-a6be-6c33c994a2ec" />









