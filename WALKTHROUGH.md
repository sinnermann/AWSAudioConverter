# 📖 Step-by-Step AWS Console Walkthrough: Building Audio Converter using AWS Polly

A complete manual build guide for the **Serverless Text-to-Speech Audio Converter** using **Amazon Polly**, **AWS IAM**, **Amazon S3**, and **AWS Lambda (Python)** in `us-east-1`.

---

## 🏗️ 8-Step Build Overview

- **Step 1:** Test **Amazon Polly** Text-to-Speech in the AWS Console.
- **Step 2 & 3:** Create the IAM Execution Role (`PollyTranslationRole`) with Polly, S3, and CloudWatch permissions.
- **Step 4:** Create Source and Destination S3 buckets.
- **Step 5 & 7:** Create `PollyTranslationFunction` (Python) and deploy the `boto3` synthesis script.
- **Step 6:** Configure the S3 `PUT` (`.txt` suffix) event trigger and destination.
- **Step 8:** Upload a `.txt` file and verify the generated `.mp3` output.

---

## Step 1: Explore & Test Amazon Polly

Search for **Polly** in the AWS Console, select a voice (e.g., _Emma_), enter sample text, and click **Listen** to verify synthesis:
![Amazon Polly Text-to-Speech Console](images/polly2.png)

## Step 2 & 3: Create IAM Execution Role (`PollyTranslationRole`)

Create an IAM role for **Lambda** and attach three managed policies: `AmazonPollyFullAccess`, `AmazonS3FullAccess`, and `AWSLambdaBasicExecutionRole`. Name the role `PollyTranslationRole`.
![IAM Role Created Successfully](images/createdRole.png)

## Step 4: Create Source & Destination S3 Buckets

Create two buckets in Amazon S3: a source bucket (`textfile-source-bucket-1`) and a destination bucket (`destination-audio-bucket-2`).
![Destination S3 Bucket Created](images/createdBucket2.png)

## Step 5 & 7: Create & Deploy Lambda Function (`PollyTranslationFunction`)

Create a Python Lambda function using `PollyTranslationRole`, paste the `boto3` Polly script into `lambda_function.py`, and click **Deploy**.
![Lambda Function Deployed Successfully](images/success.png)

## Step 6: Configure S3 Event Trigger & Destination

Add an S3 trigger to your Lambda function for `PUT` events with a `.txt` suffix from `textfile-source-bucket-1`, and set up the destination bucket (`destination-audio-bucket-2`).
![Lambda Trigger and Destination Connected](images/triggerDestination.png)

## Step 8: Test the Audio Converter

Upload a `.txt` file to the source S3 bucket and check the destination bucket to download the automatically generated `.mp3` file.
![Generated MP3 File in Destination Bucket](images/result.png)
