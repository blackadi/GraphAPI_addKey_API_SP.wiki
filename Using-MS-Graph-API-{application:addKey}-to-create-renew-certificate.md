MS Graph addKey API can be used to add a new certficate to any application. The idea is to automate rolling application expiring keys via [addKey](https://docs.microsoft.com/en-us/graph/api/application-addkey?view=graph-rest-1.0&tabs=http) or [removeKey](https://docs.microsoft.com/en-us/graph/api/application-removekey?view=graph-rest-1.0&tabs=http).

## Add a certificate to an existing application

> **⛔ applications that don’t have any existing valid certificates (i.e.: no certificates have been added yet, or all certificates have expired), won’t be able to use this service action. [Update application](https://docs.microsoft.com/en-us/graph/api/application-update?view=graph-rest-1.0&tabs=http) can be used to perform an update instead.**

#### Prerequisite
- Valid certificate. (_For the sake of this example, we will use a self-signed certificate_)
- Consent to the needed [permissions](https://docs.microsoft.com/en-us/graph/api/application-addkey?view=graph-rest-1.0&tabs=http#permissions).
- [Registered application](https://docs.microsoft.com/en-us/graph/auth-register-app-v2).
- Rest API Client tool. <br />

### [Create a new self-signed public certificate to authenticate your application](https://docs.microsoft.com/en-us/azure/active-directory/develop/howto-create-self-signed-certificate). (_Optional Step!_)

### [Create a new self-signed public certificate to authenticate your application](https://docs.microsoft.com/en-us/azure/active-directory/develop/howto-create-self-signed-certificate). (_Optional Step!_) 

>  :heavy_exclamation_mark: **Caution**
> Using a self-signed certificate is only recommended for development, not production.

> ❗**Caution**
> Using a self-signed certificate is only recommended for development, not production.