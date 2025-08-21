# Utility Functions API Documentation

This document provides comprehensive documentation for utility functions and helper APIs that support the core functionality of Git Learn.

## Table of Contents

- [Overview](#overview)
- [String Utilities](#string-utilities)
- [Git Command Utilities](#git-command-utilities)
- [Validation Functions](#validation-functions)
- [Formatting Functions](#formatting-functions)
- [File System Utilities](#file-system-utilities)
- [Examples](#examples)

## Overview

Utility functions provide common operations and helper methods used throughout the Git Learn application. These functions are designed to be pure, reusable, and well-tested.

## String Utilities

### `sanitizeRepositoryName(name)`

Sanitizes a repository name to ensure it meets Git naming conventions.

**Parameters:**
- `name` (string, required): Raw repository name

**Returns:** string

**Example:**
```javascript
const sanitized = sanitizeRepositoryName('My Awesome Project!');
console.log(sanitized); // "my-awesome-project"
```

**Rules Applied:**
- Converts to lowercase
- Replaces spaces and special characters with hyphens
- Removes leading/trailing hyphens
- Limits length to 100 characters

### `generateCommitMessage(type, description)`

Generates a standardized commit message based on conventional commits format.

**Parameters:**
- `type` (string, required): Commit type ('feat', 'fix', 'docs', 'style', 'refactor', 'test', 'chore')
- `description` (string, required): Commit description

**Returns:** string

**Example:**
```javascript
const message = generateCommitMessage('feat', 'add user authentication');
console.log(message); // "feat: add user authentication"
```

### `extractBranchName(ref)`

Extracts branch name from a Git reference.

**Parameters:**
- `ref` (string, required): Git reference (e.g., 'refs/heads/main', 'main')

**Returns:** string

**Example:**
```javascript
const branch = extractBranchName('refs/heads/feature/new-feature');
console.log(branch); // "feature/new-feature"

const branch2 = extractBranchName('main');
console.log(branch2); // "main"
```

## Git Command Utilities

### `buildGitCommand(command, options)`

Builds a Git command string with proper escaping and options.

**Parameters:**
- `command` (string, required): Git command (e.g., 'commit', 'push', 'pull')
- `options` (object, optional): Command options and flags

**Returns:** string

**Example:**
```javascript
const cmd = buildGitCommand('commit', {
  message: 'Add new feature',
  author: 'John Doe <john@example.com>',
  allowEmpty: true
});
console.log(cmd); // "git commit --message 'Add new feature' --author 'John Doe <john@example.com>' --allow-empty"
```

### `parseGitStatus(status)`

Parses the output of `git status` into a structured object.

**Parameters:**
- `status` (string, required): Raw output from `git status`

**Returns:** object

**Example:**
```javascript
const status = `On branch main
Your branch is up to date with 'origin/main'.

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   src/main.js

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        new-file.txt

no changes added to commit (use "git add" and/or "git commit -a")`;

const parsed = parseGitStatus(status);
console.log(parsed);
// {
//   branch: 'main',
//   upstream: 'origin/main',
//   isUpToDate: true,
//   staged: [],
//   modified: ['src/main.js'],
//   untracked: ['new-file.txt'],
//   deleted: []
// }
```

### `formatGitDiff(diff)`

Formats Git diff output for better readability.

**Parameters:**
- `diff` (string, required): Raw Git diff output

**Returns:** object

**Example:**
```javascript
const diff = `diff --git a/file.txt b/file.txt
index 1234567..abcdefg 100644
--- a/file.txt
+++ b/file.txt
@@ -1,3 +1,4 @@
 Hello World
+New line added
 Goodbye`;

const formatted = formatGitDiff(diff);
console.log(formatted);
// {
//   file: 'file.txt',
//   additions: 1,
//   deletions: 0,
//   changes: [{ line: 2, content: '+New line added', type: 'addition' }]
// }
```

## Validation Functions

### `validateRepositoryName(name)`

Validates if a repository name meets all requirements.

**Parameters:**
- `name` (string, required): Repository name to validate

**Returns:** object

**Example:**
```javascript
const result = validateRepositoryName('my-repo');
console.log(result);
// {
//   isValid: true,
//   errors: [],
//   warnings: []
// }

const invalidResult = validateRepositoryName('invalid name!');
console.log(invalidResult);
// {
//   isValid: false,
//   errors: ['Contains invalid characters'],
//   warnings: ['Consider using kebab-case']
// }
```

### `validateCommitMessage(message)`

Validates a commit message against conventional commits standards.

**Parameters:**
- `message` (string, required): Commit message to validate

**Returns:** object

**Example:**
```javascript
const result = validateCommitMessage('feat: add new authentication system');
console.log(result);
// {
//   isValid: true,
//   type: 'feat',
//   description: 'add new authentication system',
//   errors: [],
//   warnings: []
// }
```

### `validateGitUrl(url)`

Validates if a URL is a valid Git repository URL.

**Parameters:**
- `url` (string, required): URL to validate

**Returns:** object

**Example:**
```javascript
const result = validateGitUrl('https://github.com/user/repo.git');
console.log(result);
// {
//   isValid: true,
//   type: 'https',
//   host: 'github.com',
//   owner: 'user',
//   repo: 'repo'
// }
```

## Formatting Functions

### `formatFileSize(bytes)`

Formats file size in human-readable format.

**Parameters:**
- `bytes` (number, required): Size in bytes

**Returns:** string

**Example:**
```javascript
console.log(formatFileSize(1024)); // "1 KB"
console.log(formatFileSize(1048576)); // "1 MB"
console.log(formatFileSize(1234)); // "1.2 KB"
```

### `formatDate(date, format)`

Formats dates in various formats commonly used in Git.

**Parameters:**
- `date` (Date|string, required): Date to format
- `format` (string, optional): Format string ('iso', 'relative', 'short', 'long')

**Returns:** string

**Example:**
```javascript
const date = new Date('2024-01-15T10:30:00Z');

console.log(formatDate(date, 'iso')); // "2024-01-15T10:30:00Z"
console.log(formatDate(date, 'relative')); // "2 hours ago"
console.log(formatDate(date, 'short')); // "Jan 15, 2024"
console.log(formatDate(date, 'long')); // "January 15, 2024 at 10:30 AM"
```

### `formatCommitHash(hash, length)`

Formats commit hash with optional truncation.

**Parameters:**
- `hash` (string, required): Full commit hash
- `length` (number, optional): Length to truncate to (default: 7)

**Returns:** string

**Example:**
```javascript
const hash = 'a1b2c3d4e5f6789012345678901234567890abcd';

console.log(formatCommitHash(hash)); // "a1b2c3d"
console.log(formatCommitHash(hash, 10)); // "a1b2c3d4e5"
console.log(formatCommitHash(hash, 40)); // "a1b2c3d4e5f6789012345678901234567890abcd"
```

## File System Utilities

### `getFileExtension(filename)`

Extracts file extension from filename.

**Parameters:**
- `filename` (string, required): Filename

**Returns:** string

**Example:**
```javascript
console.log(getFileExtension('document.pdf')); // "pdf"
console.log(getFileExtension('README.md')); // "md"
console.log(getFileExtension('no-extension')); // ""
```

### `isBinaryFile(content)`

Detects if file content is binary.

**Parameters:**
- `content` (string|Buffer, required): File content

**Returns:** boolean

**Example:**
```javascript
const textContent = 'Hello World\nThis is text content.';
const binaryContent = Buffer.from([0x89, 0x50, 0x4E, 0x47]); // PNG header

console.log(isBinaryFile(textContent)); // false
console.log(isBinaryFile(binaryContent)); // true
```

### `calculateFileHash(content, algorithm)`

Calculates hash of file content.

**Parameters:**
- `content` (string|Buffer, required): File content
- `algorithm` (string, optional): Hash algorithm ('md5', 'sha1', 'sha256')

**Returns:** string

**Example:**
```javascript
const content = 'Hello World';
const hash = calculateFileHash(content, 'sha256');
console.log(hash); // "a591a6d40bf420404a011733cfb7b190d62c65bf0bcda32b57b277d9ad9f146e"
```

## Examples

### Complete Utility Usage Example

```javascript
// Repository creation workflow
function createRepositoryWorkflow(name, description) {
  // Validate and sanitize name
  const validation = validateRepositoryName(name);
  if (!validation.isValid) {
    throw new Error(`Invalid repository name: ${validation.errors.join(', ')}`);
  }
  
  const sanitizedName = sanitizeRepositoryName(name);
  
  // Generate initial commit message
  const commitMessage = generateCommitMessage('feat', 'Initial repository setup');
  
  // Create repository with formatted description
  const repo = {
    name: sanitizedName,
    description: description.trim(),
    createdAt: new Date(),
    initialCommit: {
      message: commitMessage,
      hash: calculateFileHash(commitMessage, 'sha1')
    }
  };
  
  return repo;
}

// Git status monitoring
function monitorRepositoryStatus(repoPath) {
  const status = getGitStatus(repoPath); // Assume this runs git status
  const parsed = parseGitStatus(status);
  
  const summary = {
    branch: parsed.branch,
    changes: {
      staged: parsed.staged.length,
      modified: parsed.modified.length,
      untracked: parsed.untracked.length
    },
    lastUpdated: formatDate(new Date(), 'relative')
  };
  
  return summary;
}

// File analysis utility
function analyzeRepositoryFiles(files) {
  return files.map(file => ({
    name: file.name,
    extension: getFileExtension(file.name),
    size: formatFileSize(file.size),
    isBinary: isBinaryFile(file.content),
    hash: calculateFileHash(file.content, 'sha256')
  }));
}
```

### Error Handling with Utilities

```javascript
function safeGitOperation(operation, fallback) {
  try {
    return operation();
  } catch (error) {
    // Log error with formatted timestamp
    console.error(`[${formatDate(new Date(), 'iso')}] Git operation failed:`, error.message);
    
    // Return fallback or re-throw
    if (fallback) {
      return fallback();
    }
    throw error;
  }
}

// Usage
const result = safeGitOperation(
  () => parseGitStatus(gitStatusOutput),
  () => ({ branch: 'unknown', staged: [], modified: [], untracked: [] })
);
```

---

**Note**: These utility functions are designed to be pure and side-effect free. They should be thoroughly tested and documented as they form the foundation of the application's functionality.