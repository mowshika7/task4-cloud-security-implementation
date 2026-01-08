AWS S3 Secure Bucket Setup:-

This project demonstrates how to securely configure an Amazon S3 bucket by restricting access to a specific IAM user and blocking all public access.

Objective:-

Create a secure S3 bucket

Block public access completely

Allow only authorized IAM user access

Follow least privilege security principle

Technologies Used:-

Amazon S3

AWS IAM

Configuration Summary:-

Bucket Name: security-demo-bucket-mowsh

Region: Asia Pacific (Mumbai)

Public Access: Blocked

Access Type: Private

IAM Access:-

A specific IAM user is granted read-only access to the bucket using IAM permissions and bucket policy.

Can list bucket contents

Can read objects

Cannot upload, delete, or modify files

Security Measures:-

Public access blocked at bucket level

Access restricted using IAM user

Read-only permissions applied

No write or delete permissions

Outcome:-
The S3 bucket is securely configured and accessible only to the authorized IAM user.
Public and unauthorized access is fully restricted.
