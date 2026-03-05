# Smart File Processing System (AWS)

## Overview

The Smart File Processing System is a serverless application built on AWS that automatically processes files uploaded to an S3 bucket 🪣. When a file is uploaded, an event triggers an AWS Lambda function that uses Amazon Textract to extract text from the document. The results are then used to send notifications through Amazon SNS.

This architecture enables automated document processing, text extraction, and alerting without managing servers.

## Architecture

![Architecture](Image/Architecture.png)

## WorkFlow

- A file is uploaded to an Amazon S3 bucket.

- The S3 Event Trigger detects the upload event.

- The event triggers an AWS Lambda function.

- The Lambda function sends the file to Amazon Textract for text extraction.

- Textract processes the document and extracts text data.

- The Lambda function publishes results or alerts to Amazon SNS.

- SNS sends notifications (email/SMS/other subscribers).

## AWS Services Used

### 1. Amazon S3

  - Stores uploaded documents.

  - Triggers the Lambda function when new files are added.

### 2. AWS Lambda

  - Serverless compute service.

  - Handles event processing and calls Amazon Textract.

### 3. Amazon Textract

  - Extracts printed or handwritten text from documents.

  - Supports PDFs, images, and scanned documents.

### 4. Amazon SNS

  - Sends notifications based on the processing results.

  - Can send alerts via email, SMS, or other subscribers.

## Steps : 

### 1. Create S3 Buckets for Uploads and Processed Outputs.

- I have created bucket in Region → us-east-1
- Also keep Block all public access enabled

![S3-Buckets](Image/S3-bucket-upload-output.png)

### 2. Create SNS Topic for Notification

- Here the type is 'Standard'

![SNS-Topic](Image/SNS-Topic.png)

### 3. Create SNS email subscription

![sns-email](Image/SNS-EMAIL-Subscription.png)

### 4. Create IAM role for Lambda

Following Policies are attached to the role :
1. AmazonS3FullAccess
2. AmazonTextractFullAccess
3. AmazonSNSFullAccess
4. CloudWatchLogsFullAccess

![IAM-lambda](Image/IAM-Lambda.png)

### 5. Create Lambda Function

![Lambda-Function](Image/Lambda-Function.png)

### 6. Configure Lambda TimeOut

![Lambda-Timeout](Image/Lambda-Timeout.png)

### 7. Add Lambda Code

```
import json
import boto3
import os

s3 = boto3.client("s3")
textract = boto3.client("textract")
sns = boto3.client("sns")

OUTPUT_BUCKET = "smart-file-output"
SNS_TOPIC_ARN = "arn:aws:sns:us-east-1:157936392393:file-processing-alerts:61ee8c45-2b4e-40cb-be02-02fa240c9567"

def lambda_handler(event, context):
    # Get bucket and file info from S3 event
    bucket = event["Records"][0]["s3"]["bucket"]["name"]
    key = event["Records"][0]["s3"]["object"]["key"]
    
    print(f"Processing file: {key} from bucket: {bucket}")
    
    try:
        # Call Textract to extract text
        response = textract.detect_document_text(
            Document={
                "S3Object": {
                    "Bucket": bucket,
                    "Name": key
                }
            }
        )
        
        # Extract text from response
        extracted_text = ""
        for block in response["Blocks"]:
            if block["BlockType"] == "LINE":
                extracted_text += block["Text"] + "\n"
        
        # Save extracted text to output bucket
        output_key = f"extracted/{key.split("/")[-1]}.txt"
        s3.put_object(
            Bucket=OUTPUT_BUCKET,
            Key=output_key,
            Body=extracted_text.encode("utf-8")
        )
        
        # Send SNS notification
        message = f"File processed successfully!\n\nOriginal File: {key}\nExtracted Text saved to: {output_key}\n\nPreview:\n{extracted_text[:500]}..."
        
        sns.publish(
            TopicArn=SNS_TOPIC_ARN,
            Subject="Smart File Processing Complete",
            Message=message
        )
        
        return {
            "statusCode": 200,
            "body": json.dumps({
                "message": "File processed successfully",
                "output_file": output_key
            })
        }
        
    except Exception as e:
        error_msg = f"Error processing file {key}: {str(e)}"
        print(error_msg)
        
        # Send error notification
        sns.publish(
            TopicArn=SNS_TOPIC_ARN,
            Subject="Smart File Processing Error",
            Message=error_msg
        )
        
        raise e
```

### 8. Add S3 Trigger and additional File type Trigger To Lambda

Triggers are created for  smart-file-uploads with suffix .png and .pdf

![S3-Trigger](Image/S3-Trigger.png)

### 9. Test File Upload

Uplaod any pdf or image which include text in s3 upload bucket

![upload-image](Image/Upload-image.png)

Wait for 10 to 15 sec 

### 10. Verify Processing Result

• You can check your email for notification
• Then go to smart-file-output-yourname bucket
• Open extracted/ folder
• Click on the .txt file
• Download and verify extracted text

### 11. Monitor in CloudWatch

In Log Groups you can search for the SmartFileProcessor

![logs](Image/CloudWatch-Logs.png)

## Conclusion

The Smart File Processing System demonstrates how AWS serverless services can be combined to create an automated and scalable document processing pipeline. By integrating Amazon S3, AWS Lambda, Amazon Textract, and Amazon SNS, the system automatically detects newly uploaded files, extracts text from documents, and sends notifications without requiring manual intervention.

This architecture highlights the advantages of event-driven and serverless computing, including improved scalability, reduced operational overhead, and cost efficiency. The solution can be extended further by storing extracted data in databases, adding analytics, or integrating with additional AWS services to support more advanced document processing workflows.

