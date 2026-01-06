## System.Security.Cryptography 名前空間

### Aes 抽象クラス

```csharp
using System.Security.Cryptography;

Aes aes = Aes.Create();
aes.Key = new byte[16];
byte[] source = [0xFF];
byte[] encrypted = aes.EncryptKeyWrapPadded(source);
byte[] decrypted = aes.DecryptKeyWrapPadded(encrypted);
Console.WriteLine($"Encrypted: {BitConverter.ToString(encrypted)}");
Console.WriteLine($"Decrypted: {BitConverter.ToString(decrypted)}");
```


### AesCng クラス

```csharp
using System.Security.Cryptography;

// すでにキーがある場合、CryptographicExceptionが投げられるのでキーを削除しておく
if (CngKey.Exists("MyKey", CngProvider.MicrosoftSoftwareKeyStorageProvider))
{
    CngKey.Open("MyKey", CngProvider.MicrosoftSoftwareKeyStorageProvider).Delete();
}

var key = CngKey.Create(new CngAlgorithm("AES"), "MyKey", new CngKeyCreationParameters()
{
    Provider = CngProvider.MicrosoftSoftwareKeyStorageProvider
});

AesCng aes = new AesCng(key);
aes.GenerateIV();

byte[] source = [0xFF];
byte[] encrypted = aes.EncryptCbc(source, aes.IV, PaddingMode.PKCS7);
byte[] decrypted = aes.DecryptCbc(encrypted, aes.IV, PaddingMode.PKCS7);

Console.WriteLine($"Encrypted: {BitConverter.ToString(encrypted)}");
Console.WriteLine($"Decrypted: {BitConverter.ToString(decrypted)}");
```


### CngAlgorithm クラス

```csharp
using System.Security.Cryptography;

MLDsa mldsaSigner = MLDsa.GenerateKey(MLDsaAlgorithm.MLDsa44);

// 署名
byte[] source = [0xFF];
byte[] sign = mldsaSigner.SignData(source);
byte[] publicKey = mldsaSigner.ExportMLDsaPublicKey();

// 検証
MLDsa mldsaVerifier = MLDsa.ImportMLDsaPublicKey(MLDsaAlgorithm.MLDsa44, publicKey);
bool verify = mldsaVerifier.VerifyData(source, sign);
Console.WriteLine($"Sign: {sign.Length} bytes");
Console.WriteLine($"Verify: {verify}");
```


### PemEncoding クラス

```csharp
using System.Security.Cryptography;

byte[] data = PemEncoding.WriteUtf8("OPENSSL PRIVATE KEY"u8, [0, 1, 2, 3]);
Console.OutputEncoding = System.Text.Encoding.UTF8;
Console.OpenStandardOutput().Write(data);
```
