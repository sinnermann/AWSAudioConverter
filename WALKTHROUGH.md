# 📖 Step-by-Step AWS Console Walkthrough: Building Audio Converter using AWS Polly

This guide documents the complete manual build of the **Blog/Book Audio Converter using AWS Polly**, which leverages **Amazon S3**, **AWS Lambda (Python)**, **AWS IAM**, and **Amazon Polly** to convert uploaded `.txt` files into natural-sounding `.mp3` speech audio.

![Architecture Overview](images/the_project.png)

---

## 🏗️ 8-Step Build Plan

- **Step 1:** Log into the AWS Account and explore **Amazon Polly** Text-to-Speech.
- **Step 2 & 3:** Create an IAM Policy & IAM Execution Role (`PollyTranslationRole`) with Polly, S3, and CloudWatch Logs permissions.
- **Step 4:** Create two S3 buckets (Source text bucket and Destination audio bucket).
- **Step 5:** Create and configure the AWS Lambda function (`PollyTranslationFunction`).
- **Step 6:** Configure S3 Event Notification (`PUT`, `.txt` suffix) and Lambda Destination.
- **Step 7:** Write and deploy the Python Lambda function code (`lambda_function.py`).
- **Step 8:** Test the end-to-end audio converter and download the generated `.mp3` file.

---

## Step 1: Log into AWS Account & Explore Amazon Polly

**Amazon Polly** is a cloud-based Text-to-Speech (TTS) service from AWS that converts written text into natural-sounding speech using advanced AI—making blog posts, articles, newsletters, and book excerpts accessible to wider audiences.

1. Log in to the AWS Management Console (`us-east-1`), type **`Polly`** in the top search bar, and click **Amazon Polly** -> **Try Polly**:

![Search Amazon Polly in AWS Console](images/polly.png)

2. In the **Text-to-Speech** playground, you can test different engines (_Generative_, _Long-Form_, _Neural_, _Standard_), languages, and voices (e.g., _Amy_, _Emma_), enter sample text, and click **Listen** to preview the audio:

![Amazon Polly Text-to-Speech Playground](images/polly2.png)

---

## Step 2 & 3: Create IAM Policy & IAM Execution Role (`PollyTranslationRole`)

After testing Amazon Polly, create an IAM Role so AWS Lambda has permission to read text files from S3, call Amazon Polly, write `.mp3` audio files to S3, and send logs to CloudWatch:

1. Search for **IAM** in the top AWS search bar and open the **IAM** console:

![Open IAM Service](images/IAM.png)

2. In the left navigation sidebar, click **Roles** -> **Create role**:

![IAM Roles Dashboard](images/IAM_Roles.png)

3. Select **Trusted entity type:** `AWS service`, select **Use case:** `Lambda`, and click **Next**:

![Select Lambda Trusted Entity](images/role.png)

4. Search for and attach these **3 AWS managed policies**:
   - **`AmazonPollyFullAccess`** (grants access to Amazon Polly `SynthesizeSpeech`)

![Attach AmazonPollyFullAccess Policy](images/pollyPermissions.png)

- **`AmazonS3FullAccess`** (grants read/write access to the source and destination S3 buckets)

![Attach AmazonS3FullAccess Policy](images/pollyPermissions2.png)

- **`AWSLambdaBasicExecutionRole`** (allows Lambda to write execution logs to Amazon CloudWatch)

![Attach AWSLambdaBasicExecutionRole Policy](images/pollyPermissions3.png)

5. Click **Next**, enter **Role name:** `PollyTranslationRole`, and review the trust policy and attached permissions:

![Configure IAM Role Name](images/RoleName.png)

![Review Attached Permissions](images/RoleName2.png)

6. Click **Create role**—confirm `PollyTranslationRole` appears with a green success banner:

![IAM Role Created Successfully](images/createdRole.png)

---

## Step 4: Create Source and Destination S3 Buckets

Create two S3 buckets: a **Source Bucket** where `.txt` files are uploaded, and a **Destination Bucket** where converted `.mp3` audio files are saved:

1. Open the **Amazon S3** console, click **Create bucket**, enter your source bucket name (`textfile-source-bucket-1`), and click **Create bucket**:

![Create Source S3 Bucket](images/bucketName.png)

![Source S3 Bucket Created](images/createdBucket.png)

2. Repeat the process to create your destination audio bucket (`destination-audio-bucket-2`):

![Destination S3 Bucket Created](images/createdBucket2.png)

---

## Step 5 & 7: Create, Configure & Deploy the Lambda Function (`PollyTranslationFunction`)

1. Open the **AWS Lambda** console and click **Create a function**:

![AWS Lambda Console](images/LambdaConsole.png)

2. Enter **Function name:** `PollyTranslationFunction` and select **Python** from the **Runtime** dropdown.
3. Scroll down to **Permissions**, expand **Additional settings**, turn on **Custom execution role**, select **`PollyTranslationRole`**, and click **Create function**:

![Select Custom Execution Role in Lambda](images/Lambda.png)

![Lambda Function Created](images/createdLaambda.png)

4. In the **Code** tab (`lambda_function.py`), remove the default boilerplate code, paste your Python `boto3` synthesis script, and click **Deploy**:

![Paste Python Code in Lambda Editor](images/code.png)

![Lambda Code Deployed Successfully](images/success.png)

---

## Step 6: Configure S3 Event Notification & Lambda Destination

Wire up the event-driven trigger so uploading a `.txt` file into the source bucket automatically invokes `PollyTranslationFunction`:

1. In the **Function overview** diagram, click **+ Add trigger**:

![Click Add Trigger on Lambda](images/trigger.png)

2. Select **S3**, choose your source bucket (`textfile-source-bucket-1`), select **Event types:** `PUT`, enter **Suffix:** `.txt`, check the recursive invocation acknowledgment box, and click **Add**:

![Configure S3 Event Trigger](images/trigger2.png)

3. Click **+ Add destination** on the right side of the diagram, select **S3 bucket**, and choose `destination-audio-bucket-2`, then click **Save**:

![Configure Lambda Destination](images/destFolder.png)

![Lambda Trigger and Destination Connected](images/triggerDestination.png)

---

## Step 8: Test the Audio Converter

1. Upload a `.txt` file into your source S3 bucket (`textfile-source-bucket-1`).
2. Open your destination S3 bucket (`destination-audio-bucket-2`)—the converted `.mp3` audio file (`test.mp3`) appears automatically:

![Generated MP3 File in Destination Bucket](images/result.png)

3. Click the `.mp3` file and click **Download** to listen to the synthesized speech output.

---

## 🐛 Difficulties & Troubleshooting Lessons Learned

1. **Updated AWS Lambda Console UI for Execution Roles:**
   - **Challenge:** Newer AWS Lambda console layouts replaced the legacy _"Change default execution role"_ section with **Custom execution role** nested under **Additional settings**.
   - **Solution:** Expanded **Additional settings** on the **Create function** page, toggled **Custom execution role** on, and selected `PollyTranslationRole`.
2. **Amazon Polly Character Limit on Large Text Files:**
   - **Challenge:** Uploading a large `.txt` file initially failed to produce an `.mp3` output in the destination bucket because Amazon Polly's synchronous `SynthesizeSpeech` API enforces a 3,000 billed-character limit per request.
   - **Solution:** Split the large `.txt` document into 3 smaller chunks and re-uploaded them—all 3 `.mp3` audio files were generated automatically in the destination bucket.
