Create a **premium, modern personal portfolio website for AAFAYT**, a young maker, builder, creator, and technology enthusiast.

The website should feel like a **high-end creative technology portfolio** with a minimalist editorial and experimental aesthetic. Take inspiration from the overall feeling of modern experimental portfolio websites such as bleibtgleich.dev, but **do NOT copy its code, exact layout, text, branding, graphics, or visual identity**. Create a completely original design.

## TECHNOLOGY REQUIREMENTS

Build the entire website using:

* **React.js**
* **Vite**
* Modern **HTML5**
* Modern **CSS3**
* JavaScript / JSX
* No Bootstrap
* No jQuery
* No unnecessary UI libraries
* Keep the project lightweight and easy to edit

The project must be:

* Fully compatible with **Vercel**
* Ready for production deployment
* Responsive on desktop, laptop, tablet and mobile
* SEO-friendly
* Fast-loading
* Accessible
* Easy to modify later

Use a clean project structure such as:

```text
aafayt-portfolio/
├── public/
├── src/
│   ├── components/
│   ├── sections/
│   ├── assets/
│   ├── App.jsx
│   ├── main.jsx
│   └── styles.css
├── index.html
├── package.json
├── vite.config.js
└── README.md
```

Create reusable React components for:

* Navbar
* Hero
* Projects
* Experience
* About
* Skills
* Statistics
* Contact
* Footer

---

# DESIGN DIRECTION

Create a visual identity based around:

* Off-white / warm white background
* Almost-black typography
* Very limited colors
* Huge typography
* Strong contrast
* Large whitespace
* Thin borders
* Editorial layouts
* Experimental composition
* Minimal UI
* Premium creative-agency feeling
* Youthful technology-maker personality

Avoid:

* Generic SaaS layouts
* Colorful gradients
* Excessive rounded cards
* Bootstrap-style components
* Stock-template appearance
* School-project appearance
* Overly flashy gaming aesthetics

Use typography similar to a combination of:

* Bold grotesk / modern sans-serif for large headings
* Monospace font for labels, categories and metadata

You may use Google Fonts such as **Inter** and **DM Mono**.

---

# NAVIGATION

Create a fixed minimal navigation bar.

Left side:

**AAFAYT®**

Right side:

**WORK**
**ABOUT**
**EXPERIENCE**
**CONTACT**

Requirements:

* Fixed at the top
* Minimal spacing
* Small typography
* Smooth hover underline animation
* Smooth scrolling to sections
* On mobile, convert into a clean mobile menu
* Navigation should not feel like a standard template

---

# HERO SECTION

Create a dramatic full-screen hero.

Large typography:

**AAFAYT**

Under or beside it:

**MAKER / BUILDER / CREATOR**

Description:

> I build, experiment and learn through robotics, code, woodworking and creative technology.

Include:

* Small location/date metadata
* Small "MAKER / CREATOR" metadata
* Scroll indicator
* Down arrow
* Smooth entrance animation
* Large typography that dominates the viewport

The hero should immediately communicate:

**creative + technical + experimental + personal**

Use subtle motion rather than flashy effects.

---

# SELECTED WORK SECTION

Section heading:

**01 / SELECTED WORK**

Small secondary text:

**PROJECTS / EXPERIMENTS**

Create four large project entries.

## PROJECT 01

Category:

**ROBOTICS**

Title:

**BATTLE BOTS**

Description:

> Building small machines, testing ideas and turning simple components into working robots.

## PROJECT 02

Category:

**GAME DEVELOPMENT**

Title:

**GAME LAB**

Description:

> Experiments with C++, game logic, interactive systems and creative coding.

## PROJECT 03

Category:

**WOODWORKING**

Title:

**WOOD WORKS**

Description:

> Hands-on woodworking projects and workshops where ideas become physical objects.

## PROJECT 04

Category:

**MAKERS ASYLUM**

Title:

**BUILD MODE**

Description:

> Exploring 3D printing, electronics, PCB design, VR and arcade-machine building.

Each project should contain:

* Large project number
* Category
* Huge title
* Description
* Large visual area
* Placeholder image/video area
* Small "EXPLORE ↗" interaction
* Hover animation
* Image zoom effect
* Typography movement
* Subtle grid/background animation

Use placeholder visuals that look intentional and premium, not empty gray boxes.

Structure each project like an editorial case-study preview.

---

# EXPERIENCE SECTION

Heading:

**02 / EXPERIENCE**

Secondary label:

**LEARN / MAKE / SHARE**

Create a large timeline/editorial layout.

## MAKERS ASYLUM

Year:

**2026**

Description:

> Explored 3D printing, electronics, PCB design, VR, arcade-machine building and creative technology.

## CIRCLEU

Year:

**2026**

Description:

> Conducted a woodworking workshop and taught participants how to safely use woodworking tools and make simple wooden keychains.

Use:

* Large numbers
* Thin dividing lines
* Large typography
* Hover movement
* Scroll reveal animation
* Editorial timeline feeling

Do not make it look like a traditional résumé timeline.

---

# ABOUT SECTION

Heading:

**03 / ABOUT**

Create a bold split-screen layout.

Large typography:

**CURIOUS.**

**HANDS-ON.**

About text:

> I'm Aafayt — a young maker who likes learning by building. I enjoy technology, robotics, football, coding and making things with my hands. This website is a growing collection of the things I create and the skills I learn along the way.

Make the paragraph feel editorial and personal.

Add skill tags:

* ROBOTICS
* C++
* 3D PRINTING
* ELECTRONICS
* WOODWORKING
* CREATIVE TECHNOLOGY
* GAME DEVELOPMENT

Use simple outlined tags with subtle hover transitions.

---

# STATISTICS SECTION

Create a bold statistics section with very large animated numbers.

Display:

**10+**
Projects & Experiments

**4+**
Technology Areas

**∞**
Ideas to Build

Requirements:

* Numbers should animate/reveal when scrolling into the section
* Very large typography
* Minimal layout
* Thin borders
* Editorial appearance

---

# CONTACT SECTION

Create the most dramatic section near the end.

Heading:

**04 / CONTACT**

Large text:

**LET'S**

**BUILD.**

Subtitle:

> Have an idea? Let's make it real.

Add social links:

**EMAIL ↗**

**GITHUB ↗**

**INSTAGRAM ↗**

**YOUTUBE ↗**

Use placeholder links for now.

Example placeholders:

```text
mailto:hello@aafayt.dev
https://github.com/
https://instagram.com/
https://youtube.com/
```

Make the links visually minimal and animated.

---

# FOOTER

Create a very minimal footer.

Left:

**AAFAYT®**

Center:

**BUILT WITH CURIOSITY — 2026**

Right:

**BACK TO TOP ↑**

Add social links if appropriate.

---

# ANIMATIONS

Use polished, subtle animations throughout the website.

Implement:

1. Hero text reveal on page load
2. Fade + upward reveal for sections
3. Scroll-triggered animations using Intersection Observer
4. Project hover movement
5. Image zoom on project hover
6. Animated arrows
7. Navigation hover transitions
8. Skill-tag hover interaction
9. Statistics reveal animation
10. Smooth scrolling
11. Small cursor interaction on desktop

Animations should feel:

**smooth, premium and intentional**

Do not use excessive bouncing, glowing, flashing or gaming-style animation.

Respect:

```css
@media (prefers-reduced-motion: reduce)
```

and reduce animations for users who prefer less motion.

---

# CUSTOM CURSOR

On desktop, create a very subtle custom cursor.

Use:

* Small circular dot
* Smooth movement
* Optional slight enlargement over interactive elements

Hide or disable the custom cursor on mobile devices.

Do not make the cursor distracting.

---

# RESPONSIVE DESIGN

The website must look excellent on:

* Large desktop
* Standard desktop
* Laptop
* Tablet
* Mobile

Desktop:

* Large editorial layouts
* Huge typography
* Horizontal compositions

Tablet:

* Reduce typography
* Maintain spacing
* Preserve hierarchy

Mobile:

* Stack project layouts vertically
* Keep typography large but readable
* Simplify navigation
* Maintain whitespace
* Keep animations lightweight
* Make buttons and links easy to tap

Test for widths around:

```text
1440px
1200px
992px
768px
480px
375px
```

---

# PERFORMANCE

Optimize for:

* Fast initial load
* Minimal JavaScript
* Optimized assets
* No unnecessary dependencies
* Lazy-load project images
* Avoid huge media files
* Keep animations GPU-friendly

Use transforms and opacity for animations where possible.

Avoid unnecessary scroll listeners when Intersection Observer can be used.

---

# ACCESSIBILITY

Include:

* Semantic HTML
* Proper heading hierarchy
* Alt text for images
* Keyboard-accessible buttons and links
* Visible focus states
* Good contrast
* Reduced-motion support
* Accessible navigation

---

# SEO

Add suitable metadata in `index.html`.

Title:

**AAFAYT — Maker / Builder / Creator**

Description:

> AAFAYT is a young maker and technology enthusiast exploring robotics, coding, woodworking and creative technology.

Also add:

* viewport
* description
* Open Graph metadata
* favicon placeholder
* proper document language

---

# VERCEL DEPLOYMENT

The project MUST work directly on Vercel.

Use:

```bash
npm install
npm run dev
npm run build
```

The production build should generate successfully using Vite.

Include a README explaining:

1. How to install dependencies
2. How to run locally
3. How to build
4. How to deploy to Vercel
5. Where to edit content
6. Where to replace project images
7. Where to change social links

Do not require a backend.

Do not require environment variables.

---

# CODE QUALITY

Write clean, production-quality React code.

Use reusable components instead of putting everything into one file.

Keep data separate from presentation where practical.

For projects, create a JavaScript array and map over it rather than duplicating markup.

Example concept:

```js
const projects = [
  {
    number: "01",
    category: "ROBOTICS",
    title: "BATTLE BOTS",
    description: "..."
  }
];
```

Use semantic sections and reusable components.

Add comments only where they genuinely help future editing.

---

# CONTENT EDITING

Make it easy for Aafayt to later replace:

* Project descriptions
* Project images
* GitHub URL
* Instagram URL
* YouTube URL
* Email address
* Experience text
* Skills
* Statistics

Do not hard-code everything in multiple locations.

---

# FINAL RESULT

The final website should feel like a **real premium creative technology portfolio created by a young maker**, not a school website.

The visual personality should communicate:

**BUILD.**

**EXPERIMENT.**

**LEARN.**

**CREATE.**

Make the finished design:

**bold + minimal + editorial + experimental + technical + personal + premium**

Most importantly, create an **ORIGINAL visual system** inspired only by the general mood of modern experimental portfolios, without copying any existing website.
