# Frequently Asked Questions

## General Questions

### What is TVM?
TVM (Token Vending Machine) is a secure authentication bridge between your application and Amazon Q Business that eliminates complex IdP configurations.

### What is QUI?
QUI is a customizable web component that provides Amazon Q Business AI assistant features using modern web frameworks.

### Do I need both TVM and QUI?
While QUI requires TVM, you can use TVM independently to build your own custom applications.

## Technical Questions

### How is TVM secured?

The security mechanism depends on your use case:

**When using QUI:**
- API Gateway Lambda authorizer validates requests against an allowlist of domains/subdomains
- You must specify allowed domains during TVM deployment or update the `/oidc/allow-list` SSM parameter
- Example allowlist: `https://www.yourdomain.com,https://dev.yourdomain.com,http://localhost:3000`

**For programmatic access (without QUI):**
- Requires client credentials in the request header when calling the `/token` endpoint
- Format: `Authorization: Bearer client_id:client_secret`
- Credentials are automatically generated during TVM deployment and stored in SSM parameters:
  - `/oidc/client_id`
  - `/oidc/client_secret`

> [!NOTE]
> Domain allowlisting is only required when using QUI. For backend-only implementations, use the client credentials approach.

### Can I use QUI without TVM?
Currently, no. However, you can fork and modify the QUI source code to work with different authentication methods.

## Authentication Questions

### Does QUI require separate authentication?
No, it uses your application's existing authentication system.

### How does TVM handle user identity?
TVM accepts an authenticated user's email and issues OIDC tokens for Amazon Q Business API access.

### Can I use IAM Identity Center with TVM?
No, TVM currently only works with IAM Identity Provider.

## Implementation Questions

### What are QUI's customization options?
- Themes and colors
- Logos and avatars
- Titles and subtitles
- Disclaimer messages
- Canned questions
- Layout options

### What are the deployment prerequisites?
- AWS account with appropriate permissions to IAM
- Permissions to create/modify Amazon Q Business application
- Web application with authentication
- Node.js and npm
- `cdk` CLI installed in your local machine or dev environment

### Where are TVM's keys stored?
Public-Private key pairs are encrypted and stored in AWS SSM Parameter Store.

## Support Questions

### Can I use plugins with QUI?
Support for Jira, Salesforce, ServiceNow, and Zendesk plugins is planned for future releases.

### Is mobile support available?
Yes, QUI is fully responsive and supports mobile views.

### Can I download chat transcripts?
This feature is planned for future releases along with chat search functionality.

> [!NOTE]
> These FAQs are regularly updated as new features are released.