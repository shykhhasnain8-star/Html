# HTML to APK Converter

Starter project: builds a debug Android WebView APK from one HTML file or a ZIP website project using GitHub Actions.

## Limitations and security
- Supports `.html`/`.htm` or `.zip` containing `index.html` and relative assets. Not every arbitrary file can become an APK.
- Requires a GitHub repository and a fine-grained personal access token scoped only to that repository, with **Contents: Read and write** and **Actions: Read and write**. Never share the token. The builder page does not save it.
- GitHub Actions usage is subject to account limits. The output is a debug APK for testing, not a Play Store-ready signed release.

## Setup
1. Upload all contents of this folder to the root of your GitHub repository (including hidden `.github` folder).
2. Enable Actions.
3. For the builder website, open Settings → Pages, deploy from branch `main`, folder `/docs`.
4. Open the published Pages URL, choose your HTML or ZIP, fill app name/package ID, optional PNG icon, GitHub username/repository and fine-grained token.
5. Open Actions in the repository. When the workflow completes, download `converted-apk` from Artifacts.

ZIP must contain `index.html` at its root or inside one folder, with any assets it references.
