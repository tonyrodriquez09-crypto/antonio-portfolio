# Antonio Rodriquez Portfolio Website

This is a Quarto professional portfolio website created for IBM 3202 Term Project Final Deliverables.

## Pages Included

- Home
- Projects
- Dashboard
- Presentation
- Google Analytics
- Resume

## What to edit before submitting

1. Replace `YOUR-GITHUB-USERNAME` in `_quarto.yml` with your GitHub username.
2. Replace `YOUR-LINKEDIN` with your LinkedIn profile link, or remove the LinkedIn link.
3. Replace `your.email@example.com` in `resume.qmd` with your real email, or remove it.
4. Replace `images/profile-placeholder.svg` with a real professional photo if you want.
5. Add your final live website link and GitHub repo link to the submission document.

## Render locally

If Quarto is installed, run:

```bash
quarto render
```

Then preview:

```bash
quarto preview
```

## GitHub Pages publishing option

This project includes a GitHub Actions workflow at `.github/workflows/publish.yml`. After pushing the files to GitHub, go to:

Settings > Pages > Build and deployment > Source > GitHub Actions

The workflow will render the Quarto site and publish it to GitHub Pages.
