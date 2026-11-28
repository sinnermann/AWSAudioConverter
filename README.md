# 🔊 Serverless Text-to-Speech Audio Converter on AWS (S3 + Lambda + Amazon Polly)

👉 **[Click here to view the full Step-by-Step AWS Console Walkthrough & Screenshots](WALKTHROUGH.md)**

An event-driven, serverless text-to-speech pipeline built on AWS that automatically converts uploaded `.txt` files into spoken `.mp3` audio files using **Amazon S3**, **AWS Lambda (Python)**, and **Amazon Polly**.

## 🏗️ How It Works

1. **Text Ingestion (`Amazon S3` - Source Bucket):** Upload a `.txt` file to the source S3 bucket (`textfile-source-bucket-1`).
2. **Event Trigger (`S3 Event Notification`):** The `PUT` event with a `.txt` suffix triggers `PollyTranslationFunction` (AWS Lambda).
3. **AI Speech Synthesis (`AWS Lambda` + `Amazon Polly`):** Lambda reads the text, sends it to **Amazon Polly** (`VoiceId='Emma'`), and saves the resulting `.mp3` file to the destination S3 bucket (`destination-audio-bucket-2`).

## 🛠️ AWS Services Used

- **Amazon S3:** Stores input text files and generated `.mp3` audio files.
- **AWS Lambda (Python):** Event-driven compute (`boto3`) orchestrating S3 and Polly.
- **Amazon Polly:** AI Text-to-Speech service converting written text into speech (`Emma`).
- **AWS IAM:** Custom execution role (`PollyTranslationRole`) granting necessary permissions.

## 🐛 Troubleshooting & Lessons Learned

- **Lambda Execution Role Settings:** Find custom role selections under **Additional settings** > **Custom execution role** when creating functions.
- **3,000-Character Limit:** Amazon Polly's synchronous `SynthesizeSpeech` API has a 3,000 billed-character limit per request; longer files should be split into smaller chunks.

## 📂 Repository Structure

- `lambda_function.py` — Python Lambda code handling S3 text retrieval and Polly synthesis
- `WALKTHROUGH.md` — Complete step-by-step AWS Management Console build guide with screenshots
- `images/` — Console screenshots covering Polly testing, IAM roles, S3, Lambda, and output files
