![Plan Header](http://puu.sh/AXSg7/5f2f78c06c.jpg)
# SSL Certificate (HTTPS) Set-Up

This tutorial attempts to guide you through setting up HTTPS on Plan.  
Main benefit of HTTPS is secure transmission of data, as well as user authentication when viewing the web pages.

### Contents
- Configuration
- Obtaining a Java Keystore file
  - Obtaining Certificate from Let's Encrypt
  - Creating Java Keystore from Certificate files
    - Creating empty keystore file
    - Importing from .pem format
    - (Alternative) Importing from .crt format
  - **What to do if you're unable to obtain a certificate**
    - Green Lock with Cloudflare
- If behind a Proxy (eg. Nginx, Apache)
- Registering users after HTTPS is enabled

## How to configure Plan to use SSL Encryption:
- Obtain a Java Keystore file
- Place the keystore file in the /plugins/Plan/ folder
(If you have a keystore file elsewhere on the machine, you can specify the full path to the file.)
- Change the config settings under **WebServer**:

Config.Setting | Description
------------------- | ---------------
SSL_certificate.KeyStore_path| Java keystore filename in /plugins/Plan/ folder or the absolute path to the file if the certificate is placed elsewhere.
SSL_certificate.Key_pass| The password of the certificate
SSL_certificate.Store_pass| The password of the keystore
SSL_certificate.Alias | The alias of the keystore

# Obtaining a Java Keystore File

## How to get a certificate issued by Let’s Encrypt:
See here:
https://letsencrypt.org/getting-started/

## How to convert the certificate files into a Java KeyStore:

**Create new Keystore file:**

```
> keytool -genkey -v -alias dummy -keystore Cert.jks
Enter keystore password: STOREPASS
```
Remove the dummy entry to have an empty keystore:
```
> keytool -delete -alias dummy -keystore Cert.jks
Enter keystore password: STOREPASS
```

#### Turn Certificate files (.pem) into PKCS12 format (.p12):

Create the .p12 file first  
for example `touch /etc/letsencrypt/live/<domain>/pkcs.p12 `

> **FTP Client users**:  
Creating a new file on a FTP client may create a new text file, which will cause the pkcs12 command to fail!

```
> openssl pkcs12 -export 
-in /etc/letsencrypt/live/<domain>/fullchain.pem 
-inkey /etc/letsencrypt/live/<domain>/privkey.pem 
-out /etc/letsencrypt/live/<domain>/pkcs.p12 
-name <tlskeyalias> 
-passout pass:<keypassword>
```

`tlskeyalias`: This is required by java so that it can fetch the correct certificate from the keystore. A single word with only lowercase letters is recommended to avoid possible issues.

#### Import the certificate (.p12 format) to the keystore:  
```
> keytool -importkeystore 
-deststorepass <storepassword> 
-destkeypass <keypassword> 
-destkeystore /etc/letsencrypt/live/<domain>/Cert.jks 
-srckeystore /etc/letsencrypt/live/<domain>/pkcs.p12 
-srcstoretype PKCS12 
-srcstorepass <keypassword> 
-alias <tlskeyalias>
```

#### (Alternative) Import the certificate (.crt format) to the keystore: 
```
keytool -import 
-alias <tlskeyalias> 
-file cert_file.crt 
-keypass <keypassword>  
-keystore Cert.jks 
-storepass <storepassword> 
```

You're all set, now just set the config settings for Plan to the values you used. :)

## If you’re unable to obtain a certificate

If you do not have a domain for certificate registration, or can not create a self signed one, Plan.jar contains a self signed RSA 2048 certificate that can be used.

Open Plan.jar in any archive manager (Like WinRAR) and drop the Certificate.keystore file in the /plugins/Plan/ folder.
Set the config settings as follows so that the Certificate works.

Config.Setting | Value
------------------- | ---------------
SSL_certificate.KeyStore_path| Cert.keystore
SSL_certificate.Key_pass| MnD3bU5HpmPXag0e
SSL_certificate.Store_pass| wDwwf663NLTm73gL
SSL_certificate.Alias| DefaultPlanCert

Self signed certificates cause browsers to display security warning:  
![Certificate Warning](http://puu.sh/wY5Gs/91883c1ced.jpg)

You can ignore this warning. [“Dangers” of self signed certificates, Article](https://www.globalsign.com/en/ssl-information-center/dangers-self-signed-certificates/)  
The warning can be ignored by clicking "Advanced" -> "Continue anyway"

### Displaying a Green HTTPS Lock with Cloudflare

Requirements:
- A cloudflare account
- A domain with full access

If you wish to bypass the security warning (not seeing that the connection isn’t private), you can use [Cloudflare](https://www.cloudflare.com)

- Connect your domain to Cloudflare
- Add a DNS record of the type “A” which points to your Server IP
- Go to “Crypto” -> “SSL” and set the option to “Flexible”

It is recommend to activate “Automatic HTTPS Rewrites” under “Crypto” to be able to use http://LINK.TLD as well.
This removes the need to write “https://” at the beginning of the address.

**What does this do?**  
Cloudflare will serve as a layer between your server and the browser.
If you're using a self signed certificate, all traffic is encrypted. If no certificate is used the connection between the server and Cloudflare is unencrypted.

# If behind a Proxy

If you are running Plan behind a proxy like Nginx or Apache, and would like to use their HTTPS instead of Java Keystore, you can!

You need to set `Certificate.KeyStorePath` to `proxy` and Plan will run HTTP, but give all links and requests like it would be running behind a HTTPS proxy.

> **HOX**  
> Make sure that Plan AlternativeIP points to your Proxy, and that the proxy points to the Plan webserver.
>
> If you enable proxy mode and *are not* running behind a proxy, Plan will likely serve you `403 Forbidden` every time you try to access the page.

# Registering users after HTTPS is enabled

To access the web page after enabling HTTPS, you need a Web user.

Web users are registered via `/plan(bungee) web register`-command (Alias `/plan register`)

What pages you can access depends on the permission level of the user.
All players can register a user in game - their level depends on their permissions.
Web users can also be registered for others when a player has `plan.webmanage` permission.

Level | Can access | When registering in game
-- | -- | --
0 | Every page | Requires `plan.analyze` permission or 0 as command argument
1 | /players page and /player/name pages | Requires `plan.inspect.other` permission or 1 as command argument
2 | /player/webusername page | Requires `plan.inspect.base` permisison or 2 as command argument
100 | nothing | If player has no permissions they are given this level