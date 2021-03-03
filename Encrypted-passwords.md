# Use of encrypted passwords in pipelines
Starting with version 1.0.0, all passwords in pipeline definitions, XML and code, have to be encrypted with the included RSA encryption functions, as descibed as follows:

* Build the project with the `gradle shadowJar` task or just the class `RSAKeyPairGenerator`.
* Execute the class `RSAKeyPairGenerator`, e.g. `java -cp "converterservices-1.0.0-all.jar;." de.axxepta.converterservices.security.RSAKeyPairGenerator`.
* Copy the created files `privateKey` and `publicKey` into the directory `src/main/resources/de/axxepta/converterservices/security`.
* Rebuild the project.

Now you can encrypt password by calling the class `de.axxepta.converterservices.security.RSAKeyPairGenerator.RSACryptor` with password as parameter, like

> `java -cp "converterservices-1.0.0-all.jar;." de.axxepta.converterservices.security.RSACryptor unencryptedPassword`

and use the encrypted passwords in your pipeline definitions.