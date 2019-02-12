## Instruction for sign and build project with PGP signature ##
1. Go to https://www.gnupg.org/ and install GnuPG package following instructions from the website for your OS.

2. Follow instructions on http://central.sonatype.org/pages/working-with-pgp-signatures.html and generate your key pair.
Also if you already have a key pair, you might put them in .gnupg directory under your home directory. 
Note: if you use windows (especially win8), then you might use another program from http://www.gpg4win.org if you have troubles or errors. Also, the distribution contains Kleopatra key management program, which utilizes importing/exporting keys if needed.

3. Don't forget to distribute your public key as shown in the instructions above.

4. If you use NetBeans and it was run at a moment of key creation, then restart IDE.

5. Now you can build and deploy project.

#
## Deploying an artifact on Maven Central ##
#
The whole process described in https://central.sonatype.org/pages/ossrh-guide.html.
For deploying you must have an account in https://issues.sonatype.org .
Credentials from that resource must be included in your setting.xml in .m2 directory like this:

    <settings>
      <servers>
        <server>
          <id>ossrh</id>
          <username>your-jira-id</username>
          <password>your-jira-pwd</password>
        </server>
      </servers>
    </settings>

After that, you must go to https://oss.sonatype.org/, check uploaded artifact and if it is ok, release version.
