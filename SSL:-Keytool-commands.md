# Java Keytool Most Common Commands
Visit [SSLShopper](https://www.sslshopper.com/article-most-common-java-keytool-keystore-commands.html) website for more informations abaout SSL and certificates.

## Commands for Creating and Importing
These commands allow you to generate a new Java Keytool keystore file, create a CSR, and import certificates. Any root or intermediate certificates will need to be imported before importing the primary certificate for your domain.

_**Notes:** keystore is your private key and certificate (.crt) is your public certificate that needs to by deployed in the trustore (cacerts)._ 

**Generate a Java keystore and key pair**
```bash
keytool -genkey -alias mydomain -keyalg RSA -keystore keystore.jks -keysize 2048
```

**Generate a certificate signing request (CSR) for an existing Java keystore**
```bash
keytool -certreq -alias mydomain -keystore keystore.jks -file mydomain.csr
```

**Import a root or intermediate CA certificate to an existing Java keystore**
```bash
keytool -import -trustcacerts -alias root -file Thawte.crt -keystore keystore.jks
```

**Import a signed primary certificate to an existing Java keystore**
```bash
keytool -import -trustcacerts -alias mydomain -file mydomain.crt -keystore keystore.jks
```

**Generate a keystore and self-signed certificate (see [How to Create a Self Signed Certificate using Java Keytoolfor more info](https://www.sslshopper.com/article-how-to-create-a-self-signed-certificate-using-java-keytool.html))**
```bash
keytool -genkey -keyalg RSA -alias selfsigned -keystore keystore.jks -storepass password -keysize 2048 [-validity 360]
```

## Java Keytool Commands for Checking
If you need to check the information within a certificate, or Java keystore, use these commands.

**Check a stand-alone certificate**
```bash
keytool -printcert -v -file mydomain.crt
```

**Check which certificates are in a Java keystore**
```bash
keytool -list -v -keystore keystore.jks
```

**Check a particular keystore entry using an alias**
```bash
keytool -list -v -keystore keystore.jks -alias mydomain
```

## Other Java Keytool Commands
**Delete a certificate from a Java Keytool keystore**
```bash
keytool -delete -alias mydomain -keystore keystore.jks
```

**Change a Java keystore password**
```bash
keytool -storepasswd -new new_storepass -keystore keystore.jks
```

**Export a certificate from a keystore**
```bash
keytool -export -alias mydomain -file mydomain.crt -keystore keystore.jks
```

**List Trusted CA Certs**
```bash
keytool -list -v -keystore $JAVA_HOME/jre/lib/security/cacerts
```

**Import New CA into Trusted Certs**
```bash
keytool -import -trustcacerts -file MY_CA.[crt|pem] -alias CA_ALIAS -keystore ${CA_LOCATION}/cacerts
```
_**Notes:**_ 
* _Don't import your certificates in the Java default location (i.e.: $JAVA_HOME/jre/lib/security/cacerts)._
* _Copy the cacerts file to your own security folder and add your certificates to it (default password: changeit). This will prevent any change on your JRE specification._
* _To enable it on your project, specify the **java.net.ssl** system properties at the runtime_
```bash
java -Djavax.net.ssl.trustStore=my_custm_path/cacerts -Djavax.net.ssl.trustStorePassword=changeit -jar ...
```



