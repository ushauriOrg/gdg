# Design Document - Firebase/GCP Deployment

## Overview

The Thumbnail Generator System is a serverless application built on Google Cloud Platform using Firebase services. The architecture leverages Cloud Functions for image processing, Firebase Storage for file management, Firestore for metadata storage, and Firebase Authentication for security. The system automatically generates multiple thumbnail sizes when images are uploaded and provides fast retrieval through optimized storage patterns.

## Architecture

### High-Level Architecture

```mermaid
graph TB
    Client[Client Application] --> Auth[Firebase Authentication]
    Client --> API[Cloud Functions API]
    
    API --> Storage[Firebase Storage]
    API --> DB[Firestore Database]
    
    Storage --> Trigger[Storage Trigger]
    Trigger --> Processor[Thumbnail Processor Function]
    
    Processor --> Sharp[Sharp Image Library]
    Processor --> Storage
    Processor --> DB
    
    subgraph "Firebase Services"
        Auth
        Storage
        DB
    end
    
    subgraph "Cloud Functions"
        API
        Processor
    end
```

### Service Architecture

The system consists of three main Cloud Functions:

1. **Upload Function**: Handles image uploads and validation
2. **Thumbnail Processor Function**: Triggered by storage events to generate thumbnails
3. **Retrieval Function**: Provides image and thumbnail URLs with metadata

## Components and Interfaces

### 1. Upload Function (`uploadImage`)

**Purpose**: Handle image uploads with validation and authentication

**Trigger**: HTTP POST request to `/upload`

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
- Authentication: Required Firebase ID token

### 2. Thumbnail Processor Function (`processThumbnails`)

**Purpose**: Generate thumbnails when images are uploaded to storage

**Trigger**: Firebase Storage `onFinalize` event

**Processing Logic**:
- Generate three thumbnail sizes: 150x150, 300x300, 600x600
- Maintain aspect ratio with smart cropping
- Optimize for web delivery (quality: 85%)
- Store in organized folder structure

**Folder Structure**:
```
/images/{userId}/{imageId}/
  ├── original.{ext}
  ├── thumb_150x150.webp
  ├── thumb_300x300.webp
  └── thumb_600x600.webp
```

### 3. Retrieval Function (`getImages`)

**Purpose**: Retrieve image metadata and URLs

**Trigger**: HTTP GET request to `/images` or `/images/{imageId}`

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

### Firestore Collections

#### Images Collection (`/images/{imageId}`)

```typescript
interface ImageDocument {
  imageId: string;
  userId: string;
  originalFileName: string;
  contentType: string;
  fileSize: number;
  dimensions: {
    width: number;
    height: number;
  };
  uploadedAt: Timestamp;
  processingStatus: 'pending' | 'completed' | 'failed';
  originalUrl: string;
  thumbnailUrls: {
    small: string;
    medium: string;
    large: string;
  };
  metadata?: {
    title?: string;
    description?: string;
  };
}
```

#### User Images Index (`/users/{userId}/images/{imageId}`)

```typescript
interface UserImageIndex {
  imageId: string;
  uploadedAt: Timestamp;
  processingStatus: string;
}
```

## Error Handling

### Upload Function Error Handling

1. **File Validation Errors**:
   - Invalid file type → 400 Bad Request
   - File too large → 413 Payload Too Large
   - Missing file → 400 Bad Request

2. **Authentication Errors**:
   - Missing token → 401 Unauthorized
   - Invalid token → 401 Unauthorized

3. **Storage Errors**:
   - Upload failure → 500 Internal Server Error
   - Quota exceeded → 507 Insufficient Storage

### Thumbnail Processor Error Handling

1. **Image Processing Errors**:
   - Corrupted image → Log error, mark as failed
   - Unsupported format → Log error, mark as failed
   - Processing timeout → Retry with exponential backoff

2. **Storage Errors**:
   - Write failure → Retry up to 3 times
   - Permission denied → Log error, alert admin

### Retrieval Function Error Handling

1. **Not Found Errors**:
   - Image not found → 404 Not Found
   - User has no images → 200 OK with empty array

2. **Permission Errors**:
   - Unauthorized access → 403 Forbidden

## Testing Strategy

### Unit Testing

1. **Image Validation Logic**:
   - Test file type validation
   - Test file size limits
   - Test metadata extraction

2. **Thumbnail Generation**:
   - Test image resizing algorithms
   - Test aspect ratio preservation
   - Test output quality and format

3. **Database Operations**:
   - Test document creation and updates
   - Test query operations
   - Test error handling

### Integration Testing

1. **End-to-End Upload Flow**:
   - Upload image → Verify storage → Verify database entry
   - Test thumbnail generation trigger
   - Verify complete processing pipeline

2. **Authentication Integration**:
   - Test with valid Firebase tokens
   - Test with invalid/expired tokens
   - Test user isolation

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

1. **Firebase Authentication Integration**:
   - Verify ID tokens on all protected endpoints
   - Extract user ID from verified tokens
   - Implement user-based data isolation

2. **Storage Security Rules**:
```javascript
rules_version = '2';
service firebase.storage {
  match /b/{bucket}/o {
    match /images/{userId}/{imageId}/{fileName} {
      allow read: if request.auth != null && request.auth.uid == userId;
      allow write: if request.auth != null && request.auth.uid == userId;
    }
  }
}
```

### Data Protection

1. **Input Sanitization**:
   - Validate all file uploads
   - Sanitize metadata inputs
   - Prevent path traversal attacks

2. **Rate Limiting**:
   - Implement per-user upload limits
   - Add IP-based rate limiting for abuse prevention

## Deployment Configuration

### Firebase Project Setup

1. **Required Services**:
   - Cloud Functions
   - Firebase Storage
   - Firestore Database
   - Firebase Authentication

2. **Environment Configuration**:
```json
{
  "functions": {
    "runtime": "nodejs18",
    "memory": "1GB",
    "timeout": "60s"
  },
  "storage": {
    "rules": "storage.rules"
  },
  "firestore": {
    "rules": "firestore.rules"
  }
}
```

### Cloud Function Configuration

```typescript
// functions/src/config.ts
export const config = {
  thumbnailSizes: [
    { name: 'small', width: 150, height: 150 },
    { name: 'medium', width: 300, height: 300 },
    { name: 'large', width: 600, height: 600 }
  ],
  maxFileSize: 10 * 1024 * 1024, // 10MB
  supportedTypes: ['image/jpeg', 'image/png', 'image/webp', 'image/gif'],
  imageQuality: 85
};
```