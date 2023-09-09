# CryptoJS (Black Belt Edition) in ODC

## Introduction
ODC comes with inbuilt server side encryption library (e.g. AES_Encrypt, RSA_Encrypt). However, there is no out of the box crypto functions at client layer capabilities. Case in point, the Security in-built library does not have a counterpart on the client side (e.g. Client Action). In this article, we will explore the CryptoJS (Black Belt Edition) library. It is a wrapper around the original CryptoJS library found[ here](https://github.com/brix/crypto-js/blob/release-3.1.2-4). There is also a O11 counterpart found[ here](https://www.outsystems.com/forge/component-overview/9406).

## How to Use
To use CryptoJS (Black Belt Edition), simply add dependency of this library to your application.

![](https://github.com/PaulHoOutsystems/CryptoJS/blob/main/images/image1.png)

You will need to add the web block (CryptoJS) from the library to the screen that you are working on.

![](https://github.com/PaulHoOutsystems/CryptoJS/blob/main/images/image2.png)

And to invoke the APIs from CryptoJS library, just drop a Javascript widget and do something like this

![](https://github.com/PaulHoOutsystems/CryptoJS/blob/main/images/image3.png)

If you need to know what are the other APIs that you can use, you can refer to the documentation found[ here](https://cryptojs.gitbook.io/docs/).


NOTE: I have deliberately excluded interoperability of encryption and decryption with openssl. If you refer to the online documentation of the API, you will find that the CryptoJS does have this feature/support.


Have fun!