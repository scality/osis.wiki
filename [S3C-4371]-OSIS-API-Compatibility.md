# API compatibility

Legend:

- 'x' - implemented
- '.' - not implemented
- 'o' - implemented with default stub

## Object Storage Interoperability Service
Reference: https://code.vmware.com/apis/1034



| API  | Milestone 1 | Milestone 2 | Milestone 3 |
|:-----|:------------|:------------|-------------|
| headTenant | o | o | o |
| getTenant | . | . | . |
| updateTenant | . | . | . |
| deleteTenant | . | . | . |
| listTenants | x | x | x |
| createTenant | x | x | x |
| queryTenants | x | x | x |
| queryUsers | . | x | x |
| createUser | . | x | x |
| listUsers | . | x | x |
| getUserWithId | . | x | x |
| headUser | . | . | . |
| updateUserStatus | . | . | . |
| deleteUser | . | . | . |
| getUserWithCanonicalID | . | x | x |
| queryCredentials | . | . | . |
| listCredentials | . | x | x |
| createCredential | . | x | x |
| getCredential | . | . | . |
| updateCredentialStatus | . | . | . |
| deleteCredential | . | . | . |
| getUsage | o | o | o |
| getBucketList | . | . | . |
| getBucketLoggingId | . | . | . |
| getAnonymousUser | . | . | . |
| getConsole | . | . | . |
| getS3Capabilities | o | x | x |
| getInfo | . | . | . |
| refreshToken  | . | . | . |

