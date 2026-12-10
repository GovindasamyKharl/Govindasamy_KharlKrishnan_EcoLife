# ECOLIFE Website — Project Handoff

## Project Information

**Project Name:** ECOLIFE  
**Course:** BSIT
**Project Type:** Environmental Awareness Website  
**Student Name:** Govindasamy, Kharl Krishnan L. 
**Date:** November 2026

---

## 1. Project Overview

ECOLIFE is an environmental awareness website designed to help students and community members understand environmental problems and learn simple ways to protect the environment.

The website provides information about waste segregation, recycling, pollution, and practical environmental tips. It uses a simple layout and clear navigation so visitors can easily find the information they need.

## 2. UX Project Proposal

### User Problem

Many students and community members are not fully aware of proper waste segregation, recycling, and ways to reduce pollution. Environmental information can also be scattered across different websites, making it difficult to find useful information in one place.

ECOLIFE addresses this problem by providing organized environmental information and practical suggestions in one website.

### Target Audience

The target audience includes junior and senior high school students and members of the local community.

Visitors may access the website using mobile phones, tablets, or desktop computers. Some users may have limited internet access or different levels of digital experience. The website should therefore use readable text, clear labels, simple navigation, and accessible images.

### Aesthetic Theme

The website uses a simple, nature-inspired design with green and light neutral colors. The layout focuses on readability and organized information rather than complicated visual effects.

The design includes clear headings, navigation links, images, and content sections to make the website easy to understand.

### Interface Goals

1. **Easy Navigation** – Visitors should be able to move between the website pages without difficulty.
2. **Environmental Awareness** – The website should explain topics such as waste segregation, recycling, and pollution.
3. **Practical Information** – Visitors should find simple environmental tips they can apply in everyday life.
4. **Accessible Content** – Text, labels, and images should be presented clearly.
5. **Contact Information** – Visitors should be able to find the contact section and its form.

---

## 3. Website Pages

The current ECOLIFE website contains these pages:

| Page | Purpose |
|---|---|
| Home | Introduces ECOLIFE and its purpose |
| About | Explains the website and its environmental goals |
| Waste Segregation | Provides information about separating waste |
| Recycling | Explains recycling and its importance |
| Pollution | Discusses different types of pollution |
| Tips | Shares practical environmental tips |
| Resources | Provides additional environmental information |
| Contact | Provides contact information and a contact section |

---

## 4. Project Folder Structure

The project should be organized using the required HUMCOM1 folder structure. The existing website files should be placed inside the project folder.

Activity 6, [Lastname] - Folder/
│
├── index.html
├── about.html
├── waste-segregation.html
├── recycling.html
├── pollution.html
├── tips.html
├── resources.html
├── contact.html
├── HANDOFF.md
│
├── css/
│   └── style.css
│
└── assets/
    └── images/
```

**Important:** The current website package uses an `images/` folder. For the required HUMCOM1 structure, move the image files into `assets/images/` and update the image paths in the HTML files accordingly.

The Week 2 instructions also require `gallery.html` and a four-link navigation menu in this order: HOME, ABOUT, GALLERY, CONTACT. These must be added if the current website files do not already contain them.

---

## 5. CSS Design System

The website uses a simple design system to keep its appearance consistent.

The `:root` section in `css/style.css` should contain reusable design tokens for:

- Primary color
- Secondary color
- Background color
- Surface or card color
- Text color
- Border color
- Font family
- Base font size
- Spacing values
- Border radius
- Card width

These variables make it easier to update the website's design without changing every CSS rule individually.

---

## 6. Week 1 — Workspace Setup and Project Pitch

### Requirements Checklist

- [ ] Create the root project folder using the required naming format.
- [ ] Create `index.html`.
- [ ] Create `HANDOFF.md`.
- [ ] Create `css/style.css`.
- [ ] Create `assets/images/`.
- [ ] Add the required CSS design tokens.
- [ ] Complete all four sections of the UX project proposal.
- [ ] Check that the folder structure is organized.

---

## 7. Week 2 — Layout Foundation

### Required HTML Structure

The main page should use semantic HTML elements:

- `<header>` for the website heading.
- `<nav>` for the navigation links.
- `<main>` for the main content.
- `<section class="card">` for the main content card.
- `<form>` for the contact form.
- `<footer>` for the footer information.

### Required Navigation

The Week 2 navigation must contain four working local links in this order:

1. HOME — `index.html`
2. ABOUT — `about.html`
3. GALLERY — `gallery.html`
4. CONTACT — `contact.html`

### Required Main Card

The main section should contain:

- An image using `assets/images/placeholder.png` or another correct local image path.
- A Full Name input field.
- An Email Address input field.
- A Message textarea.
- A visible label for every form field.

The card should be centered using CSS Flexbox or Grid rather than positioning or large margin adjustments.

### Requirements Checklist

- [ ] Use semantic HTML elements.
- [ ] Add the four navigation links in the required order.
- [ ] Create all four required navigation pages.
- [ ] Add one main section with `class="card"`.
- [ ] Add an image inside the card.
- [ ] Add the Full Name field.
- [ ] Add the Email Address field.
- [ ] Add the Message textarea.
- [ ] Give every form field a label.
- [ ] Center the card using Flexbox or Grid.
- [ ] Add a footer.

---

## 8. Accessibility and Usability

The website should follow these basic accessibility practices:

- Use readable text sizes.
- Use clear and descriptive headings.
- Provide alternative text for meaningful images.
- Use labels for all form fields.
- Keep navigation consistent.
- Make the layout usable on mobile and desktop screens.
- Maintain sufficient contrast between text and backgrounds.

---

## 9. Current Limitations and Items to Verify

The following items should be checked before submitting the final project:

1. Confirm that the project folder follows the required naming format.
2. Confirm that the image folder is named `assets/images/`.
3. Confirm that every image path points to the correct location.
4. Add `gallery.html` if it is not yet included.
5. Confirm that the required four-link navigation appears in the specified order.
6. Confirm that the main card contains the required image and labelled form fields.
7. Test all local navigation links.
8. Check the website on both desktop and mobile screen sizes.
9. Capture screenshots of the completed work for progress checking.

**Note:** The existing ECOLIFE pages provide the environmental website content, but their presence alone does not confirm that every Week 1 and Week 2 requirement has been completed.

---

## 10. Final Handoff Notes

The ECOLIFE website is intended to provide a simple and organized way to learn about environmental awareness. Its content focuses on waste segregation, recycling, pollution, and practical environmental actions.

Before submission, verify the required folder structure, CSS design tokens, navigation links, image paths, semantic HTML layout, and contact form. Make sure the actual website files match the requirements and that all pages open correctly.

**End of Handoff Document**