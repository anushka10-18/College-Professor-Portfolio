<p align="center">
  <img src="docs/banner.svg" alt="Academic Portfolio Banner" width="100%" />
</p>

<h1 align="center">Academic Portfolio — Prof. Arivanantham Thangavelu</h1>

<p align="center">
  A responsive academic portfolio website created for <strong>Arivanantham Thangavelu, Assistant Professor</strong>, showcasing biography, expertise, research contributions, publications, teaching philosophy, resume, certifications, and contact information.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/License-MIT-green.svg" alt="MIT License" />
  <img src="https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white" alt="HTML5" />
  <img src="https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white" alt="CSS3" />
  <img src="https://img.shields.io/badge/Bootstrap-7952B3?logo=bootstrap&logoColor=white" alt="Bootstrap" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black" alt="JavaScript" />
</p>

---

## Table of Contents

- [Project Overview](#project-overview)
- [Problem Statement & Solution](#problem-statement--solution)
- [Key Features](#key-features)
- [Technology Stack](#technology-stack)
- [How It Works](#how-it-works)
- [Site Structure Diagram](#site-structure-diagram)
- [Installation & Setup](#installation--setup)
- [Running Locally](#running-locally)
- [Project Structure](#project-structure)
- [Credits](#credits)
- [Future Improvements](#future-improvements)
- [Contributing](#contributing)
- [License](#license)

---

## Project Overview

This static multi-page portfolio website was built to present the academic profile of **Prof. Arivanantham Thangavelu** in a clean, structured, mobile-friendly layout. It organizes teaching experience, research areas, collaborations, resume highlights, and certifications into easily navigable sections.

---

## Problem Statement & Solution

| Problem | Proposed Solution |
| --- | --- |
| Academic profiles are often scattered across PDFs, university directories, and slide decks. | Consolidate biography, research contributions, teaching philosophy, resume, certifications, and contact details into one responsive web portfolio. |

---

## Key Features

- **Hero & About Summary** — Introduces Prof. Arivanantham Thangavelu and key academic highlights.
- **Biography & Expertise** — Detailed background and institutional experience.
- **Research Contributions & Publications** — Dedicated sections for research areas, collaborations, and academic activities.
- **Teaching & Mentorship** — Highlights teaching philosophy and subjects taught.
- **Resume Section** — Structured academic CV layout directly inside the page.
- **Professional Certifications** — Card/event-style showcase of completed certifications.
- **Get in Touch** — Contact section and form markup (`forms/`).
- **Additional Pages** — Includes `course-details.html` and `starter-page.html`.
- **Smooth Animations & Responsive Design** — Built with Bootstrap, AOS scroll animations, GLightbox, PureCounter, and Swiper.

---

## Technology Stack

Verified from `index.html`, `Readme.txt`, and `assets/vendor/`:

- **Markup & Styling:** HTML5, CSS3 (`assets/css/main.css`)
- **UI Framework & Icons:** Bootstrap, Bootstrap Icons
- **Interactions & Libraries:** Vanilla JavaScript (`assets/js/main.js`), AOS (Animate On Scroll), GLightbox, PureCounter, Swiper, `php-email-form`
- **Base Template:** Customized from the *Mentor* template by BootstrapMade

---

## How It Works

This is a purely static frontend website with no build step required. Opening `index.html` loads local CSS, JavaScript, vendor libraries, and images from `assets/` and `Images/`. Navigation links smoothly jump to each anchored section of the academic profile.

---

## Site Structure Diagram

```mermaid
flowchart TD
    Home[index.html] --> Hero[Hero & About Summary]
    Home --> Bio[Biography & Expertise]
    Home --> Research[Research Contributions & Publications]
    Home --> Teaching[Teaching & Mentorship]
    Home --> Resume[Resume]
    Home --> Certs[Professional Certifications]
    Home --> Contact[Get in Touch]
    Home --> Course[course-details.html]
```

---

## Installation & Setup

No package manager or build step is required.

```bash
git clone https://github.com/anushka10-18/College-Professor-Portfolio.git
cd College-Professor-Portfolio
```

---

## Running Locally

- **Option 1:** Open `index.html` directly in any modern web browser.
- **Option 2 (Recommended):** Serve the folder with a local HTTP server:
  ```bash
  python -m http.server 8000
  ```
  Then visit `http://localhost:8000` (or use **VS Code Live Server**).

---

## Project Structure

```text
College-Professor-Portfolio/
├── LICENSE                 # MIT License
├── README.md               # Project documentation
├── Readme.txt              # BootstrapMade Mentor template attribution
├── index.html              # Main academic portfolio page
├── course-details.html     # Course details page
├── starter-page.html       # Template starter page
├── docs/
│   └── banner.svg          # Repository banner
├── Images/                 # Additional portfolio images
├── forms/                  # Contact form assets
└── assets/
    ├── css/                # Custom stylesheets (main.css)
    ├── img/                # Site imagery, icons & illustrations
    ├── js/                 # UI scripts (main.js)
    ├── scss/               # SCSS notes
    └── vendor/             # AOS, Bootstrap, Bootstrap Icons, GLightbox, PureCounter, Swiper
```

---

## Credits

- Base layout customized from the **Mentor** Bootstrap template by [BootstrapMade](https://bootstrapmade.com/mentor-free-education-bootstrap-theme/).

---

## Future Improvements

- Connect the contact form to a live email/form backend (e.g., FormSubmit or EmailJS) for static hosting.
- Add downloadable PDF CV support and structured publication filters by year or topic.
- Add SEO metadata (`meta description`, Open Graph tags) and remove unused template pages/assets.

---

## Contributing

To suggest updates or fixes, fork the repository, create a feature branch, commit your changes, and open a Pull Request.

---

## License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details. *(Third-party template credits remain noted in `Readme.txt`.)*
