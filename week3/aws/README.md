# AWS S3 Cross-Account Access Setup

## Objective
Set up an S3 bucket that can be accessed by another AWS account (friend's account), with controlled permissions using a bucket policy — without making the bucket public.

## Setup

**Bucket:** `bharat-csvstat`
**Region:** Asia Pacific (Mumbai)
**Folders:**
- `input/` — files uploaded for processing
- `output/` — processed results

## Bucket Policy

Applied on the `bharat-csvstat` bucket to grant access to a specific external AWS account (`934747883435`):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowFriendListBucket",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::934747883435:root"
      },
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::bharat-csvstat"
    },
    {
      "Sid": "AllowFriendReadWrite",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::934747883435:root"
      },
      "Action": [
        "s3:GetObject",
        "s3:PutObject"
      ],
      "Resource": "arn:aws:s3:::bharat-csvstat/*"
    }
  ]
}
```

### Permissions granted
| Action | Allowed |
|---|---|
| List bucket contents | ✅ |
| Read/download objects | ✅ |
| Upload/write objects | ✅ |

## How Cross-Account Access Works

Both sides need to allow the action:

```
YOUR ACCOUNT                         FRIEND'S ACCOUNT
────────────────                    ─────────────────
S3 Bucket Policy                    IAM/Root identity
       │                                   │
       │       "I allow friend"            │
       └──────────────┬────────────────────┘
                      ↓
              Access is allowed
```

- The bucket policy (this account) authorizes the friend's account.
- The friend authenticates using their own AWS credentials (root or IAM user) and can then access the bucket per the granted permissions.

## Testing (via AWS CLI, from friend's account)

```bash
# Confirm identity
aws sts get-caller-identity

# List folders
aws s3 ls s3://bharat-csvstat/input/
aws s3 ls s3://bharat-csvstat/output/

# Upload a file to input/
echo "Hello from my friend's AWS account" > test.txt
aws s3 cp test.txt s3://bharat-csvstat/input/

# Verify upload
aws s3 ls s3://bharat-csvstat/input/

# Download from output/
aws s3 cp s3://bharat-csvstat/output/result.csv .

# Confirm delete is blocked (should fail with AccessDenied)
aws s3 rm s3://bharat-csvstat/input/test.txt
```

## Result

Cross-account access was successfully configured: the friend's account can list, read, and write objects in `bharat-csvstat`, but cannot delete objects, and the bucket remains private (no public access).

## Screenshots / Evidence

> Save these images in a `screenshots/` folder in your repo and keep the filenames below (or update the paths to match).

**1. Bucket structure — `input/` and `output/` folders**
<img width="1568" height="623" alt="Screenshot 2026-08-23 183257" src="https://github.com/user-attachments/assets/4ac34454-abdc-4f91-a2c3-c5eab68a3e2c" />


**2. Bucket policy (part 1) — List permission for friend's account**
<img width="1627" height="630" alt="Screenshot 2026-08-23 185356" src="https://github.com/user-attachments/assets/ee3ecd59-9659-4251-a394-c5a1ef5f1c62" />


**3. Bucket policy (part 2) — Get/Put permissions**
<img width="783" height="205" alt="Screenshot 2026-08-23 185403" src="https://github.com/user-attachments/assets/55fd36c3-204c-4b9d-a234-ede39161181b" />


**4. Block Public Access setting — confirms bucket is not fully public, access is policy-controlled**
<img width="1919" height="384" alt="Screenshot 2026-08-23 185330" src="https://github.com/user-attachments/assets/c1f1024e-e210-47ce-a1f1-82cd63a16423" />


**5. Friend's terminal — CLI test from their AWS account**
<img width="1600" height="900" alt="WhatsApp Image 2026-08-23 at 7 39 21 PM" src="https://github.com/user-attachments/assets/cc8f8d95-0884-4e83-98fb-038213e405a5" />


```
aws configure
aws s3 ls s3://bharat-csvstat
aws s3 ls s3://bharat-csvstat/input/
aws s3 cp test.txt s3://bharat-csvstat/input/
aws s3 ls s3://bharat-csvstat/input/
```

## Key Learnings
- Cross-account S3 access requires permission on **both** sides — the bucket policy and the accessing identity's own permissions.
- Using the account root ARN as the `Principal` allows any identity within that account (subject to their own IAM permissions) to use the delegated access — no need to create a dedicated IAM user in your own account.
- Root user permissions come from account identity, not IAM policy, so root can be used for quick testing — but a dedicated IAM user/role is recommended for regular use.
- Explicitly omitting `s3:DeleteObject` is an effective way to grant read/write without risking accidental deletion.
