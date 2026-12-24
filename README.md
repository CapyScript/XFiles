# XFiles 3.2 — GitHub Pages (upload-ready)

## Easiest upload
1. Create a new repository on GitHub (Public is easiest for GitHub Pages).
2. Open the repository and choose **Add file → Upload files**.
3. Drag in **all three files in this folder**: `index.html`, `XFiles-3.2-Android-download.apk`, and `README.md`.
4. Commit the upload to the `main` branch.
5. Go to **Settings → Pages**.
6. Under **Build and deployment**, choose **Deploy from a branch**.
7. Select branch **main**, folder **/(root)**, then press **Save**.
8. Wait for GitHub Pages to publish, then open the URL shown on the Pages settings screen.

The site is self-contained in the root `index.html`. The APK is a sibling file so the download link works when served from the same GitHub Pages root.

## Notes
- This is a static web app; browser storage is local to each visitor's browser.
- Browser search needs a search URL template configured by the user. The page does not operate an independent web crawler/index.
- The script lab is a restricted JavaScript preview, not a full Android VM or a malware-proof sandbox.
- The APK is the original supplied APK, not a newly compiled XFiles 3.2 Android release.
