1. Install JDK: http://www.oracle.com/technetwork/java/javase/downloads/index.html

2. Download uber-apk-signer: https://github.com/patrickfav/uber-apk-signer/releases/

3. Install exp via npm: "npm install -g exp"

4. Increase "versionCode" in exp.json

5. Go to project folder and run "exp build:android"

6. Wait for exp cloud build to finish and download the apk (download link can be found via "exp build:status")

7. Re-sign the apk: "java -jar uber-apk-signer.jar -a [apk file] --ks [keystore file] --ksAlias [keystore alias]"  (Please check with Mike/Wei for our app's releasing keystore file, alias and password)

8. Log on https://play.google.com/apps/publish and publish the APK

Alternative solution:
https://gist.github.com/niftylettuce/bcbd13eb2f90f8a49129d0c88b8efed1