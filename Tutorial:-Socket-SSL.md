First off all, you need to insert the keys in you project. Use the client certificate, that there are two entries:

-----BEGIN CERTIFICATE-----

BASE64 code

-----END CERTIFICATE-----

For this example:

1- create a new folder /res/raw inside the project

2- Download the file http://www.java2s.com/Code/JarDownload/bcprov/bcprov-jdk16-1.45.jar.zip

3- insert the certificate to project with the command:

    keytool -importcert -v -trustcacerts -file "/path/to/certificate/ca.crt" -alias IntermediateCA -keystore "res/raw/client.bks" -provider org.bouncycastle.jce.provider.BouncyCastleProvider -providerpath "/path/to/jarfile/bcprov-jdk16-145.jar" -storetype BKS -storepass (password)

4- Paste RequestHTTPS.java inside your project 
download here
    https://gist.github.com/lucaspiressimao/6499643
5- call all requires inside you main file Activity

    require 'java'
    java_require 'yourpath/RequestHTTPS'
    java_import "yourpackage.RequestHTTPS"

Now you are ready to use it. How to?

    thread = Thread.new do
       request = RequestHTTPS.new(self)
       request.start(Ruboto::R::raw::client)
       #Here you have to do something to wait loading certificate
       retorno = request.GET("https://YOUR URL HERE")
    end