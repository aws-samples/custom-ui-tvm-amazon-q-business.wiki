> [!IMPORTANT] 
> TVM is a pre-requisite in order to use QUI. You cannot use QUI with any other auth mechanism (unless you are willing to fully customize QUI source code and change the way it works)

## QUI - A fully customizable Amazon Q Business AI Assistant

QUI is a modern web component that enables you to create personalized AI assistant experiences using Amazon Q Business. Built with React, it provides a native, iframe-free integration solution for your applications.

### How QUI Works
- Integrates seamlessly with TVM for authentication
- Makes direct calls to Amazon Q Business APIs
- Uses short-term SigV4 credentials (15-minute validity)
- Leverages Amazon Q Business JavaScript SDK
- Provides native embedding without iframes

### Key Points
> [!NOTE]
> - QUI currently requires TVM deployment for operation
> - While QUI depends on TVM, you can use TVM independently to build custom applications
> - TVM provides a simplified authentication mechanism for any Amazon Q Business API integration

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

## I don't use TVM, but I still want to use QUI, is that possible?

At the moment, no. Unless you are willing to completely refactor the [React component code](https://github.com/aws-samples/custom-ui-tvm-amazon-q-business/tree/main/amzn-q-custom-ui) for QUI to make it compatible with a different Auth mechanism (like IDC), in which case you can fully utilize and customize the source code however you want. The idea of QUI is to give you a quick start in building a fully customizable generative AI assistant experience using Amazon Q Business while using the application level authentication of your existing web-app.