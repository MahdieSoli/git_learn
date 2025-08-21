# Configuration API Documentation

This document provides comprehensive documentation for configuration management, settings, and environment-specific configurations in the Git Learn project.

## Table of Contents

- [Overview](#overview)
- [Configuration Management](#configuration-management)
- [Environment Configuration](#environment-configuration)
- [User Preferences](#user-preferences)
- [Git Configuration](#git-configuration)
- [Security Configuration](#security-configuration)
- [Examples](#examples)

## Overview

The Configuration API provides centralized management of application settings, user preferences, and environment-specific configurations. It supports multiple configuration sources and provides validation and type safety.

## Configuration Management

### `loadConfiguration(options)`

Loads configuration from multiple sources with priority order.

**Parameters:**
- `options` (object, optional): Configuration options
  - `env` (string): Environment name ('development', 'production', 'test')
  - `configPath` (string): Path to configuration file
  - `validate` (boolean): Whether to validate configuration (default: true)

**Returns:** Promise<Configuration>

**Example:**
```javascript
const config = await loadConfiguration({
  env: 'production',
  configPath: './config/app.json',
  validate: true
});

console.log(config.database.url);
console.log(config.api.baseUrl);
```

### `getConfiguration(key, defaultValue)`

Retrieves a configuration value by key with optional default.

**Parameters:**
- `key` (string, required): Configuration key (supports dot notation)
- `defaultValue` (any, optional): Default value if key not found

**Returns:** any

**Example:**
```javascript
const apiUrl = getConfiguration('api.baseUrl', 'http://localhost:3000');
const debugMode = getConfiguration('app.debug', false);
const timeout = getConfiguration('http.timeout', 5000);
```

### `setConfiguration(key, value)`

Sets a configuration value by key.

**Parameters:**
- `key` (string, required): Configuration key (supports dot notation)
- `value` (any, required): Value to set

**Returns:** void

**Example:**
```javascript
setConfiguration('app.debug', true);
setConfiguration('api.timeout', 10000);
setConfiguration('user.preferences.theme', 'dark');
```

### `validateConfiguration(config, schema)`

Validates configuration against a JSON schema.

**Parameters:**
- `config` (object, required): Configuration object to validate
- `schema` (object, required): JSON schema for validation

**Returns:** object

**Example:**
```javascript
const schema = {
  type: 'object',
  properties: {
    api: {
      type: 'object',
      properties: {
        baseUrl: { type: 'string', format: 'uri' },
        timeout: { type: 'number', minimum: 1000 }
      },
      required: ['baseUrl']
    }
  }
};

const result = validateConfiguration(config, schema);
if (!result.isValid) {
  console.error('Configuration validation failed:', result.errors);
}
```

## Environment Configuration

### `getEnvironmentConfig(env)`

Retrieves environment-specific configuration.

**Parameters:**
- `env` (string, required): Environment name

**Returns:** object

**Example:**
```javascript
const devConfig = getEnvironmentConfig('development');
const prodConfig = getEnvironmentConfig('production');

console.log(devConfig.database.url); // "mongodb://localhost:27017/dev"
console.log(prodConfig.database.url); // "mongodb://prod-server:27017/prod"
```

### `mergeEnvironmentConfigs(baseConfig, envConfig)`

Merges base configuration with environment-specific overrides.

**Parameters:**
- `baseConfig` (object, required): Base configuration
- `envConfig` (object, required): Environment-specific configuration

**Returns:** object

**Example:**
```javascript
const baseConfig = {
  api: { timeout: 5000, retries: 3 },
  database: { poolSize: 10 }
};

const envConfig = {
  api: { timeout: 10000 },
  logging: { level: 'debug' }
};

const merged = mergeEnvironmentConfigs(baseConfig, envConfig);
// Result: { api: { timeout: 10000, retries: 3 }, database: { poolSize: 10 }, logging: { level: 'debug' } }
```

### `loadEnvironmentVariables(prefix)`

Loads environment variables with optional prefix filtering.

**Parameters:**
- `prefix` (string, optional): Prefix to filter environment variables

**Returns:** object

**Example:**
```javascript
// Load all GIT_LEARN_ prefixed environment variables
const envVars = loadEnvironmentVariables('GIT_LEARN_');

// Converts GIT_LEARN_API_URL to api.url
// Converts GIT_LEARN_DB_HOST to db.host
console.log(envVars.api.url);
console.log(envVars.db.host);
```

## User Preferences

### `getUserPreferences(userId)`

Retrieves user preferences and settings.

**Parameters:**
- `userId` (string, required): User ID

**Returns:** Promise<UserPreferences>

**Example:**
```javascript
const prefs = await getUserPreferences('user_123');

console.log(prefs.theme); // "dark"
console.log(prefs.language); // "en"
console.log(prefs.notifications.email); // true
```

### `updateUserPreferences(userId, preferences)`

Updates user preferences.

**Parameters:**
- `userId` (string, required): User ID
- `preferences` (object, required): Preferences to update

**Returns:** Promise<UserPreferences>

**Example:**
```javascript
const updatedPrefs = await updateUserPreferences('user_123', {
  theme: 'light',
  notifications: {
    email: false,
    push: true
  }
});
```

### `getDefaultPreferences()`

Retrieves default user preferences.

**Returns:** UserPreferences

**Example:**
```javascript
const defaults = getDefaultPreferences();
console.log(defaults);
// {
//   theme: 'light',
//   language: 'en',
//   notifications: { email: true, push: false },
//   git: { defaultBranch: 'main', commitMessageStyle: 'conventional' }
// }
```

## Git Configuration

### `getGitConfig(scope)`

Retrieves Git configuration for specified scope.

**Parameters:**
- `scope` (string, optional): Git config scope ('local', 'global', 'system')

**Returns:** Promise<GitConfig>

**Example:**
```javascript
const localConfig = await getGitConfig('local');
const globalConfig = await getGitConfig('global');

console.log(localConfig['user.name']); // "John Doe"
console.log(globalConfig['core.editor']); // "vim"
```

### `setGitConfig(key, value, scope)`

Sets Git configuration value.

**Parameters:**
- `key` (string, required): Configuration key
- `value` (string, required): Configuration value
- `scope` (string, optional): Git config scope ('local', 'global', 'system')

**Returns:** Promise<void>

**Example:**
```javascript
await setGitConfig('user.name', 'John Doe', 'global');
await setGitConfig('user.email', 'john@example.com', 'global');
await setGitConfig('core.editor', 'code --wait', 'global');
```

### `validateGitConfig(config)`

Validates Git configuration for common issues.

**Parameters:**
- `config` (object, required): Git configuration object

**Returns:** object

**Example:**
```javascript
const config = await getGitConfig('global');
const validation = validateGitConfig(config);

if (!validation.isValid) {
  console.warn('Git configuration issues:', validation.warnings);
  console.error('Git configuration errors:', validation.errors);
}
```

## Security Configuration

### `getSecurityConfig()`

Retrieves security-related configuration.

**Returns:** SecurityConfig

**Example:**
```javascript
const security = getSecurityConfig();

console.log(security.jwt.secret); // "your-secret-key"
console.log(security.cors.origins); // ["https://app.example.com"]
console.log(security.rateLimit.maxRequests); // 1000
```

### `validateSecurityConfig(config)`

Validates security configuration for best practices.

**Parameters:**
- `config` (object, required): Security configuration

**Returns:** object

**Example:**
```javascript
const security = getSecurityConfig();
const validation = validateSecurityConfig(security);

if (validation.warnings.length > 0) {
  console.warn('Security warnings:', validation.warnings);
}
```

### `encryptConfiguration(config, key)`

Encrypts sensitive configuration values.

**Parameters:**
- `config` (object, required): Configuration object
- `key` (string, required): Encryption key

**Returns:** object

**Example:**
```javascript
const sensitiveConfig = {
  database: {
    password: 'secret-password',
    apiKey: 'secret-api-key'
  }
};

const encrypted = encryptConfiguration(sensitiveConfig, 'encryption-key');
console.log(encrypted.database.password); // "encrypted-value"
```

## Examples

### Complete Configuration Setup

```javascript
// Configuration setup workflow
async function setupConfiguration() {
  // Load base configuration
  const baseConfig = await loadConfiguration({
    env: process.env.NODE_ENV || 'development',
    configPath: './config/base.json'
  });

  // Load environment-specific overrides
  const envConfig = getEnvironmentConfig(process.env.NODE_ENV);
  
  // Merge configurations
  const config = mergeEnvironmentConfigs(baseConfig, envConfig);
  
  // Load environment variables
  const envVars = loadEnvironmentVariables('GIT_LEARN_');
  
  // Merge with environment variables
  const finalConfig = mergeEnvironmentConfigs(config, envVars);
  
  // Validate configuration
  const validation = validateConfiguration(finalConfig, configSchema);
  if (!validation.isValid) {
    throw new Error(`Configuration validation failed: ${validation.errors.join(', ')}`);
  }
  
  return finalConfig;
}

// Usage
const config = await setupConfiguration();
console.log('API URL:', config.api.baseUrl);
console.log('Database URL:', config.database.url);
```

### User Configuration Management

```javascript
class UserConfigManager {
  constructor(userId) {
    this.userId = userId;
    this.defaults = getDefaultPreferences();
  }

  async getPreferences() {
    try {
      return await getUserPreferences(this.userId);
    } catch (error) {
      console.warn('Failed to load user preferences, using defaults:', error.message);
      return this.defaults;
    }
  }

  async updatePreferences(updates) {
    const currentPrefs = await this.getPreferences();
    const newPrefs = { ...currentPrefs, ...updates };
    
    return await updateUserPreferences(this.userId, newPrefs);
  }

  async getGitConfig() {
    const prefs = await this.getPreferences();
    const gitConfig = await getGitConfig('local');
    
    // Merge user preferences with Git config
    return {
      ...gitConfig,
      'user.name': prefs.git.userName || gitConfig['user.name'],
      'user.email': prefs.git.userEmail || gitConfig['user.email'],
      'init.defaultBranch': prefs.git.defaultBranch || 'main'
    };
  }
}

// Usage
const userConfig = new UserConfigManager('user_123');
const prefs = await userConfig.getPreferences();
await userConfig.updatePreferences({ theme: 'dark' });
```

### Environment-Specific Configuration

```javascript
// Configuration for different environments
const environments = {
  development: {
    api: {
      baseUrl: 'http://localhost:3000',
      timeout: 10000
    },
    database: {
      url: 'mongodb://localhost:27017/git-learn-dev',
      poolSize: 5
    },
    logging: {
      level: 'debug',
      format: 'dev'
    }
  },
  
  production: {
    api: {
      baseUrl: 'https://api.git-learn.com',
      timeout: 5000
    },
    database: {
      url: process.env.DATABASE_URL,
      poolSize: 20
    },
    logging: {
      level: 'info',
      format: 'json'
    }
  },
  
  test: {
    api: {
      baseUrl: 'http://localhost:3001',
      timeout: 1000
    },
    database: {
      url: 'mongodb://localhost:27017/git-learn-test',
      poolSize: 1
    },
    logging: {
      level: 'error',
      format: 'simple'
    }
  }
};

// Configuration loader
function getConfigForEnvironment(env) {
  const baseConfig = {
    app: {
      name: 'Git Learn',
      version: '1.0.0'
    },
    security: {
      jwt: {
        secret: process.env.JWT_SECRET || 'default-secret',
        expiresIn: '24h'
      }
    }
  };
  
  const envConfig = environments[env] || environments.development;
  return mergeEnvironmentConfigs(baseConfig, envConfig);
}
```

---

**Note**: This configuration API provides a robust foundation for managing application settings. Always validate configurations and handle sensitive data appropriately in production environments.