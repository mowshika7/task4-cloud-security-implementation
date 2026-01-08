AWS S3 Security Configuration

This project demonstrates secure configuration of an Amazon S3 bucket using AWS security best practices. The objective is to restrict access, prevent public exposure, and allow only an authorized IAM user to access the bucket in read-only mode.

Project Objective

Configure an Amazon S3 bucket securely

Allow access only to a specific IAM user

Block all public access

Apply least privilege principle

AWS Services Used

Amazon S3

AWS IAM

Bucket Details

Bucket Name: security-demo-bucket-mowsh

Region: Asia Pacific (Mumbai)

Public Access: Blocked

IAM User Access

The following IAM user has read-only access to the bucket:

arn:aws:iam::066533305420:user/security-user

Bucket Policy
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowListBucket",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::066533305420:user/security-user"
      },
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::security-demo-bucket-mowsh"
    },
    {
      "Sid": "AllowGetObject",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::066533305420:user/security-user"
      },
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::security-demo-bucket-mowsh/*"
    }
  ]
}

Security Measures Implemented

Public access blocked at bucket level

Access restricted using IAM user and bucket policy

Only read permissions granted

No write or delete permissions

Outcome

The S3 bucket is securely configured and accessible only by the specified IAM user. Public and unauthorized access is completely restricted.
