MS Graph addKey API can be used to add a new certficate to any application. The idea is to automate rolling application expiring keys via [addKey](https://docs.microsoft.com/en-us/graph/api/application-addkey?view=graph-rest-1.0&tabs=http) or [removeKey](https://docs.microsoft.com/en-us/graph/api/application-removekey?view=graph-rest-1.0&tabs=http).

## Add a certificate to an existing application

> **⛔ applications that don’t have any existing valid certificates (i.e.: no certificates have been added yet, or all certificates have expired), won’t be able to use this service action. [Update application](https://docs.microsoft.com/en-us/graph/api/application-update?view=graph-rest-1.0&tabs=http) can be used to perform an update instead.**

### Prerequisite
- Valid certificate. (_For the sake of this example, we will use a self-signed certificate_)
- Consent to the needed [permissions](https://docs.microsoft.com/en-us/graph/api/application-addkey?view=graph-rest-1.0&tabs=http#permissions).
- [Registered application](https://docs.microsoft.com/en-us/graph/auth-register-app-v2).
- Rest API Client tool. <br />

### [Create a new self-signed public certificate to authenticate your application](https://docs.microsoft.com/en-us/azure/active-directory/develop/howto-create-self-signed-certificate). (_Optional Step!_) 

>  :heavy_exclamation_mark: **Caution**
> Using a self-signed certificate is only recommended for development, not production.

[Option 1](https://docs.microsoft.com/en-us/azure/active-directory/develop/howto-create-self-signed-certificate#option-1--create-and-export-your-public-certificate-without-a-private-key): Create and export your public certificate without a private key

```ps
$cert = New-SelfSignedCertificate -Subject "CN={certificateName}" -CertStoreLocation "Cert:\CurrentUser\My" -KeyExportPolicy Exportable -KeySpec Signature -KeyLength 2048 -KeyAlgorithm RSA -HashAlgorithm SHA256    ## Replace {certificateName}
```

```ps
Export-Certificate -Cert $cert -FilePath "C:\Users\admin\Desktop\{certificateName}.cer"   ## Specify your preferred location and replace {certificateName}
```

[Option 2](https://docs.microsoft.com/en-us/azure/active-directory/develop/howto-create-self-signed-certificate#option-2-create-and-export-your-public-certificate-with-its-private-key): Create and export your public certificate with its private key

```ps
 $cert = New-SelfSignedCertificate -Subject "CN={certificateName}" -CertStoreLocation "Cert:\CurrentUser\My" -KeyExportPolicy Exportable -KeySpec Signature -KeyLength 2048 -KeyAlgorithm RSA -HashAlgorithm SHA256    ## Replace {certificateName}
```

```ps
Export-Certificate -Cert $cert -FilePath "C:\Users\admin\Desktop\{certificateName}.cer"   ## Specify your preferred location and replace {certificateName}
```

```ps
$mypwd = ConvertTo-SecureString -String "{myPassword}" -Force -AsPlainText  ## Replace {myPassword}
```

```ps
Export-PfxCertificate -Cert $cert -FilePath "C:\Users\admin\Desktop\{privateKeyName}.pfx" -Password $mypwd   ## Specify your preferred location and replace {privateKeyName}
```

Now, the test certificate is now ready to be used.

> **_In this example, we will generate accessToken for authentication via [certificate credentials](https://docs.microsoft.com/en-us/azure/active-directory/develop/v2-oauth2-client-creds-grant-flow#second-case-access-token-request-with-a-certificate) instead of [client secret](https://docs.microsoft.com/en-us/azure/active-directory/develop/v2-oauth2-client-creds-grant-flow#first-case-access-token-request-with-a-shared-secret)._**
> _To enable this, we need to generate a JSON Web Token (JWT) assertion signed with a certificate owned by the application._

### [To call the addKey API we need an accessToken signed via certificate and a proof of possession as explained in the request body](https://docs.microsoft.com/en-us/graph/api/serviceprincipal-addkey?view=graph-rest-1.0&tabs=http#request-body)

#### First, we will [generate access_token with a certificate](https://docs.microsoft.com/en-us/azure/active-directory/develop/v2-oauth2-client-creds-grant-flow#second-case-access-token-request-with-a-certificate)

- We need to create a signed jwt token (aka Client Assertion).
- Then, get an Access Token Using [Client Credentials Grant Flow](https://docs.microsoft.com/en-us/azure/active-directory/develop/v2-oauth2-client-creds-grant-flow#second-case-access-token-request-with-a-certificate).

> To compute the assertion, you can use one of the many JWT libraries in the language of your choice - [MSAL supports this using .WithCertificate()](https://docs.microsoft.com/en-us/azure/active-directory/develop/msal-net-client-assertions). The information is carried by the token in its Header, Claims, and Signature.

In this tutorial, we will make use of the official assertion format [documented here](https://docs.microsoft.com/en-us/azure/active-directory/develop/active-directory-certificate-credentials#assertion-format) to generate `client_assertion`.

**The `GenerateClientAssertion` [method](https://github.com/blackadi/GraphAPI_addKey_API_SP/blob/main/GraphAPI.cs#L120) will generate `client_assertion` **
```cs
public string GenerateClientAssertion(string aud, string clientId, X509Certificate2 signingCert, string tenantID)
        {
            Guid guid = Guid.NewGuid();

            // aud and iss are the only required claims.
            var claims = new Dictionary<string, object>()
            {
                { "aud", aud },
                { "iss", clientId },
                { "sub", clientId },
                { "jti", guid}
            };

            // token validity should not be more than 10 minutes
            var now = DateTime.UtcNow;
            var securityTokenDescriptor = new Microsoft.IdentityModel.Tokens.SecurityTokenDescriptor
            {
                Claims = claims,
                NotBefore = now,
                Expires = now.AddMinutes(10),
                SigningCredentials = new X509SigningCredentials(signingCert)
            };

            var handler = new JsonWebTokenHandler();
            // Get Client Assertion
            var client_assertion = handler.CreateToken(securityTokenDescriptor);

            return client_assertion;
        }
```

Then, the `client_assertion` will be used to generate `accessToken` using [client credentials flow](https://docs.microsoft.com/en-us/azure/active-directory/develop/v2-oauth2-client-creds-grant-flow#second-case-access-token-request-with-a-certificate).

[image](images/2.png)

Now, the access token will be returned.

#### Second, we will [generating proof of possession tokens for rolling keys](https://docs.microsoft.com/en-us/graph/application-rollkey-prooftoken)

> :heavy_exclamation_mark: Authentication_MissingOrMalformed error will be returned if PoP is not signed with the already uploaded certificate

You can refer to this official code [sample](https://docs.microsoft.com/en-us/graph/application-rollkey-prooftoken) to generate proof of possession token 

[image](images/3.png)

On successful code execution, the PoP will be returned.

[image](images/4.png)

Now, we have both access_token and PoP which will be used to call addKey API.

#### Finally, call the Graph API and Upload the new certificate.

**All the required properties have been added to the request body and a successful `200 OK` response code should be returned.**

[image](images/5.png)

##### **_The provided code in this tutorial can be used to extract certificate key as follow:_**
 - Using `GetCertificateKey` method in the `Helper` class as follow :
[image](images/6.png)

- On successful code execution, the below result will be returned:
[image](images/7.png)

**`Uploaded!` message will be printed out to indicate a successful `200 OK` response code returned from the API: (see below example)**
[image](images/8.png)

To confirm the existent of the newly added certificate, we can do a `GET` request to the following Graph API, see below screenshots.
```http
  https://graph.microsoft.com/v1.0/applications/2126b082-180a-4525-8300-ea6465769c41
```
[image](images/9.png)

### To remove a certificate for the application you can use one of the below methods.

1. Using [RemoveKey method located here](https://github.com/blackadi/GraphAPI_addKey_API_SP/blob/main/GraphAPI.cs#L57) to directly call the API.
2. Or [RemoveKey_GraphSDK](https://github.com/blackadi/GraphAPI_addKey_API_SP/blob/main/GraphSDK.cs#L59) to utilize Graph SDK instead.

> **Also you can utilize the same code to call `service principal` API instead of `application` API to upload a certificate via replacing the following methods.**
> 1. Changing the `url` value in `AddKey` [method](https://github.com/blackadi/GraphAPI_addKey_API_SP/blob/main/GraphAPI.cs#L18) from `$"https://graph.microsoft.com/v1.0/applications/{objectId}/addKey"` to `$"https://graph.microsoft.com/v1.0/servicePrincipals/{objectId}/addKey"`
> 2. Do the same for `RemoveKey` [method](https://github.com/blackadi/GraphAPI_addKey_API_SP/blob/main/GraphAPI.cs#L57).
> 3. Also using the Graph SDK you can change `AddKey_GraphSDK` [method]() to call `graphClient.ServicePrincipals[objectId]` instead of `graphClient.Applications[objectId]` as [documented here](https://docs.microsoft.com/en-us/graph/api/serviceprincipal-addkey?view=graph-rest-1.0&tabs=csharp#request)
> 4. Do the same for `RemoveKey_GraphSDK` [method](https://github.com/blackadi/GraphAPI_addKey_API_SP/blob/main/GraphSDK.cs#L59) and replace `graphClient.Applications[objectId]` with `graphClient.ServicePrincipals[objectId]` as [documented here](https://docs.microsoft.com/en-us/graph/api/serviceprincipal-removekey?view=graph-rest-1.0&tabs=csharp#request).