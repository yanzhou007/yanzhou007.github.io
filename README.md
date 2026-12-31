# Yan Zhou academic website (Quarto)

## Publish without installing software
1. Create a **new public repository** called `yanzhou007.github.io` under your GitHub account, or back up and replace the contents of your existing repository. Use a `main` branch.
2. Upload **all files and folders** in this package to the repository root, including `.github/workflows/publish.yml` (the leading dot matters). GitHub's web uploader may not preserve empty directories; this package has none.
3. Go to Settings > Pages > Build and deployment > Source: **GitHub Actions**.
4. Check Actions for the `Publish Quarto website` workflow. After it succeeds, visit https://yanzhou007.github.io.
5. Edit any `.qmd` file using the GitHub pencil icon, then **Commit changes** to main. The site will rebuild automatically.

## Before publishing
- Check the publication list and research descriptions against your current CV.
- Add a professional photo only if you want one.
- Upload `cv.pdf` and uncomment the download link in `cv.qmd`.
- Remove or update any stale `CNAME` file/custom domain setting from the old repository.
- Do not delete the old repository until you have backed it up.

## Domain
The default personal-site URL for account `yanzhou007` is `https://yanzhou007.github.io`, not `https://yanzhou.github.io`. To use the latter, the GitHub account name must be `yanzhou` (if available). If you rename the account, rename the repository to `yanzhou.github.io` and update `site-url` in `_quarto.yml`.

## Local preview (optional)
Install Quarto from quarto.org and run `quarto preview` in the project directory.
