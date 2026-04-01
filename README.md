#  AWS Serverless Media Processing Pipeline

##  1. Introduction

This project demonstrates a serverless media processing pipeline using Amazon Web Services (AWS). The system automatically processes uploaded images by resizing and adding watermarks using AWS Lambda, while leveraging Amazon S3 for storage.

The pipeline follows an event-driven architecture:

- Upload image → S3 bucket
- Trigger → Lambda function
- Process → Resize + watermark
- Store → Processed bucket

---

## 2. Architecture Overview

Workflow:
- User uploads image via pre-signed URL
- Image stored in Source S3 bucket
- S3 triggers Lambda function
- Lambda processes image
- Output stored in Processed S3 bucket
- Replication & lifecycle rules manage storage

---

##  3. AWS Services Used

- Amazon S3 – Storage (raw + processed images)
- AWS Lambda – Image processing
- AWS IAM – Role & permissions
- AWS KMS – Encryption keys
- CloudShell – Build Lambda layer

---

##  S3 Bucket Setup

###  Theory

**Amazon S3** stores data as objects inside buckets and provides:

* High durability (11 9’s)
* Scalability
* Secure storage with encryption

In this setup:

* **Raw bucket** → stores uploaded images
* **Processed bucket** → stores resized/watermarked images

---

##  1. Create the Source Bucket

###  Step-by-Step:

1. Go to AWS Console → S3

2. Click **Create bucket**

3. Enter details:

   * **Bucket name:** `raw-uploads-bucket-yourname`
   * **Region:** `us-east-1`

4. Scroll down:

   * **Uncheck "Block all public access"**
      Required for pre-signed URL uploads (temporary access)

5. Enable:

   * **Bucket Versioning → Enable**
      Keeps multiple versions of objects

6. Encryption:

   * Select **SSE-S3 (Amazon S3 managed keys)**
      Automatically encrypts all uploaded files

7. Click **Create bucket**

---

###  Explanation

* Versioning helps recover deleted files
* Encryption ensures data security
* Public access is not needed because pre-signed URLs provide secure upload

---

##  Configure CORS

###  Steps:

1. Open your bucket
2. Go to **Permissions tab**
3. Scroll to **CORS** → Click **Edit**
4. Paste:

```json
[{
  "AllowedHeaders": ["*"],
  "AllowedMethods": ["PUT","GET","HEAD"],
  "AllowedOrigins": ["*"],
  "ExposeHeaders": ["ETag"],
  "MaxAgeSeconds": 3000
}]
```

5. Click **Save changes**

---

###  Why CORS?

* Required for browser uploads
* Allows frontend apps to interact with S3

---

###  Screenshots (Source Bucket + CORS)

<img width="1908" height="834" src="https://github.com/user-attachments/assets/ded3be0e-2b39-412e-b52b-c288901c4fe8" />
<img width="1905" height="830" src="https://github.com/user-attachments/assets/79fbbecd-98d3-4243-a24d-259957e4d27c" />
<img width="1878" height="780" src="https://github.com/user-attachments/assets/d8178df4-ea3b-49ca-b8ec-2ddbd1994a2f" />
<img width="1899" height="668" src="https://github.com/user-attachments/assets/7c931b35-8f31-452b-88d5-b4064a611849" />

---

##  2. Create Processed Bucket

###  Theory

We use **AWS Key Management Service (KMS)** for stronger encryption.

---

###  Step-by-Step:

### Step 1: Create KMS Key

1. Go to KMS → Customer managed keys
2. Click **Create key**
3. Select:

   * Key type: **Symmetric**
   * Usage: **Encrypt and decrypt**
4. Give alias:

   * `processed-images-key`
5. Click **Finish**
6. Copy the **Key ARN**

---

### Step 2: Create Processed Bucket

1. Go to S3 → Create bucket

2. Enter:

   * Bucket name: `processed-images-bucket-yourname`
   * Region: `us-east-1`

3. Enable:

   * Versioning → Enable

4. Encryption:

   * Select **SSE-KMS**
   * Choose **Enter KMS ARN**
   * Paste your key ARN

5. Click **Create bucket**

---

###  Explanation

* KMS gives better security than SSE-S3
* Used in production environments

---

###  Screenshot

<img width="1916" height="721" src="https://github.com/user-attachments/assets/36e5816d-e301-4650-b047-89b94d4bc116" />

---

##  3. Create Lifecycle Rule on Source Bucket

###  Theory

Lifecycle rules automatically move objects to cheaper storage classes.

---

###  Step-by-Step:

1. Go to:
   S3 → raw-uploads-bucket → Management tab

2. Click:
   **Lifecycle rules → Create rule**

3. Enter:

   * Rule name: `MediaArchiveRule`
   * Prefix: `raw-uploads/`

4. Enable:
   ✔ Transition current versions

5. Add transitions:

   * After 30 days → Standard-IA
   * After 60 days → Glacier Flexible Retrieval

6. Click **Create rule**

---

###  Explanation

* Reduces cost automatically
* No manual cleanup needed

---

###  Screenshots

<img width="1884" height="785" src="https://github.com/user-attachments/assets/8183e741-074f-4ee7-82c0-01d5cd95b331" />
<img width="1887" height="648" src="https://github.com/user-attachments/assets/1ed08e46-846e-4204-a8f6-9bad667db6da" />
<img width="1905" height="740" src="https://github.com/user-attachments/assets/0b290d56-e43a-4a4d-9e1c-093d9d533d1a" />

---

##  4. Cross-Region Replication (CRR)

###  Theory

CRR copies objects to another region for:

* Disaster recovery
* Backup
* Global access

---

###  Step-by-Step:

### Step 1: Create Replica Bucket

1. Go to S3 → Create bucket
2. Name: `raw-uploads-replica-yourname`
3. Region: `eu-west-1`
4. Enable Versioning
5. Create bucket

---

### Step 2: Enable Replication

1. Open source bucket

2. Go to **Management tab → Replication rules**

3. Click **Create replication rule**

4. Configure:

   * Rule name: `ReplicateToEU`
   * Status: Enabled
   * Scope: Apply to all objects

5. Destination:

   * Choose **Browse S3**
   * Select replica bucket

6. IAM Role:

   * Select **Create new role**

7. Enable:
   ✔ Delete marker replication

8. Click **Save**

9. Choose **No** for existing objects

---

###  Important Notes

* Versioning must be enabled in both buckets
* Replication is not instant

---

###  Screenshots

<img width="1884" height="832" src="https://github.com/user-attachments/assets/57433b03-f3f5-47ab-a9f2-650e6ba5da21" />
<img width="1912" height="810" src="https://github.com/user-attachments/assets/accef071-09bf-401e-a704-e03a229320ee" />
<img width="1870" height="818" src="https://github.com/user-attachments/assets/e53911c0-0d24-419e-b532-ed3281047a8e" />
<img width="1878" height="559" src="https://github.com/user-attachments/assets/6e194554-a7e1-4c71-ba18-3e5f89327c8e" />

---

#  Lambda Processing Function

---

##  Theory

**AWS Lambda** runs code automatically when triggered.

Here:

* Trigger → S3 upload
* Processing → Resize + watermark
* Output → Stored in processed bucket

---

##  1. Create Pillow Lambda Layer

###  Step-by-Step:

1. Open **CloudShell**
2. Run:

```bash
mkdir -p pillow/python
pip install Pillow -t pillow/python/ \
  --platform manylinux2014_x86_64 \
  --implementation cp --python-version 3.11 \
  --only-binary=:all: --quiet
cd pillow && zip -r9 ../pillow-layer.zip python/
```

3. Download ZIP file

---

###  Screenshots

<img width="1885" height="843" src="https://github.com/user-attachments/assets/52c2ef3e-14a7-4b19-a7e2-1c4a1e4383e7" />
<img width="1876" height="836" src="https://github.com/user-attachments/assets/917c5812-c61e-4b8c-bcc5-ed8f651d4dbc" />

---

##  Publish Layer

Steps:

1. Go to Lambda → Layers
2. Click **Create layer**
3. Upload ZIP
4. Select Python 3.11
5. Create

---

###  Screenshots

<img width="1870" height="679" src="https://github.com/user-attachments/assets/a4d59c73-b614-40f9-a5c1-29bc3ff2b2e4" />
<img width="1888" height="726" src="https://github.com/user-attachments/assets/07cbc9cc-910b-4f6e-aa3c-a86a7f6ba172" />

---

##  2. Create IAM Role

###  Steps:

1. Go to IAM → Roles → Create role

2. Select:

   * AWS service → Lambda

3. Attach policies:

   * AWSLambdaBasicExecutionRole
   * S3FullAccess

4. Name:

   * LambdaMediaProcessorRole

5. Create role

---

###  Screenshot

<img width="1862" height="738" src="https://github.com/user-attachments/assets/7bd80ea4-6f91-48e4-9898-e9bb947a56de" />

---

##  3. Create Lambda Function

###  Steps:

1. Go to Lambda → Create function

2. Choose:

   * Author from scratch

3. Enter:

   * Name: MediaImageProcessor
   * Runtime: Python 3.11

4. Select:

   * Use existing role → LambdaMediaProcessorRole

5. Click **Create function**

---

###  Screenshots

<img width="1884" height="835" src="https://github.com/user-attachments/assets/8a781d73-ee2d-4872-ba22-778e82832d00" />
<img width="1831" height="286" src="https://github.com/user-attachments/assets/6401932e-9f20-44c1-b0b7-86b80d84e16c" />

---

##  Configure Lambda

###  Steps:

1. Go to **Configuration tab**
2. Click **Edit**

Set:

* Memory → 512 MB
* Timeout → 30 sec

3. Save

---

###  Screenshot

<img width="1880" height="818" src="https://github.com/user-attachments/assets/3a9d56e2-823e-437b-9498-788b913d5e5e" />

---

##  Add Environment Variables

###  Steps:

1. Configuration → Environment variables
2. Add:

* PROCESSED_BUCKET = processed-images-bucket-yourname
* WATERMARK_TEXT = © MediaCo

3. Save

---

###  Screenshot

<img width="1908" height="502" src="https://github.com/user-attachments/assets/d0be28e4-c08e-4e41-b926-6e6c82ada8e8" />

---

##  Attach Pillow Layer

Steps:

1. Scroll to Layers section
2. Click Add layer
3. Paste ARN
4. Add

---

###  Screenshot

<img width="1912" height="795" src="https://github.com/user-attachments/assets/e6a14d19-167c-4622-9209-7fba147117be" />

---

##  Paste Code & Deploy

Steps:

1. Go to Code tab
2. Paste function code
3. Click Deploy

---

###  Screenshot

<img width="1873" height="827" src="https://github.com/user-attachments/assets/d57ef18b-b448-421b-923b-b8618f4a3a39" />

---

##  Add S3 Trigger

###  Steps:

1. Click **Add trigger**
2. Select S3
3. Choose bucket
4. Event: ObjectCreated
5. Add

---

###  Screenshot

<img width="1884" height="830" src="https://github.com/user-attachments/assets/ea6dd6eb-26cd-47c6-adff-64752e072a61" />

---

#  Pre-Signed URL Generator

---

##  Theory

Pre-signed URLs allow:

* Secure uploads
* Temporary access
* No credential exposure

---

##  Create Lambda Function

(Steps same as above)

---

###  Screenshots

<img width="1876" height="823" src="https://github.com/user-attachments/assets/3f279279-7a4f-4ca8-9d57-e95772081287" />
<img width="1814" height="288" src="https://github.com/user-attachments/assets/47b1ce81-8b12-4f6c-8a6f-80bb9a5b0233" />

---

##  Deploy Code

import boto3
import json

s3 = boto3.client('s3')
SOURCE_BUCKET = 'raw-uploads-bucket-kruthika'

def lambda_handler(event, context):
    qs = event.get('queryStringParameters') or {}
    filename = qs.get('filename', 'upload.jpg')
    key = "logs/" + filename

    url = s3.generate_presigned_url(
        'put_object',
        Params={
            'Bucket': SOURCE_BUCKET,
            'Key': key,
            'ContentType': 'image/jpeg'
        },
        ExpiresIn=900
    )

    return {
        'statusCode': 200,
        'headers': {
            'Access-Control-Allow-Origin': '*',
            'Content-Type': 'application/json'
        },
        'body': json.dumps({
            'upload_url': url,
            'key': key
        })
    }
    
```

---

## Steps after pasting

1. Go to **Lambda → PresignedURLGenerator → Code tab**
2. Click inside the editor → press **Ctrl+A** to select all existing code → delete it
3. Paste the code above
4. Click the orange **Deploy** button
5. Wait for the green "Changes deployed" banner to appear

---

## Then test it

Open your browser and go to:
```
https://hx3dgf5dbfweoy4dbs7njnufty0rzkjs.lambda-url.us-east-2.on.aws/?filename=test.jpg

---

###  Screenshot

<img width="1890" height="834" src="https://github.com/user-attachments/assets/f9bfa711-c9d1-4a95-9128-38bb5c782058" />

---

##  Create Function URL

---

###  Screenshots

<img width="1905" height="477" src="https://github.com/user-attachments/assets/a2c2f0ab-dfad-41b2-b763-2003b2bd6198" />
<img width="1884" height="580" src="https://github.com/user-attachments/assets/3f14e8b4-2f4d-49c0-a1ab-2045725ce3a5" />

---

##  Testing Flow
###  Step 1: Generate Pre-Signed URL

Open browser and paste your Lambda Function URL:


https://hx3dgf5dbfweoy4dbs7njnufty0rzkjs.lambda-url.us-east-2.on.aws/?filename=test.jpg

### Step 2: Copy upload_url

 Copy ONLY the value of:

```
upload_url
```

### Step 3: Go to CloudShell

Check file:

```bash
ls
```

 You must see:

```
test.jpg
```

---

##  Step 4: Run CURL Command

Paste your URL here:

```bash
curl -X PUT "PASTE_UPLOAD_URL_HERE" \
  -H "Content-Type: image/jpeg" \
  --upload-file test.jpg
```

##  Step 5: Check Upload

 Go to S3:

```
raw-uploads-bucket-yourname → logs/
```

 You should see:

```
test.jpg
```


###  Screenshot

<img width="1919" height="297" src="https://github.com/user-attachments/assets/a097cfc4-b8d6-4e5b-85f3-d9d78cc395c6" />
<img width="1875" height="665" alt="Screenshot 2026-03-31 235719" src="https://github.com/user-attachments/assets/9cac2bb5-c9d1-4d5b-9eaa-ebba0750195e" />
<img width="1888" height="829" alt="Screenshot 2026-04-01 000038" src="https://github.com/user-attachments/assets/b94e50ba-8bc0-4e7d-b6b6-82b49b271adb" />
<img width="1914" height="739" alt="Screenshot 2026-04-01 000127" src="https://github.com/user-attachments/assets/9206f1f3-8a48-44fe-a124-ed12ba9250fc" />
<img width="1912" height="704" alt="Screenshot 2026-04-01 000503" src="https://github.com/user-attachments/assets/4efd9dc2-a147-450a-a78f-8507fe2c2df6" />


---

## Conclusion

- The project implements a serverless image processing workflow using AWS Lambda and S3.
- Uploaded images are automatically resized and watermarked using Python Pillow.
- Pre-signed URLs enable secure and temporary uploads without exposing credentials.
- The system is scalable, automated, and cost-efficient, handling images in near real-time.
- Future enhancements could include bulk processing, error notifications, and faster delivery via CloudFront.




