> [!IMPORTANT] 
> TVM is a pre-requisite in order to use QUI. You cannot use QUI with any other auth mechanism (unless you are willing to fully customize QUI source code and change the way it works)

## QUI - A fully customizable Amazon Q Business AI Assistant

In order to build a fully personalized user experience a web component (QUI, currently built with react) is provided. QUI works with TVM to make direct calls to Q Business APIs using short-term (usually 15 mins) SigV4 credentials using tokens issued by the TVM, using Amazon Q Business JavaScript SDK. You can use QUI from within your authenticated UX to natively embed (non-iframe) Q Business AI Assistant functionality.

Currently, QUI requires TVM to be deployed and is the only mechanism that the custom web UI works with. TVM on the other hand, can not only be used for QUI, but can be used to build your own applications using Amazon Q Business APIs via simple auth mechanism.

![QUI](https://github.com/aws-samples/custom-ui-tvm-amazon-q-business/raw/main/images/TVM_Arch_QUI.png)

## When should I use QUI?

You can use QUI, if
1. You already have an Amazon Q Business application setup with TVM.
2. Want to build a fully customization user experience with modern web frameworks (like React)
3. The application where you plan on using QUI with is capable of authenticating users with your preferred identity provider (IdP)

Not if you
1. Don't have an Amazon Q Business application setup with TVM
2. Have an Amazon Q Business application setup with IAM Identity Center
3. Don't need a fully custom generative AI assistant web experience

## I don't use TVM, but I still want to use QUI, is that possible?

At the moment, no. Unless you are willing to completely refactor the [React component code](https://github.com/aws-samples/custom-ui-tvm-amazon-q-business/tree/main/amzn-q-custom-ui) for QUI to make it compatible with a different Auth mechanism (like IDC), in which case you can fully utilize and customize the source code however you want. The idea of QUI is to give you a quick start in building a fully customizable generative AI assistant experience using Amazon Q Business while using the application level authentication of your existing web-app.