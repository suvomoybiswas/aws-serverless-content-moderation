# Architecture Design

## Input Layer

- Content uploaded to Amazon S3.

## Orchestration Layer

- Step Functions state machine coordinates service calls.

## AI Processing Layer

- Rekognition analyzes image safety.
- Comprehend analyzes text sentiment.

## Decision Layer

- Choice state evaluates moderation results.

## Output Layer

- Approved → SQS queue
- Flagged → DynamoDB table