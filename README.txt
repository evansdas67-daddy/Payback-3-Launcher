PAYBACK 3 LAUNCHER — Android source project

Included:
- Native Android launcher screen in landscape orientation.
- Actual Payback 3 launcher icon extracted from the APK provided in this conversation.
- STORY / PLAY-style menu, SETTINGS dialog and SELECT control.
- PLAY and SELECT open the installed app with package name net.apex_designs.pb3.
- GitHub Actions workflow to compile a debug APK in the cloud.

Important limitations:
- This is a separate launcher. It does not replace or alter Payback 3's own splash/loading screen.
- It does not include or redistribute the Payback 3 game APK or its full game assets.
- The launcher source has not been compiled or device-tested here. The current environment has no Android SDK, Gradle installation or network access, so a final APK cannot be honestly supplied from this environment.
- The supplied game APK filename indicates a modified third-party build. Its safety cannot be verified from archive inspection.

Build the APK using GitHub Actions from an Android phone:
1. Extract this ZIP.
2. In a browser, create a new empty repository on GitHub.
3. Upload all files and folders from this extracted project into the repository. Keep the hidden .github/workflows/build-apk.yml file; if using GitHub's web upload, ensure hidden folders are included. Alternatively use GitHub's upload files page and upload the files from the extracted folder.
4. Open the repository's Actions tab. Select "Build Payback 3 Launcher APK".
5. Tap "Run workflow" and wait for the build to finish.
6. Open the completed workflow run, scroll to Artifacts, and download "Payback3Launcher-debug-apk".
7. Extract the downloaded artifact ZIP; install app-debug.apk. Android may ask permission to install apps from that browser/file manager.
8. Make sure Payback 3 is already installed on the phone before pressing PLAY.

The GitHub Actions build is an automated cloud build. It is not a signed Play Store release; it is a debug APK for personal testing.
