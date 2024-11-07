> [!IMPORTANT] 
> TVM requires using Amazon Q Business with [IAM Identity Provider](https://docs.aws.amazon.com/amazonq/latest/qbusiness-ug/create-application-iam.html), and does not support IAM Identity Center (IDC) based authentication setup. For calling Amazon Q Business APIs while using IDC, check [this GitHub repository](https://github.com/aws-samples/custom-web-experience-with-amazon-q-business).


## Token Vending Machine (TVM) Overview

## What is TVM?
The Token Vending Machine (TVM) is a secure authentication bridge between your application and Amazon Q Business. It simplifies the complex authentication process by providing a streamlined token-based approach to generate secure credentials for accessing Amazon Q Business APIs, eliminating the need for complex Identity Provider (IdP) configurations.

## How Does It Work?
TVM is built using:
- An AWS Lambda function
- API Gateway
- OIDC (OpenID Connect) specifications
- Integration with IAM Identity Provider

## Technical Architecture

The authentication flow is straightforward:
1. Your application provides an authenticated user's email
2. TVM issues an OIDC token
3. This token generates SigV4 credentials
4. These credentials allow secure API calls to Amazon Q Business

![TVM](https://github.com/aws-samples/custom-ui-tvm-amazon-q-business/raw/main/images/TVM_Arch_Standalone.png)

### OIDC Provider Endpoints
TVM functions as an OIDC provider with three key endpoints:
- `/.well-known/openid-configuration` - Configuration endpoint
- `/.well-known/jwks.json` - JSON Web Key Set endpoint
- `/token` - Token issuance endpoint

### Security Implementation
- Uses Public-Private key pair encryption
- Keys are securely stored in AWS SSM Parameter Store
- IAM Identity Provider validates tokens using public key
- Trust relationships are established via IAM Role
- Identity-aware tokens enable secure API access

The system ensures that each token is identity-aware, meaning it's specifically tied to the user making the request while maintaining security best practices.

> [!NOTE]
> TVM eliminates the need for complex IdP setups while maintaining enterprise-grade security standards.

## When should I use TVM?

Here's a clearer and better formatted version:

## When should I use TVM?

### ✅ Use TVM when you:
- Need to call Amazon Q Business APIs to build a custom generative AI assistant
- Want to create a fully customized user experience
- Are comfortable using IAM Identity Provider
- Don't require the built-in or embedded web experience

### ❌ Don't use TVM if you:
- Need to use IAM Identity Center as your authentication mechanism
- Have an existing Amazon Q Business application with different authentication (you'll need to create a new application)
- Require the built-in or embedded web experience

> [!NOTE]
> TVM is best suited for applications that need programmatic access to Amazon Q Business APIs with custom UI implementations.

## I've deployed TVM, how do I call Amazon Q Business API?

Before you attempt to call Amazon Q Business API, you will first need to create a new Amazon Q Business Application using [IAM Identity Provider](https://docs.aws.amazon.com/amazonq/latest/qbusiness-ug/create-application-iam.html). Follow steps in the [README](https://github.com/aws-samples/custom-ui-tvm-amazon-q-business/blob/main/README.md). Once you have your Amazon Q Business Application ready (including data-sources and indexes etc.) you will need to get the `client_id` and `client_secret`.

When TVM is deployed using the CDK application, it creates a number of Systems Manager Parameter Store (SSM) parameters. Both `client_id` and `client_secret` are stored as SSM parameters. Go to AWS Systems Manager from your AWS console and then select "Parameter Store" from the left menu. Then look for the values of parameters named-

1. `/oidc/client_id`
2. `/oidc/client_secret`

You can then use these values to call the `/token` endpoint to obtain an ID Token. Here's a sample Python code-

> [!CAUTION]
> You should use `client_id` and `client_secret` only in the back-end.

```python
import requests
import json

def get_id_token():
    auth_string = f"{client_id}:{client_secret}"
    auth_bytes = auth_string.encode('utf-8')
    auth = base64.b64encode(auth_bytes).decode('utf-8')
        
    response = requests.post(
            f"{issuer_url}/token",
            headers={
                'Authorization': f'Basic {auth}',
                'Content-Type': 'application/json'
            },
            json={'email': email}
        )
        
    return response.json()['id_token']
```

Once you have the ID token you can then make use of the `AssumeRoleWithWebIdentity` to assume the Amazon Q Business role that was created when you deployed the TVM stack. Here's how that might look like-

```python
import boto3

sts = boto3.client('sts')

id_token = get_id_token()       # from previous step

# Assume role with web identity
response = sts.assume_role_with_web_identity(
            RoleArn=role_arn,
            RoleSessionName=f"session-{email}",
            WebIdentityToken=id_token
        )
        
# Extract credentials from response
credentials = response['Credentials']

qbiz_client = boto3.client(
            'qbusiness,
            region_name=region,
            aws_access_key_id=credentials['AccessKeyId'],
            aws_secret_access_key=credentials['SecretAccessKey'],
            aws_session_token=credentials['SessionToken']
        )

# Then start making Amazon Q Business API calls
chat_params = {
    "applicationId": "xxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxx",          # Amazon Q Business Application ID
    "userMessage": "Can you give me an overview of what Caas is?" # The user's query
}
response = qbiz_client.chat_sync(**chat_params)
response

```

You can use most of the other Amazon Q Business APIs in a similar manner.