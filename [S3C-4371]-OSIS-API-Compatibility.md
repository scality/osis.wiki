# API compatibility

Legend:

- 'x' - implemented
- '.' - not implemented
- 'o' - implemented with default stub

## Object Storage Interoperability Service
Reference: https://code.vmware.com/apis/1034



| API  | Milestone 1 | Milestone 2 | Milestone 3 |
|:-----|:------------|:------------|-------------|
| headTenant | o | o | . |
| getTenant | . | . | . |
| updateTenant | . | . | . |
| deleteTenant | . | . | . |
| listTenants | x | x | . |
| createTenant | x | x | . |
| queryTenants | x | x | . |
| queryUsers | . | . | . |
| createUser | . | . | . |
| listUsers | . | . | . |
| getUserWithId | . | . | . |
| headUser | . | . | . |
| updateUserStatus | . | . | . |
| deleteUser | . | . | . |
| getUserWithCanonicalID | . | . | . |
| queryCredentials | . | . | . |
| listCredentials | . | . | . |
| createCredential | . | . | . |
| getCredential | . | . | . |
| updateCredentialStatus | . | . | . |
| deleteCredential | . | . | . |
| getUsage | o | o | . |
| getBucketList | . | . | . |
| getBucketLoggingId | . | . | . |
| getAnonymousUser | . | . | . |
| getConsole | . | . | . |
| getS3Capabilities | o | o | . |
| getInfo | . | . | . |
| refreshToken  | . | . | . |

