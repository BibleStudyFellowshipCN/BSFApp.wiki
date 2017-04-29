1. Install JDK: http://www.oracle.com/technetwork/java/javase/downloads/index.html

2. Install Android Studio: https://developer.android.com/studio/

2. Download uber-apk-signer: https://github.com/patrickfav/uber-apk-signer/releases/

3. Install exp via npm: "npm install -g exp"

4. Go to project folder and run "exp build:android"

5. Wait for exp cloud build to finish and download the apk (download link can be found via "exp build:status")

6. Re-sign the apk: "java -jar uber-apk-signer.jar -a [apk file] --ks [keystore file] --ksAlias [keystore alias]"  (Please check with Mike/Wei for our app's releasing keystore file, alias and password)

7. Log on https://play.google.com/apps/publish and publish the APK