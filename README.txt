ABDALLA VIDEOS — COMPLETE PROJECT

FILES
- index.html: app interface and media editor
- .github/workflows/android.yml: GitHub Actions Android APK build
- manifest.webmanifest: installable web app metadata
- sw.js: offline app shell cache
- capacitor.config.json: Android wrapper configuration
- logo.png: app icon (replace with your own logo if desired)

IMPORTANT FIX
The media file input is no longer display:none. It is visually hidden off-screen so Android WebView can invoke the native file chooser when the user taps Add media. The Add media buttons call the picker directly from the tap event.

GITHUB UPLOAD
Upload the contents of this folder to the ROOT of your repository, preserving the .github/workflows/android.yml path. Do not upload the outer folder itself as a nested folder.

BUILD APK
Open GitHub > repository > Actions > Build Abdalla Videos APK > Run workflow. When complete, open the workflow run and download the Abdalla-Videos-Android-APK artifact.

NOTES
- MP4 export uses FFmpeg loaded from a CDN, so the first MP4 conversion needs an internet connection. The app shell can open offline after it has been cached, but MP4 conversion will not work offline until the FFmpeg engine has been cached separately.
- APK builds are produced by GitHub Actions; this ZIP does not contain a prebuilt APK.
