# Automated Document Processing System using AWS Serverless
## Project Overview

**A smart document processing system that automatically processes uploaded files in real-time. Supports images, PDFs, spreadsheets, and text files with intelligent processing capabilities including compression, text extraction, and data analysis.**

## Key Features

**✅ Real-time Processing** - Instant processing on file upload

**✅ Multi-format Support** - Images, PDFs, CSV, Text files

**✅ Intelligent Processing** - Smart compression, text extraction, data analysis

**✅ Cost Optimized** - Monthly cost approx ₹2-3 only

**✅ Enterprise Ready** - Scalable and secure architecture

**✅ Instant Alerts** - Real-time notifications via SMS/Email

## 🏗️ System Architecture

![](./img/architecter.png)

## Comprehensive Implementation Guide

### Pre-requisites Checklist

**✅ Active AWS Account**

**✅ Basic understanding of AWS services**

**✅ Python programming knowledge**

**✅ Access to AWS Management Console**

## Phase 1: Infrastructure Setup

### Step 1: Create Secure S3 Bucket

**Implementation Steps:**

**1.Access AWS Management Console**

**2.Navigate to S3 Service**

```bash
Services → Storage → S3
```

**3.Initialize Bucket Creation**

Click "Create bucket" button

**4.Configure Bucket Properties**

Bucket name: `document-processor-piyush`

AWS Region: Asia Pacific (Mumbai) ap-south-1

Object Ownership: ACLs disabled (recommended)

Block Public Access: Keep all settings enabled

**5.Finalize Creation**

Click "Create bucket"

Verify bucket appears in S3 dashboard

![](./img/create%20bucket.png)

### Step 2: Establish SNS Notification System

**Implementation Steps:**
**1.Access Simple Notification Service**
```bash
Services → Application Integration → SNS
```
**2.Create Notification Topic**

Click "Create topic"

Type: Standard

Name: `document-processor-alerts`

Display name: DocProcessor

Click "Create topic"

**3.Configure Subscriptions**

Select created topic

Click "Create subscription"

Protocol: Email (or SMS for text messages)

Endpoint: your-email@domain.com

Click "Create subscription"

**4.Verify Subscription**

Check email for confirmation message

Click confirmation link

Status should show "Confirmed"

![](./img/sns.png)


##  Phase 2: Processing Engine Setup

### Step 3: Create Lambda Function

**Implementation Steps:**

**1.Access AWS Lambda Service**
```bash
Services → Compute → Lambda
```
**2.Initialize Function Creation**

Click "Create function"

**3.Configure Basic Settings**

Function name: `document-processor`

Runtime: Python 3.9

Architecture: x86_64

Execution role: Create new role with basic Lambda permissions

**4.Complete Creation**

Click "Create function"

Wait for function to be created

![](./img/create%20fun.png)


### Step 4: Deploy Dependencies Layer

**1.Create Lambda Layer**

Lambda Console → Layers → Create layer

Name: document-processor-dependencies

Upload: document-processor-dependencies.zip

Compatible runtimes: Python 3.9

Click "Create"

![](./img/layers.png)

**2.Attach Layer to Function**

Navigate to your Lambda function

Layers section → Click "Add a layer"

Custom layers → Select your layer

Click "Add"

## Phase 3: Core Implementation

**Implementation Steps:**

**.1Access Lambda Function Code**

Navigate to your Lambda function

Click "Code" tab

**2.Deploy Processing Logic**

Replace existing code with complete Python solution

Ensure all code is properly pasted

Click "Deploy" to save changes

**3.Configure Environment Variables**

Go to Configuration → Environment variables

Click "Edit"

Add variable:

Key: `SNS_TOPIC_ARN`

Value: `arn:aws:sns:ap-south-1:528471666387:document-processor-alerts`

Click "Save"

### Step 6: Optimize Function Configuration

**Performance Tuning:**

**1.Basic Settings**

Timeout: 5 minutes

Memory: 1024 MB

Ephemeral storage: 512 MB

**2.Advanced Settings**

Concurrency: No reserved concurrency

Async invocation: 2 retry attempts


## Phase 4: Security & Permissions

### Step 7: Configure IAM Permissions

**Implementation Steps:**

**1.Access IAM Console**
```bash
Services → Security, Identity, & Compliance → IAM
```
**2.Locate Execution Role**
Go to Roles

Search for your Lambda execution role

Role name typically: `document-processor-engine-role-xxxx`

**3.Attach Required Policies**

Click on role name

Click "Add permissions" → "Attach policies"

Attach these managed policies:

`AmazonS3FullAccess`

`AmazonSNSFullAccess`

`CloudWatchLogsFullAccess`

![](./img/iam.png)


## Phase 5: Integration & Automation

### Step 8: Configure S3 Trigger

**Implementation Steps:**

**1.Access Lambda Function Triggers**

Navigate to your Lambda function

Scroll to Function overview

Click "Add trigger"

**2.Configure S3 Source**

Trigger configuration: S3

Bucket: document-processor-piyush

Event type: All object create events

Prefix: (leave empty)

Suffix: (leave empty)

**3.Acknowledge Recursion**

Check "Recursive invocation" acknowledgment

Click "Add"

![](./img/trigger.png)

## Phase 6: Testing & Validation

### Step 9: Comprehensive System Testing

**Test File Preparation:**

**Prepare these test files:**

**Image File: sample-photo.jpg (any JPEG image)**

**Document: sample-report.pdf (any PDF document)**

**Data File: sample-data.csv (spreadsheet data)**

**Text File: sample-notes.txt (text content)**

### Execution Steps:

**1Upload Test Files**

```bash
S3 Console → document-processor-piyush → Upload
→ Add files → Upload
```
![](./img/image%20upload.png)

**2.Monitor Processing**

CloudWatch Logs: Check Lambda execution logs

S3 Bucket: Verify processed files in organized folders

Email/SMS: Confirm notification delivery
![](./img/sms-alert.jpg)

**3.Validate Output Structure**
```bash
document-processor-piyush/
├── original-upload.jpg
├── compressed/original-upload.jpg
├── thumbnails/original-upload.jpg
├── extracted/sample-report.txt
├── reports/sample-data_report.txt
└── analysis/sample-notes_analysis.txt
```
Expected Notifications:
```bash
📄 Document Processing Complete

File: sample-photo.jpg
Status: success
Message: Image processed successfully
📷 Compressed: compressed/sample-photo.jpg
🖼️ Thumbnail: thumbnails/sample-photo.jpg
```
## Phase 7: Monitoring & Maintenance
### Step 10: Establish Monitoring

**CloudWatch Dashboard:**
**1.Access CloudWatch**
```bash
Services → Management & Governance → CloudWatch
```
**2.Monitor Key Metrics**

Lambda: Invocations, Duration, Errors

S3: Bucket size, Number of objects

SNS: Number of notifications delivered

**3.Set Up Alerts**

Create alarms for processing failures

Monitor error rates

Track resource utilization

## Success Metrics

Key Performance Indicators:
✅ Processing Success Rate: >99%

✅ Average Processing Time: <30 seconds

✅ System Availability: 99.9%

✅ Cost Efficiency: <₹2 monthly

✅ User Satisfaction: Instant notifications

🎉 Your Automated Document Processing System is Now Operational!

## Operational Workflow Summary
Document Upload → User uploads file to S3 bucket

Automatic Trigger → S3 event triggers Lambda function

Smart Processing → File type detection and appropriate processing

Output Generation → Processed files saved in organized structure

Instant Notification → Status alert sent via preferred channel

Result Verification → User checks processed outputs

Ready to transform your document processing workflow! 🚀

