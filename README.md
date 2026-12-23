<div align="center">

<img src="images/IIIHM%20LOGO.jpg" alt="IIIHM logo" width="180">

# IIIHM Website

The website of IEM's International Institute of Hotel Management, UEM Kolkata.

[![Deploy](https://img.shields.io/jenkins/build?jobUrl=https%3A%2F%2Fjenkins.iem.edu.in%2Fjob%2Fiiihm-uem-edu-in-pipeline&logo=jenkins&logoColor=white&label=deploy)](https://jenkins.iem.edu.in/job/iiihm-uem-edu-in-pipeline/)
[![Site](https://img.shields.io/website?url=https%3A%2F%2Fiiihm.uem.edu.in&label=site)](https://iiihm.uem.edu.in)

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Google Fonts](https://img.shields.io/badge/Google%20Fonts-4285F4?logo=googlefonts&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?logo=nginx&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?logo=jenkins&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?logo=cloudflare&logoColor=white)

[Live site](https://iiihm.uem.edu.in) · [Run locally](#run-locally) · [Edit the site](#edit-the-site) · [Deployment](#deployment)

</div>

## Overview

This is a one-page static site covering programmes, admissions, placements, campus life, events and staff. It has no framework, package manager or build step: the files in this repository are the files the server sends.

| Part | Built with |
| --- | --- |
| Page | HTML, with the CSS and JavaScript inside `index.html` |
| Fonts | Cormorant Garamond and DM Sans, from Google Fonts |
| Web server | Nginx on the IEMA private cloud, behind Cloudflare |
| Deployment | Jenkins, started by a GitHub webhook |

## Project structure

```text
.
├── index.html       # The whole site: markup, styles and scripts
├── 404.html         # "Page not found" page
├── images/          # Photos and logos
├── .claude/         # Local preview server settings
└── .github/         # Issue forms and pull request template
```

> [!NOTE]
> The live server sends the home page for unknown addresses, so visitors do not see `404.html` unless they open it directly.

## Run locally

You need Git and Python 3.

```bash
git clone https://github.com/iemaserver/IIIHM-Website.git
cd IIIHM-Website
python3 -m http.server 8000
```

Open <http://localhost:8000>. Refresh the page to see your changes.

## Edit the site

- **Text and sections:** each section in `index.html` has an `id`, such as `programs`, `admissions` or `contact`. The menu links to these, so change both together.
- **Colours and fonts:** set these in the `:root` block at the top of the styles. `404.html` has its own copy.
- **Facts:** the chat assistant keeps its own copy of phone numbers, dates, courses and staff names in `SYSTEM_PROMPT`, near the end of `index.html`. Update it when you change the page.
- **Images:** compress them before you add them to `images/`, and give each one alt text.
- **Layout:** check the page at phone (390px) and desktop (1440px) widths.

> [!IMPORTANT]
> Match the case of image names exactly. `BHHA.JPG` and `BHHA.jpg` are the same file on most Macs and Windows PCs, but not on the live server.

## Deployment

Each push to `main` deploys to <https://iiihm.uem.edu.in>. GitHub tells Jenkins about the push, and the [`iiihm-uem-edu-in-pipeline`](https://jenkins.iem.edu.in/job/iiihm-uem-edu-in-pipeline/) job runs these stages:

1. **Checkout** gets the latest commit on `main`.
2. **Package Website** packs the files into an archive.
3. **Deploy** copies the archive to the server, replaces the old files and reloads Nginx.
4. **Health Check** asks the server for the home page.

The pipeline script is not in this repository.

> [!WARNING]
> Each deploy clears the web folder first. Files added to the server by hand will be lost, so make every change through Git.

To check that a change is live, open the latest build in Jenkins and compare its **Revision** with the latest commit on `main`. Cloudflare rewrites the font and email links, so the live HTML will not match `index.html` exactly.
