# SnapClass | Product Landing Page

<p align="center">
  <strong>A dedicated product website for the SnapClass AI attendance platform.</strong><br>
  Flask-rendered landing page with product features, teacher/student journeys, and application links.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Flask-Web%20Framework-000000?logo=flask&logoColor=white" alt="Flask">
  <img src="https://img.shields.io/badge/HTML5-Website-E34F26?logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-Styling-1572B6?logo=css3&logoColor=white" alt="CSS3">
</p>

---

## Overview

This repository contains the **SnapClass marketing and product landing page**. It introduces the SnapClass attendance platform, presents key capabilities and interface previews, and directs users to the separate attendance application.

The landing page and the attendance system are maintained in separate repositories.

- **Landing page:** [sc-landing-page](https://github.com/Himanshu-verma121/sc-landing-page)
- **Attendance application:** [snapclass-main](https://github.com/Himanshu-verma121/snapclass-main)
- **Live landing page:** [sc-landing-page-seven-lilac.vercel.app](https://sc-landing-page-seven-lilac.vercel.app/)
- **Live attendance app:** [snapclass-main-sc-hv.streamlit.app](https://snapclass-main-sc-hv.streamlit.app/)

## Page Highlights

- Product overview and feature sections
- Face-based attendance workflow overview
- Sequential voice attendance overview
- Teacher journey: login, dashboard, subject management, attendance records
- Student journey: enrollment, biometric registration, attendance dashboard
- Product screenshots and visual demonstrations
- Calls to action linking to the attendance application

## Page Structure

```mermaid
flowchart TD
    A[SnapClass Landing Page] --> B[Product Introduction]
    A --> C[Feature Overview]
    A --> D[Teacher Journey]
    A --> E[Student Journey]
    A --> F[Technology Overview]
    B --> G[Open Attendance App]
    C --> G
    D --> G
    E --> G
```

## Tech Stack

| Area | Technology |
|---|---|
| Server | Flask |
| Templates | Jinja2 / HTML |
| Styling | CSS |
| Static assets | Product logo and demo screenshots |

## Project Structure

```text
sc-landing-page/
├── app.py
├── requirements.txt
├── templates/
│   └── index.html
└── static/
    ├── img/
    │   ├── logo.png
    │   └── demo/
    └── ...
```

## Run Locally

```bash
git clone https://github.com/Himanshu-verma121/sc-landing-page.git
cd sc-landing-page

python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS / Linux
# source .venv/bin/activate

pip install -r requirements.txt
python app.py
```

Open [http://localhost:5002](http://localhost:5002).

## Deployment

The Flask application serves the landing page from `templates/index.html` and its assets from `static/`. Configure the hosting platform to install dependencies from `requirements.txt` and run the Flask app with a production WSGI server.

This repository is the website only; attendance processing, user accounts, and classroom records belong to the separate SnapClass application.
