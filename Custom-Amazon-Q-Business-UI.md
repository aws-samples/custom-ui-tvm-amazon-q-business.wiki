## QUI - A fully customizable Amazon Q Business AI Assistant

In order to build a fully personalized user experience a web component (QUI, currently built with react) is provided. QUI works with TVM to make direct calls to Q Business APIs using short-term (usually 15 mins) SigV4 credentials using tokens issued by the TVM, using Amazon Q Business JavaScript SDK. You can use QUI from within your authenticated UX to natively embed (non-iframe) Q Business AI Assistant functionality.

Currently, QUI requires TVM to be deployed and is the only mechanism that the custom web UI works with. TVM on the other hand, can not only be used for QUI, but can be used to build your own applications using Amazon Q Business APIs via simple auth mechanism.

![QUI](https://github.com/aws-samples/custom-ui-tvm-amazon-q-business/raw/main/images/TVM_Arch_QUI.png)