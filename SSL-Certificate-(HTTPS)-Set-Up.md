![Plan Header](https://puu.sh/vQyow.jpg)
# SSL Certificate (HTTPS) Set-Up

### Contents
- Configuration
- Obtaining a Java Keystore file
  - Obtaining Certificate from Let's Encrypt
  - Creating Java Keystore from Certificate files
  - What to do if you're unable to obtain a certificate
    - Green Lock with Cloudflare

## How to configure Plan to use SSL Encryption:
- Obtain a Java Keystore file
- Place the keystore file in the /plugins/Plan/ folder
(If you have a keystore file elsewhere on the machine, you can specify the full path to the file.)
- Change the config settings under **WebServer**:

Config.Setting | Description
------------------- | ---------------
Certificate.KeyStorePath | The absolute path to the certificate file, you can directly use “KEYSTORE.FILE” if the certificate is placed in the Plan folder, if it’s elsewhere, use the direct path to it.
Certificate.KeyPass | The password of the certificate
Certificate.StorePass | The password of the keystore
Certificate.Alias | The alias of the keystore

# Obtaining a Java Keystore File

## How to get a certificate issued by Let’s Encrypt:
See here:
https://letsencrypt.org/getting-started/

## How to convert the certificate files into a Java KeyStore:

See here:
https://maximilian-boehm.com/hp2121/Create-a-Java-Keystore-JKS-from-Let-s-Encrypt-Certificates.htm

## If you’re unable to obtain a certificate

If you do not have a domain for certificate registration, or can not create a self signed one, Plan.jar contains a self signed RSA 2048 certificate that can be used.

Open Plan.jar in any archive manager (Like WinRAR) and drop the Certificate.keystore file in the /plugins/Plan/ folder.
Set the config settings as follows so that the Certificate works.

Config.Setting | Value
------------------- | ---------------
Certificate.KeyStorePath | Cert.keystore
Certificate.KeyPass | MnD3bU5HpmPXag0e
Certificate.StorePass | wDwwf663NLTm73gL
Certificate.Alias | DefaultPlanCert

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