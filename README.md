# Kanha Goa website recreation — locally stored original images

This project references the original image files from the public Kanha Goa website. The actual image binaries are downloaded into `assets/` by the included script, then the site uses only local image paths.

## Automatic GitHub publishing (recommended)
1. Create a new public repository named `kanha-goa-website`.
2. Upload the contents of this folder to the repository root (including the hidden `.github` folder).
3. Open **Settings → Pages**. Under **Build and deployment**, choose **GitHub Actions**.
4. Open **Actions** and allow the workflow to run. It downloads the original image files into `assets/` and deploys the complete site.
5. The live URL appears in **Settings → Pages** after the workflow succeeds.

## Download the images to your own computer first (optional)
Install Python 3, then run from this folder:

```bash
python3 scripts/download_assets.py
```

After it completes, the `assets/` folder contains 17 original image files. You can then commit those files to GitHub as well.

## Important
- Image files are downloaded from `kanhagoa.com` when the script/workflow runs; this ZIP does not embed those binary image files because this environment cannot directly retrieve the source binaries.
- If Kanha changes or removes an original image URL, the downloader will report the failure rather than silently substituting another image.
- The project is an independent front-end recreation, not the original website source code.
