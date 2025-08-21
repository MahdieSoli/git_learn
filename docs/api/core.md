# Core API Documentation

This document provides comprehensive documentation for all core APIs, functions, and components in the Git Learn project.

## Table of Contents

- [Overview](#overview)
- [Authentication](#authentication)
- [Core Functions](#core-functions)
- [Error Handling](#error-handling)
- [Examples](#examples)

## Overview

The Core API provides essential functionality for Git operations, repository management, and learning module interactions.

### Base URL

```
https://api.git-learn.com/v1
```

### Content Type

All API requests should include:
```
Content-Type: application/json
```

## Authentication

Most API endpoints require authentication using API keys or OAuth tokens.

### API Key Authentication

```javascript
const headers = {
  'Authorization': 'Bearer YOUR_API_KEY',
  'Content-Type': 'application/json'
};
```

### OAuth Authentication

```javascript
// OAuth 2.0 flow
const token = await getOAuthToken();
const headers = {
  'Authorization': `Bearer ${token}`,
  'Content-Type': 'application/json'
};
```

## Core Functions

### Repository Management

#### `createRepository(name, description, visibility)`

Creates a new Git repository for learning purposes.

**Parameters:**
- `name` (string, required): Repository name
- `description` (string, optional): Repository description
- `visibility` (string, optional): 'public' or 'private', defaults to 'public'

**Returns:** Promise<Repository>

**Example:**
```javascript
const repo = await createRepository('my-learning-project', 'A project for learning Git', 'public');
console.log(repo.id); // "repo_123456"
```

**Error Handling:**
```javascript
try {
  const repo = await createRepository('invalid-name!', 'Description');
} catch (error) {
  if (error.code === 'INVALID_NAME') {
    console.error('Repository name contains invalid characters');
  }
}
```

#### `getRepository(id)`

Retrieves repository information by ID.

**Parameters:**
- `id` (string, required): Repository ID

**Returns:** Promise<Repository>

**Example:**
```javascript
const repo = await getRepository('repo_123456');
console.log(repo.name); // "my-learning-project"
console.log(repo.createdAt); // "2024-01-15T10:30:00Z"
```

### Git Operations

#### `commitChanges(repoId, message, files)`

Commits changes to a repository.

**Parameters:**
- `repoId` (string, required): Repository ID
- `message` (string, required): Commit message
- `files` (Array<FileChange>, required): Array of file changes

**Returns:** Promise<Commit>

**Example:**
```javascript
const commit = await commitChanges('repo_123456', 'Add new feature', [
  {
    path: 'src/main.js',
    content: 'console.log("Hello World");',
    action: 'add'
  }
]);
console.log(commit.hash); // "a1b2c3d4e5f6"
```

#### `getCommitHistory(repoId, options)`

Retrieves commit history for a repository.

**Parameters:**
- `repoId` (string, required): Repository ID
- `options` (object, optional): Query options
  - `limit` (number): Maximum number of commits to return
  - `since` (string): ISO date string for filtering commits
  - `author` (string): Filter by author

**Returns:** Promise<Array<Commit>>

**Example:**
```javascript
const commits = await getCommitHistory('repo_123456', {
  limit: 10,
  since: '2024-01-01T00:00:00Z'
});

commits.forEach(commit => {
  console.log(`${commit.hash}: ${commit.message}`);
});
```

### Learning Modules

#### `getLearningModule(id)`

Retrieves a learning module by ID.

**Parameters:**
- `id` (string, required): Module ID

**Returns:** Promise<LearningModule>

**Example:**
```javascript
const module = await getLearningModule('git-basics-101');
console.log(module.title); // "Git Basics"
console.log(module.lessons.length); // 5
```

#### `completeLesson(moduleId, lessonId, answers)`

Marks a lesson as completed with user answers.

**Parameters:**
- `moduleId` (string, required): Module ID
- `lessonId` (string, required): Lesson ID
- `answers` (object, required): User's answers to lesson questions

**Returns:** Promise<LessonResult>

**Example:**
```javascript
const result = await completeLesson('git-basics-101', 'lesson-1', {
  question1: 'git init',
  question2: 'git add .',
  question3: 'git commit -m "Initial commit"'
});

console.log(result.score); // 95
console.log(result.feedback); // "Great job! You understand the basics."
```

## Error Handling

All API functions return promises that may reject with error objects containing:

- `code` (string): Error code for programmatic handling
- `message` (string): Human-readable error message
- `details` (object, optional): Additional error details

### Common Error Codes

| Code | Description | HTTP Status |
|------|-------------|-------------|
| `INVALID_PARAMETER` | Required parameter missing or invalid | 400 |
| `UNAUTHORIZED` | Authentication required or invalid | 401 |
| `FORBIDDEN` | Insufficient permissions | 403 |
| `NOT_FOUND` | Resource not found | 404 |
| `RATE_LIMITED` | Too many requests | 429 |
| `INTERNAL_ERROR` | Server error | 500 |

### Error Handling Example

```javascript
async function handleApiCall() {
  try {
    const result = await someApiFunction();
    return result;
  } catch (error) {
    switch (error.code) {
      case 'UNAUTHORIZED':
        // Redirect to login
        redirectToLogin();
        break;
      case 'RATE_LIMITED':
        // Wait and retry
        await delay(1000);
        return handleApiCall();
      case 'NOT_FOUND':
        // Show 404 page
        showNotFoundPage();
        break;
      default:
        // Show generic error
        showErrorMessage(error.message);
    }
  }
}
```

## Examples

### Complete Workflow Example

```javascript
// 1. Create a new repository
const repo = await createRepository('my-git-project', 'Learning Git basics');

// 2. Add some files
await commitChanges(repo.id, 'Initial commit', [
  {
    path: 'README.md',
    content: '# My Git Project\n\nThis is a learning project.',
    action: 'add'
  }
]);

// 3. Get learning module
const module = await getLearningModule('git-basics-101');

// 4. Complete lessons
for (const lesson of module.lessons) {
  const result = await completeLesson(module.id, lesson.id, {
    // User answers would go here
  });
  console.log(`Lesson ${lesson.title}: ${result.score}%`);
}

// 5. View commit history
const commits = await getCommitHistory(repo.id);
console.log('Commit history:', commits.map(c => c.message));
```

### Integration Example

```javascript
class GitLearnClient {
  constructor(apiKey) {
    this.apiKey = apiKey;
    this.baseUrl = 'https://api.git-learn.com/v1';
  }

  async request(endpoint, options = {}) {
    const response = await fetch(`${this.baseUrl}${endpoint}`, {
      headers: {
        'Authorization': `Bearer ${this.apiKey}`,
        'Content-Type': 'application/json',
        ...options.headers
      },
      ...options
    });

    if (!response.ok) {
      const error = await response.json();
      throw new Error(error.message);
    }

    return response.json();
  }

  async createRepository(name, description) {
    return this.request('/repositories', {
      method: 'POST',
      body: JSON.stringify({ name, description })
    });
  }

  async getRepository(id) {
    return this.request(`/repositories/${id}`);
  }
}

// Usage
const client = new GitLearnClient('your-api-key');
const repo = await client.createRepository('test-repo', 'Test repository');
```

## Rate Limiting

API requests are rate-limited to ensure fair usage:

- **Authenticated users**: 1000 requests per hour
- **Unauthenticated users**: 100 requests per hour

Rate limit headers are included in all responses:

```
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 999
X-RateLimit-Reset: 1642233600
```

## Versioning

The API uses semantic versioning. The current version is v1. Breaking changes will be introduced in new major versions with appropriate migration guides.

---

**Note**: This documentation template should be updated as actual APIs are implemented. Replace placeholder functions and examples with real implementations.