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

### Source Code : lambda_function.py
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







