# Design Document - AWS Deployment

## Overview

The Thumbnail Generator System is a serverless application built on Amazon Web Services (AWS). The architecture leverages AWS Lambda for image processing, S3 for file storage, DynamoDB for metadata storage, and Cognito for authentication. The system automatically generates multiple thumbnail sizes when images are uploaded and provides fast retrieval through optimized storage patterns and CloudFront CDN.

## Architecture

### High-Level Architecture

```mermaid
graph TB
    Client[Client Application] --> Auth[AWS Cognito]
    Client --> API[API Gateway]
    
    API --> Lambda1[Upload Lambda]
    API --> Lambda3[Retrieval Lambda]
    
    Lambda1 --> S3[S3 Bucket]
    Lambda1 --> DB[DynamoDB]
    
    S3 --> Trigger[S3 Event Trigger]
    Trigger --> Lambda2[Thumbnail Processor Lambda]
    
    Lambda2 --> Sharp[Sharp Image Library]
    Lambda2 --> S3
    Lambda2 --> DB
    
    S3 --> CDN[CloudFront CDN]
    CDN --> Client
    
    subgraph "AWS Services"
        Auth
        S3
        DB
        CDN
    end
    
    subgraph "AWS Lambda Functions"
        Lambda1
        Lambda2
        Lambda3
    end
```

### Service Architecture

The system consists of three main AWS Lambda functions:

1. **Upload Lambda**: Handles image uploads and validation via API Gateway
2. **Thumbnail Processor Lambda**: Triggered by S3 events to generate thumbnails
3. **Retrieval Lambda**: Provides image and thumbnail URLs with metadata via API Gateway

## Components and Interfaces

### 1. Upload Lambda Function (`uploadImage`)

**Purpose**: Handle image uploads with validation and authentication

**Trigger**: HTTP POST request to `/upload` via API Gateway

**Input**:
```typescript
interface UploadRequest {
  file: File;
  metadata?: {
    title?: string;
    description?: string;
  };
}
```

**Output**:
```typescript
interface UploadResponse {
  imageId: string;
  originalUrl: string;
  status: 'uploaded' | 'processing';
  message: string;
}
```

**Validation Rules**:
- File size: Maximum 10MB
- File types: JPEG, PNG, WebP, GIF
- Authentication: Required AWS Cognito JWT token

### 2. Thumbnail Processor Lambda (`processThumbnails`)

**Purpose**: Generate thumbnails when images are uploaded to S3

**Trigger**: S3 `ObjectCreated` event

**Processing Logic**:
- Generate three thumbnail sizes: 150x150, 300x300, 600x600
- Maintain aspect ratio with smart cropping
- Optimize for web delivery (quality: 85%)
- Store in organized S3 key structure

**S3 Key Structure**:
```
images/{userId}/{imageId}/original.{ext}
images/{userId}/{imageId}/thumbnails/thumb_150x150.webp
images/{userId}/{imageId}/thumbnails/thumb_300x300.webp
images/{userId}/{imageId}/thumbnails/thumb_600x600.webp
```

### 3. Retrieval Lambda Function (`getImages`)

**Purpose**: Retrieve image metadata and URLs

**Trigger**: HTTP GET request to `/images` or `/images/{imageId}` via API Gateway

**Output**:
```typescript
interface ImageResponse {
  imageId: string;
  originalUrl: string;
  thumbnails: {
    small: string;    // 150x150
    medium: string;   // 300x300
    large: string;    // 600x600
  };
  metadata: {
    uploadedAt: string;
    fileSize: number;
    dimensions: { width: number; height: number };
    contentType: string;
  };
}
```

## Data Models

### DynamoDB Tables

#### Images Table (`Images`)

**Primary Key**: `imageId` (String)
**Global Secondary Index**: `userId-uploadedAt-index`

```typescript
interface ImageRecord {
  imageId: string;           // Primary Key
  userId: string;            // GSI Partition Key
  uploadedAt: string;        // GSI Sort Key (ISO timestamp)
  originalFileName: string;
  contentType: string;
  fileSize: number;
  dimensions: {
    width: number;
    height: number;
  };
  processingStatus: 'pending' | 'completed' | 'failed';
  s3Keys: {
    original: string;
    thumbnails: {
      small: string;
      medium: string;
      large: string;
    };
  };
  metadata?: {
    title?: string;
    description?: string;
  };
  ttl?: number;              // Optional TTL for cleanup
}
```

#### User Images Index Table (`UserImages`)

**Primary Key**: `userId` (String)
**Sort Key**: `imageId` (String)

```typescript
interface UserImageRecord {
  userId: string;            // Partition Key
  imageId: string;           // Sort Key
  uploadedAt: string;
  processingStatus: string;
  thumbnailCount: number;
}
```

## Error Handling

### Upload Lambda Error Handling

1. **File Validation Errors**:
   - Invalid file type → 400 Bad Request
   - File too large → 413 Payload Too Large
   - Missing file → 400 Bad Request

2. **Authentication Errors**:
   - Missing JWT token → 401 Unauthorized
   - Invalid/expired token → 401 Unauthorized

3. **S3 Errors**:
   - Upload failure → 500 Internal Server Error
   - Bucket quota exceeded → 507 Insufficient Storage

4. **DynamoDB Errors**:
   - Write throttling → Retry with exponential backoff
   - Item size exceeded → 400 Bad Request

### Thumbnail Processor Error Handling

1. **Image Processing Errors**:
   - Corrupted image → Log error, update DynamoDB status to 'failed'
   - Unsupported format → Log error, mark as failed
   - Processing timeout → Retry with exponential backoff (max 3 attempts)

2. **S3 Errors**:
   - Write failure → Retry up to 3 times
   - Permission denied → Log error, send CloudWatch alarm

3. **DynamoDB Errors**:
   - Update failure → Retry with exponential backoff
   - Conditional check failed → Log warning, continue

### Retrieval Lambda Error Handling

1. **Not Found Errors**:
   - Image not found in DynamoDB → 404 Not Found
   - User has no images → 200 OK with empty array

2. **Permission Errors**:
   - Unauthorized access → 403 Forbidden
   - Cross-user access attempt → 403 Forbidden

## Testing Strategy

### Unit Testing

1. **Image Validation Logic**:
   - Test file type validation
   - Test file size limits
   - Test metadata extraction

2. **Thumbnail Generation**:
   - Test Sharp image processing
   - Test aspect ratio preservation
   - Test output quality and format

3. **Database Operations**:
   - Test DynamoDB CRUD operations
   - Test GSI queries
   - Test error handling and retries

### Integration Testing

1. **End-to-End Upload Flow**:
   - Upload image → Verify S3 storage → Verify DynamoDB entry
   - Test S3 event trigger to Lambda
   - Verify complete processing pipeline

2. **Authentication Integration**:
   - Test with valid Cognito JWT tokens
   - Test with invalid/expired tokens
   - Test user isolation and authorization

### Performance Testing

1. **Load Testing**:
   - Concurrent uploads (target: 100 concurrent users)
   - Large file uploads (up to 10MB)
   - Batch retrieval operations

2. **Latency Testing**:
   - Upload response time (target: < 2 seconds)
   - Retrieval response time (target: < 500ms)
   - Thumbnail generation time (target: < 10 seconds)

## Security Considerations

### Authentication & Authorization

1. **AWS Cognito Integration**:
   - Verify JWT tokens on all protected endpoints
   - Extract user ID from verified tokens
   - Implement user-based data isolation

2. **API Gateway Authorization**:
```yaml
# API Gateway Authorizer Configuration
CognitoAuthorizer:
  Type: AWS::ApiGateway::Authorizer
  Properties:
    Type: COGNITO_USER_POOLS
    IdentitySource: method.request.header.Authorization
    UserPoolArn: !GetAtt UserPool.Arn
```

3. **S3 Bucket Policies**:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::ACCOUNT:role/LambdaExecutionRole"
      },
      "Action": [
        "s3:GetObject",
        "s3:PutObject",
        "s3:DeleteObject"
      ],
      "Resource": "arn:aws:s3:::thumbnail-bucket/images/*"
    }
  ]
}
```

### Data Protection

1. **Input Sanitization**:
   - Validate all file uploads
   - Sanitize metadata inputs
   - Prevent path traversal in S3 keys

2. **Rate Limiting**:
   - API Gateway throttling (1000 requests/second)
   - Per-user rate limiting via Cognito
   - Lambda concurrency limits

3. **Encryption**:
   - S3 server-side encryption (SSE-S3)
   - DynamoDB encryption at rest
   - CloudFront HTTPS enforcement

## Deployment Configuration

### AWS Infrastructure Setup

1. **Required Services**:
   - AWS Lambda (3 functions)
   - API Gateway (REST API)
   - S3 (storage bucket)
   - DynamoDB (2 tables)
   - Cognito (user pool)
   - CloudFront (CDN)
   - CloudWatch (logging/monitoring)

2. **Infrastructure as Code (CloudFormation)**:
```yaml
# Key CloudFormation resources
Resources:
  ThumbnailBucket:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: !Sub "${AWS::StackName}-thumbnails"
      NotificationConfiguration:
        LambdaConfigurations:
          - Event: s3:ObjectCreated:*
            Function: !GetAtt ProcessorLambda.Arn
            Filter:
              S3Key:
                Rules:
                  - Name: prefix
                    Value: images/
                  - Name: suffix
                    Value: /original

  ImagesTable:
    Type: AWS::DynamoDB::Table
    Properties:
      TableName: !Sub "${AWS::StackName}-Images"
      BillingMode: PAY_PER_REQUEST
      AttributeDefinitions:
        - AttributeName: imageId
          AttributeType: S
        - AttributeName: userId
          AttributeType: S
        - AttributeName: uploadedAt
          AttributeType: S
      KeySchema:
        - AttributeName: imageId
          KeyType: HASH
      GlobalSecondaryIndexes:
        - IndexName: userId-uploadedAt-index
          KeySchema:
            - AttributeName: userId
              KeyType: HASH
            - AttributeName: uploadedAt
              KeyType: RANGE
          Projection:
            ProjectionType: ALL
```

### Lambda Configuration

```typescript
// Lambda environment configuration
export const config = {
  thumbnailSizes: [
    { name: 'small', width: 150, height: 150 },
    { name: 'medium', width: 300, height: 300 },
    { name: 'large', width: 600, height: 600 }
  ],
  maxFileSize: 10 * 1024 * 1024, // 10MB
  supportedTypes: ['image/jpeg', 'image/png', 'image/webp', 'image/gif'],
  imageQuality: 85,
  s3Bucket: process.env.S3_BUCKET_NAME,
  dynamoDbTable: process.env.DYNAMODB_TABLE_NAME,
  region: process.env.AWS_REGION
};
```

### Performance Optimizations

1. **Lambda Optimizations**:
   - Memory: 1GB for image processing
   - Timeout: 60 seconds for thumbnail generation
   - Reserved concurrency for upload function

2. **S3 Optimizations**:
   - Transfer acceleration enabled
   - Intelligent tiering for cost optimization
   - CloudFront distribution for global delivery

3. **DynamoDB Optimizations**:
   - On-demand billing for variable workloads
   - Global secondary index for user queries
   - TTL for automatic cleanup of old records