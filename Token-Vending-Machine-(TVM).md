> [!IMPORTANT] 
> TVM requires using Amazon Q Business with [IAM Identity Provider](https://docs.aws.amazon.com/amazonq/latest/qbusiness-ug/create-application-iam.html), and does not support IAM Identity Center (IDC) based authentication setup. For calling Amazon Q Business APIs while using IDC, check [this GitHub repository](https://github.com/aws-samples/custom-web-experience-with-amazon-q-business).


## TVM - Token Vending Machine

The Token Vending Machine (TVM) is a secure handshake mechanism that connects your authenticated application with Amazon Q Business. The TVM is implemented using a single AWS Lambda function and API gateway using OIDC specifications that can federate with IAM Identity Provider, which is then used with Amazon Q Business as authentication mechanism. TVM can accept an email address of any authenticated user and issue an OIDC Token which is used to generate SigV4 credentials in order to assume an identity-aware role for Amazon Q Business. This credential can then be used to call Amazon Q Business APIs. 

The TVM, which acts as an OIDC provider, comes with it’s own issuer url, `/.well-known/openid-configuration`  as well as `/.well-known/jwks.json` endpoints which are OIDC compliant. TVM OIDC provider uses a Public-Private key pair which is encrypted and stored with AWS SSM Parameter store. The TVM also comes with a `/token` endpoint responsible for issuing OIDC Identity Tokens using the private key. IAM Identity Provider makes use of the `/.well-known/*` endpoints and the public key to ensure the validity of the OIDC tokens issued by the `/token` endpoint and has permissions to Amazon Q Business API’s via an IAM Role and Trust relationships. In essence, when provided with a valid email address, the token issued by `/token` endpoint will be identity aware and can be used to assume the said IAM Role to generate identity aware SigV4 credentials for Amazon Q Business API calls.

![TVM](https://github.com/aws-samples/custom-ui-tvm-amazon-q-business/raw/main/images/TVM_Arch_Standalone.png)

## When should I use TVM?

Use TVM, if
1. You need to call Amazon Q Business APIs to build a custom generative AI assistant experience.
2. Do not require the built-in web experience or embedded web experience.
3. You are ok to use IAM Identity Provider.
4. You want to create a fully custom user experience with Amazon Q Business generative AI capabilities.

Not, if
1. You need to use IAM Identity Center as an Auth mechanism for your Amazon Q Business Application
2. You already have an Amazon Q Business application setup with a different auth mechanism (you must create a new Amazon Q Business application)
3. You need the built-in web experience or embedded web experience.
