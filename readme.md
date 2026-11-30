<div align="center">

# The GitHub Workflow

### From your first commit to cloud deployment

An interactive workshop hub for learning Git, GitHub, GitHub Actions, and Azure Static Web Apps.

<p>
  <a href="https://github.com/precious-05/workshop_practice/actions/workflows/azure-static-web-apps-wonderful-sea-0f04bcd00.yml">
    <img src="https://img.shields.io/github/actions/workflow/status/precious-05/workshop_practice/azure-static-web-apps-wonderful-sea-0f04bcd00.yml?label=Azure%20deployment&style=for-the-badge&logo=githubactions&logoColor=white" alt="Azure deployment workflow status" />
  </a>
  <img src="https://img.shields.io/badge/workshop-Microsoft%20Learn%20Student%20Ambassador-5C2D91?style=for-the-badge&logo=microsoft&logoColor=white" alt="Microsoft Learn Student Ambassador workshop" />
</p>

<p>
  <a href="https://skillicons.dev">
    <img src="https://skillicons.dev/icons?i=git,github,githubactions,html,css,js,azure&theme=light" alt="Git, GitHub, GitHub Actions, HTML, CSS, JavaScript, and Azure" />
  </a>
</p>

</div>

---

## About the workshop

This repository is both the information hub and live demo for **The GitHub Workflow: From Your First Commit to Cloud Deployment**. Follow the journey from tracking changes locally to publishing a static website with GitHub Actions and Azure.

## What you'll learn

| Topic | What you'll explore |
| --- | --- |
| Git fundamentals | Track changes, stage files, and create commits |
| GitHub collaboration | Push to remote repositories and work with branches |
| GitHub Actions | Understand workflow files and automate deployment |
| Azure Static Web Apps | Publish a real static website to the cloud |

## Explore the demo

- **Live deployment status** displays a value configured in `script.js`.
- **Workshop checklist** can be shown or hidden as you follow the workshop.
- **Responsive layout** uses plain HTML and CSS, with no framework or build step required.

## Run it locally

1. Clone this repository and open its folder:

   ```bash
   git clone https://github.com/precious-05/workshop_practice.git
   cd workshop_practice
   ```

2. Open `index.html` in your browser.

   For automatic refresh while editing, open the folder in VS Code and use the **Live Server** extension.

## Deploy to Azure

The GitHub Actions workflow in `.github/workflows/` deploys the site to Azure Static Web Apps when changes are pushed to `main`. Configure the `AZURE_STATIC_WEB_APPS_API_TOKEN_WONDERFUL_SEA_0F04BCD00` repository secret in GitHub before deployment.

## Project structure

```text
workshop_practice/
├── .github/
│   └── workflows/    # Azure Static Web Apps deployment
├── index.html        # Workshop page
├── style.css         # Responsive styles
├── script.js         # Demo values and checklist interaction
└── readme.md         # Project guide
```

## Built with

<p>
  <a href="https://skillicons.dev">
    <img src="https://skillicons.dev/icons?i=html,css,js,azure&theme=light" alt="HTML, CSS, JavaScript, and Azure" height="40" />
  </a>
</p>

Created for an educational university workshop by a Microsoft Learn Student Ambassador.
