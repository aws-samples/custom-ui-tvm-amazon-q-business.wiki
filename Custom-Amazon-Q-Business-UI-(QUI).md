> [!IMPORTANT] 
> TVM is a pre-requisite in order to use QUI. You cannot use QUI with any other auth mechanism (unless you are willing to fully customize QUI source code and change the way it works)

## QUI - A fully customizable Amazon Q Business AI Assistant

QUI is a modern web component that enables you to create personalized AI assistant experiences using Amazon Q Business. Built with React, it provides a native, iframe-free integration solution for your applications using application level authentication.

### How QUI Works
- Integrates seamlessly with TVM for authentication
- Makes direct calls to Amazon Q Business APIs
- Uses short-term SigV4 credentials (15-minute validity)
- Leverages Amazon Q Business JavaScript SDK
- Provides native embedding without iframes

### Integration Benefits
- Create fully customized AI assistant experiences
- Embed natively within your authenticated user interface
- Maintain consistent branding and user experience
- Implement secure API access with minimal configuration

![QUI](https://github.com/aws-samples/custom-ui-tvm-amazon-q-business/raw/main/images/TVM_Arch_QUI.png)

## When to Use QUI

### ✅ Use QUI when you:
- Have an Amazon Q Business application configured with TVM
- Need to build custom experiences using modern web frameworks (React, Angular, Vue)
- Have an application that authenticates users through your preferred IdP
- Want full control over your AI assistant's user interface

### ❌ Don't use QUI if you:
- Haven't set up Amazon Q Business with TVM
- Use IAM Identity Center for Amazon Q Business authentication
- Don't require a custom generative AI assistant interface
- Need to use the built-in web or embedded experience

> [!NOTE]
> QUI requires TVM deployment and cannot work with other authentication methods.

## Can I use QUI without TVM?

Currently, QUI requires TVM for operation.

### Alternative Options
- Fork and refactor the [QUI source code](https://github.com/aws-samples/custom-ui-tvm-amazon-q-business/tree/main/amzn-q-custom-ui) to work with your preferred authentication method (e.g., IAM Identity Center)
- Leverage the QUI codebase as a reference to build your own custom implementation
- Use the existing QUI component with TVM to maintain application-level authentication

## What is application level authentication?

Application level authentication means your web application handles user authentication through its existing login mechanism, without requiring additional authentication steps for Amazon Q Business. Application level authentication simplifies the user experience by utilizing your existing authentication system. Users only need to log in once through your application, and they can immediately access AI assistant features without additional credentials. This approach leverages your established Identity Provider (IdP) and maintains a consistent, friction-free experience for your users.

### How it works
1. User logs into your application
2. Application retrieves the user's email from either of the following depending on how your web-app authenticates with your IdP:
   - SAML assertion response
   - JWT claims
   - OAuth2 user info endpoint
   - Your user management system etc.
   Then securely passes it to QUI (which uses TVM internally)
3. TVM handles all Amazon Q Business authentication behind the scenes using token exchange and short-term SigV4 credentials
4. User can immediately access AI assistant features without additional login steps