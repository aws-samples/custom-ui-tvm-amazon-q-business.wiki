# Frequently Asked Questions

## General Questions

### Q: What is TVM?
TVM (Token Vending Machine) is a secure authentication bridge between your application and Amazon Q Business that eliminates complex IdP configurations.

### Q: What is QUI?
QUI is a customizable web component that provides Amazon Q Business AI assistant features using modern web frameworks.

### Q: Do I need both TVM and QUI?
While QUI requires TVM, you can use TVM independently to build your own custom applications.

## Technical Questions

### Q: How is TVM secured?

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

### Q: Can I use QUI without TVM?
Currently, no. However, you can fork and modify the QUI source code to work with different authentication methods.

## Authentication Questions

### Q: Does QUI require separate authentication?
No, it uses your application's existing authentication system.
### How does TVM handle user identity?

**With QUI:**
1. User logs into your application
2. Application retrieves user's email from:
   - SAML assertion attributes
   - JWT token claims (`email` or `preferred_username`)
   - OAuth2 userinfo endpoint response
   - Your user database/session management
   - Active Directory attributes
   - SSO provider's user profile
3. TVM issues an OIDC token
4. Token generates temporary SigV4 credentials (15-minute validity)
5. QUI uses these credentials for Amazon Q Business API calls

**Programmatic Access:**
1. Backend service sends an authenticated user's email to `/token` endpoint
2. Request includes `Authorization: Bearer client_id:client_secret` header
3. TVM validates credentials and issues an OIDC token
4. Token can be used to generate SigV4 credentials
5. Credentials enable Amazon Q Business API access for that user


### Q: Can I use IAM Identity Center with TVM?
No, TVM currently only works with IAM Identity Provider.

## Implementation Questions

### Q: What are QUI's customization options?
- Themes and colors
- Logos and avatars
- Titles and subtitles
- Disclaimer messages
- Canned questions
- Layout options

### Q: What are the deployment prerequisites?
- AWS account with appropriate permissions to IAM
- Permissions to create/modify Amazon Q Business application
- Web application with authentication
- Node.js and npm
- `cdk` CLI installed in your local machine or dev environment

### Q: Where are TVM's keys stored?
Public-Private key pairs are encrypted and stored in AWS SSM Parameter Store.

## Support Questions

### Q: Can I use plugins with QUI?
Not at the moment, but plugins is planned for future releases.

### Q: Is mobile support available?
Yes, QUI is fully responsive and supports mobile views.
