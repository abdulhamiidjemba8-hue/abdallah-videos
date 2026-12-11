Abdalla Videos MP4 engine fix

Replace the repository's root index.html with this index.html.
Replace .github/workflows/android.yml with the workflow in this package.
Commit/push both files to GitHub, then wait for the Android APK workflow to finish.

The workflow installs and packages FFmpeg locally into the APK assets. The app no longer downloads the FFmpeg engine or worker from a CDN at export time.
