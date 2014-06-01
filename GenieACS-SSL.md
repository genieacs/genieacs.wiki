In it's default-state GenieACS is accessed via an unencrypted HTTP connection. If you establish the TR-069 connection via a public network (e.g. "Internet"), this leads to the problem that confidential information are exchange as plain text (for example confidential SIP credential).

To establish an encrypted connection via CPE and GenieACS (and vice versa), you need the following:

- a valid certificate (by a Certificate Authority or as self-signed certificate)
- a CPE capable of storing (additional) certificates

In the <i>/pathtogenieacs/config/</i> folder are to example files, httpscert.crt (the certificate) and httpscert.key (the private key to the certificate). It's a self-signed certifcate by Zaid (owner of GenieACS). <b><i>WARNING!:</i></b> Don't use those both, because the certificate is allready expired!

To use this certificate you have to push it onto your CPE. Most CPEs allow to upload a certificate, which to trust, via it's web interface. If your CPE doesn't support this, it might be neccessary to implement it into the filesystem.

What if I don't have a certificate from a CA?:

If you didn't bought/got a certificate from a CA, you can self-sign one. For this you need openssl installed (use the latest version). To generate them, use the following commands:

<pre>
openssl genrsa 1024 > key.pem
openssl req -x509 -new -key key.pem > cert.pem
</pre>

<b>Attention:</b> When the second command is issued, there are multiple prompts to enter date for that certificate. The most important on is the 

<pre>
User@Host:~$ openssl req -x509 -new -key key.pem > cert.pem
You are about to be asked to enter information that will be incorporated
into your certificate request.
What you are about to enter is what is called a Distinguished Name or a DN.
There are quite a few fields but you can leave some blank
For some fields there will be a default value,
If you enter '.', the field will be left blank.
-----
Country Name (2 letter code) [AU]:DE
State or Province Name (full name) [Some-State]:Hamburg
Locality Name (eg, city) []:Hamburg
Organization Name (eg, company) [Internet Widgits Pty Ltd]:ACS
Organizational Unit Name (eg, section) []:ACSTest
<b>Common Name (e.g. server FQDN or YOUR name) []:mydomain.toacs.com</b>
Email Address []:help@toacs.com
User@Host:~$ 
</pre>

After generating both files (key.pem/cert.pem) you need, it is advised to do, to rename them to httpscert.crt (cert.pem) and httpscert.key (key.pem) and copy both into the <i>config/</i> folder. 
