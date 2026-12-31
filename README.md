# Secure Static Website Hosting on AWS with Terraform

This repository contains Terraform Infrastructure-as-Code (IaC) to deploy a secure, scalable static website on AWS using **Amazon S3** and **Amazon CloudFront**. Built as a cloud resume hosting architecture, this project demonstrates modern AWS security practices—specifically restricting public S3 bucket access and enforcing Origin Access Control (OAC)—alongside automated cache invalidation.

---

## Architecture Overview

```text
[ End User (HTTPS) ]
         │
         ▼
[ Amazon CloudFront ]  ──(Automated Cache Invalidation)
         │
         │  Signed Requests (SigV4 via OAC)
         ▼
[ Private Amazon S3 Bucket ] (All Public Access Blocked)
```

---

## How It Works

1. **Private Storage Layer (`aws_s3_bucket` & `aws_s3_bucket_public_access_block`):** An S3 bucket in `us-east-2` stores the static site assets (`index.html`). All four public access block settings are enabled, ensuring the bucket cannot be accessed directly via public S3 URLs.
2. **Global Content Delivery (`aws_cloudfront_distribution`):** CloudFront caches and serves the website globally from edge locations with low latency. It automatically redirects all HTTP traffic to HTTPS (`redirect-to-https`) and uses AWS's managed `CachingOptimized` policy.
3. **Zero-Trust Origin Access (`aws_cloudfront_origin_access_control` & `aws_s3_bucket_policy`):** Instead of using legacy Origin Access Identity (OAI) or making the bucket public, this setup uses Origin Access Control (OAC) with Signature Version 4 (`sigv4`) request signing. The S3 bucket policy strictly allows `s3:GetObject` requests originating only from this specific CloudFront distribution ARN.
4. **Automated Cache Invalidation (`action` & `terraform_data`):** Uses Terraform's native `action` blocks and lifecycle triggers (`after_create`, `after_update`) to automatically invalidate the CloudFront edge cache (`/*`) whenever infrastructure updates occur, ensuring users receive the latest version of the site without manual intervention.

---

## Key Cloud & DevOps Concepts Demonstrated

* **Principle of Least Privilege:** S3 bucket policies are scoped tightly to the `amazonaws.com` service principal and verified via `AWS:SourceArn` conditions.
* **Defense in Depth:** Enforces encryption in transit (HTTPS) and blocks public S3 ACLs/policies at the account/bucket level.
* **Declarative IaC & Lifecycle Automation:** Replaces manual console clicks and external shell scripts with native Terraform lifecycle actions for cache management.
* **Performance Optimization:** Leverages AWS managed cache policies (`CachingOptimized`) to maximize cache hit ratios and minimize origin requests.

---

## Key Engineering Challenges & Troubleshooting Log

Building and stabilizing this Terraform configuration required diagnosing and resolving several real-world IaC and state management issues:

* **Remote S3 Backend Configuration & Block Consolidation:**
  * **Issue:** Splitting or misplacing the `backend "s3"` block caused initialization errors, and `terraform init` failed with `NoSuchBucket` when the remote state bucket (`teflon-terra-state`) had not been provisioned beforehand.
  * **Root Cause & Fix:** Consolidated the `required_providers` and `backend "s3"` configurations inside a single top-level `terraform {}` block in `us-east-2` and pre-created the remote state bucket before initializing state locking and storage.
* **Global S3 Bucket Namespace Collisions:**
  * **Issue:** Running `terraform apply` threw `BucketAlreadyOwnedByYou` / naming conflict errors when referencing an existing bucket name (`my-resume-aws-cloud99`).
  * **Root Cause & Fix:** Verified state tracking versus pre-existing AWS resources so Terraform cleanly manages the lifecycle of the private origin bucket without namespace conflicts.
* **Zero-Trust Origin Access & Cache Freshness:**
  * **Issue:** Blocking all public S3 access prevents direct browser testing, while CloudFront edge caching can serve stale assets after updates.
  * **Root Cause & Fix:** Paired CloudFront Origin Access Control (OAC) with a least-privilege bucket policy (`AWS:SourceArn`) and native Terraform lifecycle `action` triggers to automate `/*` cache invalidations on updates.

---

## Prerequisites

* **Terraform** (with support for `action` lifecycle blocks)
* **AWS CLI** configured with appropriate IAM permissions (S3, CloudFront, IAM)
* **An AWS Account**

---

## Deployment Instructions

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd Terraform---NodeJs-Cloudfront-S3
   ```

2. **Initialize Terraform:**
   ```bash
   terraform init
   ```

3. **Preview the infrastructure changes:**
   ```bash
   terraform plan
   ```

4. **Deploy the stack:**
   ```bash
   terraform apply
   ```

5. **Upload your website files:**
   Once deployed, upload your `index.html` and static assets to the S3 bucket:
   ```bash
   aws s3 sync ./website s3://my-resume-aws-cloud99
   ```

6. **Access the live site:**
   Retrieve the generated CloudFront domain name from your Terraform outputs (`terraform output cloudfront_url`) and open it in your browser.

---

## Clean Up

To avoid ongoing AWS charges, destroy the provisioned resources when finished:

```bash
terraform destroy
```
