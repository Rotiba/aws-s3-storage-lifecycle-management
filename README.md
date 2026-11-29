# AWS S3 Storage and Lifecycle Management Lab

## Project Overview

A hands-on AWS cloud storage project demonstrating
Amazon S3 object storage, secure access management,
AWS CLI operations and data integrity verification.

The project also documents storage lifecycle
management and cost optimisation concepts as part
of my AWS Solutions Architect learning portfolio.

## Project Objectives

- Create and configure an Amazon S3 bucket.
- Manage objects using AWS CLI.
- Configure secure access using IAM roles.
- Upload and download files.
- Verify file integrity using SHA-256.
- Understand S3 versioning and encryption.
- Understand S3 storage classes.
- Design automated lifecycle rules.
- Optimise cloud storage costs.

## AWS Services and Technologies

- Amazon S3
- Amazon EC2
- AWS IAM
- AWS STS
- AWS CLI
- Amazon Linux 2023
- SHA-256
- S3 Lifecycle Management

## AWS Region

Europe (London) - eu-west-2

## Reference Architecture

```mermaid
flowchart TD
    EC2[Amazon EC2 - AWS CLI]
    IAM[IAM Role and Permissions]

    subgraph S3[Amazon S3 Storage]
        Standard[S3 Standard]
        IA[S3 Standard-IA]
        Glacier[S3 Glacier Flexible Retrieval]
    end

    IAM -.->|Authorised access| EC2
    EC2 -->|Upload and Download| Standard
    Standard -->|Day 30| IA
    IA -->|Day 90 from creation| Glacier
```

The lifecycle transitions shown above are
illustrative reference settings rather than
verified deployed lifecycle rules.

## Practical Implementation

1. Created an Amazon S3 bucket.
2. Configured IAM role-based access.
3. Connected to an Amazon EC2 instance.
4. Verified AWS CLI availability.
5. Verified IAM identity using AWS STS.
6. Created a local test file.
7. Uploaded the file to Amazon S3.
8. Downloaded the file from Amazon S3.
9. Verified file integrity using SHA-256.

## AWS CLI Commands

### Verify AWS Identity

```bash
aws sts get-caller-identity
```

### List Bucket Contents

```bash
aws s3 ls s3://YOUR-BUCKET-NAME/
```

### Create a Test File

```bash
echo "Hello AWS!" > aws-lab-test.txt
```

### Upload an Object

```bash
aws s3 cp aws-lab-test.txt s3://YOUR-BUCKET-NAME/
```

### Download an Object

```bash
aws s3 cp s3://YOUR-BUCKET-NAME/aws-lab-test.txt downloaded-test.txt
```

### Verify File Integrity

```bash
sha256sum aws-lab-test.txt downloaded-test.txt
```

Matching SHA-256 hashes confirmed that the
original and downloaded files were identical.

## S3 Storage Classes

| Storage Class | Typical Use Case |
|---|---|
| S3 Standard | Frequently accessed data |
| S3 Intelligent-Tiering | Changing access patterns |
| S3 Standard-IA | Infrequently accessed data |
| S3 One Zone-IA | Re-creatable infrequently accessed data |
| S3 Glacier Instant Retrieval | Archives requiring immediate access |
| S3 Glacier Flexible Retrieval | Long-term archives |
| S3 Glacier Deep Archive | Long-term retention |

## S3 Lifecycle Management

Lifecycle rules automate object transitions
between storage classes and can expire objects
when they are no longer required.

### Example Lifecycle Strategy

| Object Age | Storage Class |
|---|---|
| Day 0 | S3 Standard |
| Day 30 | S3 Standard-IA |
| Day 90 | S3 Glacier Flexible Retrieval |

Transition charges, minimum storage durations,
object size restrictions and retrieval costs
must be considered before applying lifecycle rules.

## Example Lifecycle Configuration

```json
{
  "Rules": [
    {
      "ID": "ArchiveDataLifecycle",
      "Status": "Enabled",
      "Filter": {
        "Prefix": "archive/"
      },
      "Transitions": [
        {
          "Days": 30,
          "StorageClass": "STANDARD_IA"
        },
        {
          "Days": 90,
          "StorageClass": "GLACIER"
        }
      ]
    }
  ]
}
```

This is an example configuration for learning
purposes. It is not a verified deployed rule.

## Data Protection Concepts

### S3 Versioning

Maintains multiple versions of objects and helps
recover from accidental overwrites and deletions.

### S3 Encryption

- SSE-S3: S3-managed encryption keys.
- SSE-KMS: AWS KMS-managed encryption keys.
- SSE-C: Customer-provided encryption keys.

### S3 Block Public Access

Helps prevent unintended public access to
S3 buckets and objects.

## Troubleshooting

| Issue | Recommended Action |
|---|---|
| Access Denied | Review IAM and bucket policies |
| Missing Credentials | Verify EC2 IAM role association |
| Object Not Found | Verify bucket name and object key |
| Incorrect File Integrity | Compare SHA-256 hashes |
| Unexpected Charges | Review storage, requests and retrieval costs |

## Practical Results

- Successfully created an S3 bucket.
- Established IAM role-based access.
- Successfully uploaded and downloaded a file.
- Verified matching SHA-256 hashes.
- Demonstrated secure cloud storage operations
  without manually configuring permanent access keys.

## Security Best Practices

- Enable S3 Block Public Access where appropriate.
- Apply least-privilege IAM permissions.
- Use encryption at rest and in transit.
- Consider versioning for important data.
- Never publish AWS credentials.
- Review bucket permissions regularly.

## Cost Optimisation

- Select appropriate storage classes.
- Configure suitable lifecycle rules.
- Review object retention requirements.
- Consider retrieval and transition charges.
- Remove unnecessary objects and resources.
- Monitor AWS billing and Cost Explorer.

## Skills Demonstrated

- AWS Cloud Storage
- Amazon S3 Administration
- IAM Access Management
- AWS CLI Operations
- Data Integrity Verification
- Cloud Security
- Storage Lifecycle Design
- Cloud Cost Optimisation
- Technical Documentation

## Future Enhancements

- Practical S3 lifecycle rule validation
- S3 Versioning and Object Recovery
- Cross-Region Replication
- AWS KMS Encryption
- S3 Event Notifications
- Terraform S3 Automation

## Author

Rotiba Oluwafemi David

Network Infrastructure and Cloud Technology Professional

AWS Solutions Architect Learning Portfolio
S3 storage and lifecycle management lab documentation
