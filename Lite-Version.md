The Lite Version supports:
- Encryption & Decryption : AES-128, DES, 3DES
- MessageDigest: MD5,SHA1,SHA256,HMAC-MD5,HMAC-SHA1,HMAC-SHA256
- StringEncoder&Decoder: Base64, Hex, UrlEncode&Decode

---

There are a dozen of Blueprint Nodes.
![Sample](https://github.com/zjjgogogo/CyberCrypto/blob/main/screenshots/sample_message_digest.png?raw=true)

All Bluepint Nodes return value  is the same.

|Output Param|Type| Description|
|----|---|---|
|Success|bool|Execution success or not|
|Result|FString|Execution Result|
|Message|FString|Execution Message. It will show some message, when executed failed| 
 

--- 
NODES DETAILS

### AES-128 

![AES-128](https://raw.githubusercontent.com/zjjgogogo/CyberCrypto/main/screenshots/AES-128.png)

**Node: AES_Encrypt**

|Input Param|Type| Description|
|----|---|---|
|OriginString|FString|The string to encrypt|
|Key|FString|The Key for Encryption,must be a FString of 16 characters(ASCII char, if use utf8 char, remember one utf8 equals three ASCII chars)|
|IV|FString|Initialization Vector, must be a FString of 16 characters(ASCII char, if use utf8 char, remember one utf8 equals three ASCII chars). In ECB Mode, this param is ignored. |
|CipherMode|Enum|Cipher Mode, Supports CBC and ECB|
|PaddingMode|Enum|Cipher Padding Mode, Supports PKCS, ZEROS, None|
|OutputFormat|Enum|Output String Value Format, Supports Hex and Base64|
|OutputCase|Enum|Output String Value Capitalized. Just For Hex Output Format, Supports Upper and Lower|


**Node: AES_Decrypt**

|Input Param|Type| Description|
|----|---|---|
|EncryptedString|FString|The string to decrypt|
|Key|FString|The Key for Encryption,must be a FString of 16 characters(ASCII char, if use utf8 char, remember one utf8 equals three ASCII chars)|
|IV|FString|Initialization Vector, must be a FString of 16 characters(ASCII char, if use utf8 char, remember one utf8 equals three ASCII chars). In ECB Mode, this param is ignored. |
|CipherMode|Enum|Cipher Mode, Supports CBC and ECB|
|PaddingMode|Enum|Cipher Padding Mode, Supports PKCS, ZEROS, None|
|InputFormat|Enum|Output String Value Format, Supports Hex and Base64| 


### DES 

![DES](https://github.com/zjjgogogo/CyberCrypto/blob/main/screenshots/DES.png?raw=true)

**Node: DES_Encrypt**

|Input Param|Type| Description|
|----|---|---|
|OriginString|FString|The string to encrypt|
|Key|FString|The Key for Encryption,must be a FString of 8 characters(ASCII char, if use utf8 char, remember one utf8 equals three ASCII chars)|
|IV|FString|Initialization Vector, must be a FString of 8 characters(ASCII char, if use utf8 char, remember one utf8 equals three ASCII chars). In ECB Mode, this param is ignored. |
|CipherMode|Enum|Cipher Mode, Supports CBC and ECB|
|PaddingMode|Enum|Cipher Padding Mode, Supports PKCS, ZEROS, None|
|OutputFormat|Enum|Output String Value Format, Supports Hex and Base64|
|OutputCase|Enum|Output String Value Capitalized. Just For Hex Output Format, Supports Upper and Lower|


**Node: DES_Decrypt**

|Input Param|Type| Description|
|----|---|---|
|EncryptedString|FString|The string to decrypt|
|Key|FString|The Key for Encryption,must be a FString of 8 characters(ASCII char, if use utf8 char, remember one utf8 equals three ASCII chars)|
|IV|FString|Initialization Vector, must be a FString of 8 characters(ASCII char, if use utf8 char, remember one utf8 equals three ASCII chars). In ECB Mode, this param is ignored. |
|CipherMode|Enum|Cipher Mode, Supports CBC and ECB|
|PaddingMode|Enum|Cipher Padding Mode, Supports PKCS, ZEROS, None|
|InputFormat|Enum|Output String Value Format, Supports Hex and Base64| 

### 3DES

![3DES](https://github.com/zjjgogogo/CyberCrypto/blob/main/screenshots/3DES.png?raw=true)

**Node: 3DES_Encrypt**

|Input Param|Type| Description|
|----|---|---|
|OriginString|FString|The string to encrypt|
|Key|FString|The Key for Encryption, must be a FString of 16 or 24 characters(ASCII char, if use utf8 char, remember one utf8 equals three ASCII chars), the length is based on the KeyLengthType(128Bit must be 16, and 192Bit must be 24)|
|IV|FString|Initialization Vector, must be a FString of 8 characters(ASCII char, if use utf8 char, remember one utf8 equals three ASCII chars). In ECB Mode, this param is ignored. |
|CipherMode|Enum|Cipher Mode, Supports CBC and ECB|
|PaddingMode|Enum|Cipher Padding Mode, Supports PKCS, ZEROS, None|
|KeyLengthType|Enum|3DES Key Length, Supports 128Bit and 192Bit|
|OutputFormat|Enum|Output String Value Format, Supports Hex and Base64|
|OutputCase|Enum|Output String Value Capitalized. Just For Hex Output Format, Supports Upper and Lower|


**Node: 3DES_Decrypt**

|Input Param|Type| Description|
|----|---|---|
|EncryptedString|FString|The string to decrypt|
|Key|FString|The Key for Encryption, must be a FString of 8 characters(ASCII char, if use utf8 char, remember one utf8 equals three ASCII chars),the length is based on the KeyLengthType(128Bit must be 16, and 192Bit must be 24)|
|IV|FString|Initialization Vector, must be a FString of 8 characters(ASCII char, if use utf8 char, remember one utf8 equals three ASCII chars). In ECB Mode, this param is ignored. |
|CipherMode|Enum|Cipher Mode, Supports CBC and ECB|
|PaddingMode|Enum|Cipher Padding Mode, Supports PKCS, ZEROS, None|
|KeyLengthType|Enum|3DES Key Length, Supports 128Bit and 192Bit|
|InputFormat|Enum|Output String Value Format, Supports Hex and Base64| 

### MD5

![MD5](https://github.com/zjjgogogo/CyberCrypto/blob/main/screenshots/MD5.png?raw=true)

|Input Param|Type| Description|
|----|---|---|
|OriginString|FString|The string to calculate|
|OutputCase|Enum|Output String Value Capitalized. Supports Upper and Lower|

### SHA1

![SHA1](https://github.com/zjjgogogo/CyberCrypto/blob/main/screenshots/SHA1.png?raw=true)
 
|Input Param|Type| Description|
|----|---|---|
|OriginString|FString|The string to calculate|
|OutputFormat|Enum|Output String Value Format, Supports Hex and Base64|
|OutputCase|Enum|Output String Value Capitalized. Just For Hex Output Format, Supports Upper and Lower|


### SHA256

![SHA256](https://github.com/zjjgogogo/CyberCrypto/blob/main/screenshots/SHA256.png?raw=true)

|Input Param|Type| Description|
|----|---|---|
|OriginString|FString|The string to calculate|
|OutputFormat|Enum|Output String Value Format, Supports Hex and Base64|
|OutputCase|Enum|Output String Value Capitalized. Just For Hex Output Format, Supports Upper and Lower|

### HMac-MD5

![HMac-MD5](https://github.com/zjjgogogo/CyberCrypto/blob/main/screenshots/HMAC-MD5.png?raw=true)


|Input Param|Type| Description|
|----|---|---|
|OriginString|FString|The string to calculate|
|Key|FString|The Key for calculating|
|OutputFormat|Enum|Output String Value Format, Supports Hex and Base64|
|OutputCase|Enum|Output String Value Capitalized. Just For Hex Output Format, Supports Upper and Lower|

### HMac-SHA1

![HMac-SHA1](https://github.com/zjjgogogo/CyberCrypto/blob/main/screenshots/HMAC-SHA1.png?raw=true)

|Input Param|Type| Description|
|----|---|---|
|OriginString|FString|The string to calculate|
|Key|FString|The Key for calculating|
|OutputFormat|Enum|Output String Value Format, Supports Hex and Base64|
|OutputCase|Enum|Output String Value Capitalized. Just For Hex Output Format, Supports Upper and Lower|

### HMac-SHA256

![HMac-SHA256](https://github.com/zjjgogogo/CyberCrypto/blob/main/screenshots/HMAC-SHA256.png?raw=true)

|Input Param|Type| Description|
|----|---|---|
|OriginString|FString|The string to calculate|
|Key|FString|The Key for calculating|
|OutputFormat|Enum|Output String Value Format, Supports Hex and Base64|
|OutputCase|Enum|Output String Value Capitalized. Just For Hex Output Format, Supports Upper and Lower|

### Base64

![Base64](https://github.com/zjjgogogo/CyberCrypto/blob/main/screenshots/Base64.png?raw=true)

**Node: Base64Encode**

|Input Param|Type| Description|
|----|---|---|
|OriginString|FString|The string to encode|

**Node: Base64Decode**

|Input Param|Type| Description|
|----|---|---|
|OriginString|FString|The string to decode|

### Hex

![Hex](https://github.com/zjjgogogo/CyberCrypto/blob/main/screenshots/Hex.png?raw=true)

**Node: HexEncode**

|Input Param|Type| Description|
|----|---|---|
|OriginString|FString|The string to encode|
|OutputCase|Enum|Output String Value Capitalized. Supports Upper and Lower|

**Node: HexDecode**

|Input Param|Type| Description|
|----|---|---|
|OriginString|FString|The string to decode|

### UrlEncode/Decode

![UrlEncode/Decode](https://github.com/zjjgogogo/CyberCrypto/blob/main/screenshots/UrlEncode&Decode.png?raw=true)

 **Node: UrlEncode**

|Input Param|Type| Description|
|----|---|---|
|OriginString|FString|The string to encode|
|IsUrl|bool|If it is true, Some Char of Url will not encoded, like ':','/'|

**Node: UrlDecode**

|Input Param|Type| Description|
|----|---|---|
|OriginString|FString|The string to decode|