# AI-Powered Serverless Content Moderation Workflow

## 📖 Project Summary

This project implements a fully serverless workflow that analyzes uploaded content using AI services and automatically routes it based on moderation results.

The system uses AWS Step Functions to orchestrate image analysis (Amazon Rekognition), text sentiment analysis (Amazon Comprehend), and decision-based routing to DynamoDB or SQS.

---

## 🏗 Architecture Diagram

![Architecture](architecture-diagram.png)

---

## 🧱 AWS Services Used

- AWS Step Functions
- AWS Lambda
- Amazon Rekognition
- Amazon Comprehend
- Amazon S3
- Amazon DynamoDB
- Amazon SQS
- IAM Roles & Policies

---

## 🚀 Workflow Overview

1. Image uploaded to S3.
2. Lambda triggered to start Step Functions state machine.
3. Rekognition analyzes image for unsafe content.
4. Comprehend analyzes text sentiment.
5. Step Functions evaluates results using Choice state.
6. Approved messages → SQS queue.
7. Flagged messages → DynamoDB table.

---

## 🔍 Key Features

- Event-driven serverless architecture
- AI-powered moderation
- Step Functions workflow orchestration
- Conditional routing using Choice state
- Scalable and cost-efficient design