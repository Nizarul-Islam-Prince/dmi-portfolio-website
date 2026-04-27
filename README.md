# DMI Portfolio Website (Static HTML/CSS)

This repository contains a clean, professional-looking **static portfolio website** used in **DevOps Micro Internship (DMI)** Week 1 to practice:
- Linux basics
- Nginx hosting
- Deployment proof / ownership
- Production-style checks

✅ Students deploy this website on an Ubuntu VM using Nginx and keep it live for 24 hours.

---

## Who is this for?
- DMI students (beginner → intermediate)
- Anyone learning how to host a static site with Nginx on Linux

---

## What you will build
A portfolio-style website hosted on:
- **Ubuntu VM**
- **Nginx**
- Accessible via: `http://<public-ip>`

---

## Mandatory Ownership Proof (DMI Rule)
Before you deploy, you MUST edit the footer and add your details:

Original:

```html
<p>Crafted with <span>cloud</span> excellence by Pravin Mishra</p>
```

Add this line (example):

```html
<p><strong>Deployed by:</strong> DMI Cohort 2 | Nizarul Islam Prince |  | Week 3 | 27-04-2026</p>
```

✅ This proof must be visible in your browser screenshot submission.

Add a section like this:

📅 Footer Deploy Date

The footer dynamically displays the deployment date using JavaScript.

✔️ Requirement
Show current deployment date automatically in footer
⚙️ How it works

The date is generated using JavaScript Date() and formatted using toLocaleDateString().

💻 Code Snippet

Footer HTML

<footer>
  <p>Deployed on: <span id="deployDate"></span></p>
</footer>

JavaScript

function formatDate(date) {
  const options = { day: '2-digit', month: 'short', year: 'numeric' };
  return date.toLocaleDateString('en-GB', options);
}

document.getElementById("deployDate").textContent =
  formatDate(new Date());
📝 Note
Date is automatically generated during page load.