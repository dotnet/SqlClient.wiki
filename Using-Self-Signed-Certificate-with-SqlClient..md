# Self-Signed Certificate 
With the recent breaking changes of `Microsoft.Data.SqlClient` regarding the default value of Connection string property `Encrypt` changed from `false` to `true` a client can use a Self-Signed certificate for testing purposes. 

## Creating a self-Certificate

Before creating a self-signed certificate remember:
  > In [cryptography](https://en.wikipedia.org/wiki/Cryptography) and [computer security](https://en.wikipedia.org/wiki/Computer_security), self-signed certificates are [public key certificates](https://en.wikipedia.org/wiki/Public_key_certificate) that are not issued by a [certificate authority](https://en.wikipedia.org/wiki/Certificate_authority) (CA). These self-signed certificates are easy to make and do not cost money. However, they do not provide any trust value. [Read more](https://en.wikipedia.org/wiki/Self-signed_certificate)

**Remember that the subject of a self-signed certificate must be the very same name as the FQDN.**

Run following command in PowerShell:

1. Run the following `PowerShell` command:
```powershell
New-SelfSignedCertificate -Subject "CN=<FQDN>" -KeyAlgorithm RSA -KeyLength 2048 -CertStoreLocation "cert:\LocalMachine\My" -TextExtension @("2.5.29.17={text}DNS=localhost&IPAddress=127.0.0.1&IPAddress=::1") -HashAlgorithm “SHA256” -Type SSLServerAuthentication -Provider “Microsoft RSA SChannel Cryptographic Provider”
```
2. type in search area run. When the Run application is opened type in mmc.
3. Click on Add/Remove Snap-in
4. In the left column click on `Certificates` and then click on `Add >` button.
5. Select `Computer account` and click `Next >` and click `Finish`. You should be seeing something similar to the below picture:

![image](https://user-images.githubusercontent.com/32077152/206933612-1be1cd7e-5bba-469c-aa9a-2795d9400027.png)

6. Press `OK`.
  
![image](https://user-images.githubusercontent.com/32077152/206936563-bd1019fb-e745-48ed-911b-5b1c6398ae37.png)

7. Now in the left panel, under Personal select Certificate.
8. On the right panel you should be able to see the newly created certificate. The name will be your FQDN.
9. Right click on the certificate > All Tasks > Manage Private Key
  
![tempsnip](https://user-images.githubusercontent.com/32077152/206936969-4408b9a6-7aa9-45a3-a8be-bccac0aa4843.png)

10. Add required permission for SQL server instance user (NT Service\MSSQLSERVER).

Now you should be able to import this certificate to SQL server using `SQL Server Configuration Manager`.



