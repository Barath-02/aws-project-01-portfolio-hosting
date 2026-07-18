# Deployment Guide

## Project Objective

Deploy a static portfolio website using Amazon S3 Static Website Hosting while following AWS best practices and staying within the AWS Free Tier.

---

## Prerequisites

Before starting this project, ensure you have:

- An AWS Account
- A static website (HTML, CSS, JavaScript)
- Basic understanding of Amazon S3

---

## Step 1: Create an Amazon S3 Bucket

1. Sign in to the AWS Management Console.
2. Navigate to **Amazon S3**.
3. Click **Create bucket**.
4. Enter a unique bucket name.
5. Select the AWS Region (Asia Pacific - Mumbai).
6. Create the bucket using the default settings.

---

## Step 2: Configure Static Website Hosting

1. Open the bucket.
2. Navigate to **Properties**.
3. Scroll to **Static Website Hosting**.
4. Click **Edit**.
5. Enable **Static Website Hosting**.
6. Set:

- Index document: `index.html`

7. Save the configuration.

---

## Step 3: Upload Website Files

Upload the following files and folders:

- index.html
- css/
- js/
- assets/

Verify that all files are uploaded successfully.

---

## Step 4: Configure Public Access

Navigate to:

**Permissions → Block Public Access**

Disable Block Public Access for the bucket to allow the website to be accessed publicly.

---

## Step 5: Configure Bucket Policy

Add a Bucket Policy to allow public read access to website objects.

Verify that the policy is saved successfully.

---

## Step 6: Verify Website Deployment

Open the **S3 Website Endpoint**.

Confirm that:

- The website loads successfully.
- CSS is applied correctly.
- Images are displayed.
- Navigation functions correctly.

---

## Deployment Result

The portfolio website was successfully deployed using Amazon S3 Static Website Hosting and is publicly accessible through the S3 Website Endpoint.
