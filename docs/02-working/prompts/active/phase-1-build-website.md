---
sync:
  type: doc
  layer: Website — Professional Services
build:
  status: todo
  phase: 1
  priority: P0
  depends_on: []
  started_at: null
  completed_at: null
---

# Phase 1: Build Professional Services Website

**Goal:** A complete, deployed professional services website with all sections — hero, services, team/about, credentials & trust, testimonials, contact. Mobile-first, semantic HTML, performance-optimised.

**PRD Reference:** `docs/01-planning/product-requirements/website-professional-services-prd.md`

---

## Build Path Detection

Detect your environment:

- **IDE Path** (Claude Code, Cursor, Codex) — you have filesystem access, can create files, run dev servers
- **Conversational Path** (Claude Desktop, Host Direct) — you have MCP tools, build in conversation, deploy via `host_app_upload`

Both paths produce the same output — a deployed website. Follow the instructions for your environment below.

---

## IDE Path

### 1. Project Setup

Create a single-page website project:

```
website-professional-services/
├── index.html          # Main page with all sections
├── styles.css          # All styles (mobile-first)
├── script.js           # Minimal JS (smooth scroll, mobile menu toggle, form validation)
└── assets/             # Images and icons
    ├── hero.jpg            # Professional hero image (team, office, or abstract)
    ├── team/               # Team headshots (optimised WebP/JPG)
    ├── logos/              # Client logos, certification badges
    ├── favicon.svg         # Business icon or monogram
    └── og-image.jpg        # Social sharing image (1200x630)
```

### 2. HTML Structure

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="[Business Name] — [what you do] for [who you serve]. [Key differentiator].">
  <title>[Business Name] — [What You Do]</title>
  <link rel="icon" href="assets/favicon.svg" type="image/svg+xml">
  <meta property="og:title" content="[Business Name] — [What You Do]">
  <meta property="og:description" content="[One-line value proposition]">
  <meta property="og:image" content="assets/og-image.jpg">
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=DM+Sans:wght@400;500;600&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="styles.css">

  <!-- Structured Data: ProfessionalService + LocalBusiness -->
  <script type="application/ld+json">
  {
    "@context": "https://schema.org",
    "@type": "ProfessionalService",
    "name": "[Business Name]",
    "image": "[hero image URL]",
    "description": "[What you do for who you serve]",
    "address": {
      "@type": "PostalAddress",
      "streetAddress": "[Street Address]",
      "addressLocality": "[City]",
      "addressRegion": "[State]",
      "postalCode": "[Postcode]",
      "addressCountry": "[Country Code]"
    },
    "telephone": "[Phone Number]",
    "email": "[Email]",
    "url": "[Website URL]",
    "priceRange": "[$$]",
    "openingHoursSpecification": {
      "@type": "OpeningHoursSpecification",
      "dayOfWeek": ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday"],
      "opens": "09:00",
      "closes": "17:00"
    },
    "sameAs": [
      "https://linkedin.com/company/[handle]"
    ]
  }
  </script>
</head>
<body>
  <nav id="navbar"><!-- Sticky nav with logo + links + Book a Consultation CTA --></nav>
  <main>
    <section id="hero"><!-- Value proposition, who you help, primary CTA --></section>
    <section id="services"><!-- Services card grid --></section>
    <section id="about"><!-- Team, firm story, mission --></section>
    <section id="credentials"><!-- Certifications, memberships, awards, client logos --></section>
    <section id="testimonials"><!-- Client testimonials --></section>
    <section id="contact"><!-- Contact form, phone, email, optional Calendly embed --></section>
  </main>
  <footer><!-- Copyright, quick links, social --></footer>
  <script src="script.js"></script>
</body>
</html>
```

### 3. Build Sections

#### 3.1 Navigation

Sticky top nav bar. Clean, professional appearance.

```html
<nav id="navbar" class="navbar">
  <div class="nav-inner container">
    <a href="#hero" class="nav-logo">[Business Name]</a>
    <button class="nav-toggle" aria-label="Toggle menu" aria-expanded="false">
      <span class="hamburger"></span>
    </button>
    <ul class="nav-links">
      <li><a href="#services">Services</a></li>
      <li><a href="#about">About</a></li>
      <li><a href="#credentials">Why Us</a></li>
      <li><a href="#testimonials">Testimonials</a></li>
      <li><a href="#contact" class="nav-cta">Book a Consultation</a></li>
    </ul>
  </div>
</nav>
```

- White/light background with a subtle bottom border. No transparent-to-solid transition (professional services should feel established, not trendy).
- CTA button in the accent colour.
- On mobile, hamburger toggle opens a slide-down menu.

#### 3.2 Hero (`#hero`)

Strong value proposition above the fold. This is not a visual showcase — it is a statement of competence and trust.

```html
<section id="hero" class="hero">
  <div class="container hero-content">
    <div class="hero-text">
      <p class="hero-eyebrow">[Industry] Professionals</p>
      <h1 class="hero-title">[Clear value proposition — what you do for who you serve]</h1>
      <p class="hero-subtitle">[2-3 sentence expansion: the problem you solve, results you deliver, why clients choose you]</p>
      <div class="hero-actions">
        <a href="#contact" class="btn btn-primary">Book a Free Consultation</a>
        <a href="#services" class="btn btn-outline">Our Services</a>
      </div>
    </div>
    <div class="hero-image">
      <img src="assets/hero.jpg" alt="[Business Name] team at work" loading="eager">
    </div>
  </div>
</section>
```

- Two-column layout on desktop: text left, image right. Stacked on mobile with text first.
- H1 should be the value proposition, not the business name (business name is in the nav).
- Example H1: "Strategic Financial Advice for Growing Businesses" not "Welcome to Smith & Co."
- Use a professional photo — team at work, the office, or an abstract/geometric image. Avoid stock photos of handshakes.

#### 3.3 Services (`#services`)

A card grid displaying 3-6 services with clear descriptions.

```html
<section id="services" class="services">
  <div class="container">
    <h2 class="section-title">Our Services</h2>
    <p class="section-subtitle">How we help [ideal client type] achieve [desired outcome].</p>

    <div class="services-grid">
      <div class="service-card">
        <div class="service-icon">
          <!-- Simple SVG icon or emoji -->
        </div>
        <h3 class="service-name">[Service Name]</h3>
        <p class="service-description">[2-3 sentence description of the service, who it's for, and the outcome]</p>
        <a href="#contact" class="service-link">Learn more &rarr;</a>
      </div>
      <!-- Repeat for each service (3-6 cards) -->
    </div>
  </div>
</section>
```

- **Grid layout**: 1 column on mobile, 2 on tablet, 3 on desktop. All cards the same height.
- **Card design**: White background with a subtle shadow or border. Icon at top, heading, description, and a "Learn more" link that scrolls to the contact section.
- **Icons**: Simple line icons or SVGs. Keep them consistent in style (all outline or all filled, not mixed).
- Each card's "Learn more" link scrolls to the contact section with the service pre-selected if the contact form has a service dropdown.

#### 3.4 About / Team (`#about`)

Introduce the firm and its people. Trust is built through faces and credentials.

```html
<section id="about" class="about">
  <div class="container">
    <div class="about-intro">
      <h2 class="section-title">About [Business Name]</h2>
      <p class="about-text">[2-3 paragraphs: founding story, mission, what sets you apart, your approach to client work]</p>
    </div>

    <div class="team-grid">
      <div class="team-card">
        <div class="team-photo">
          <img src="assets/team/person-1.jpg" alt="[Full Name], [Title]" loading="lazy">
        </div>
        <h3 class="team-name">[Full Name]</h3>
        <p class="team-title">[Title / Role]</p>
        <p class="team-bio">[1-2 sentence bio — qualifications, experience, specialisation]</p>
        <a href="https://linkedin.com/in/[handle]" target="_blank" rel="noopener" aria-label="[Name] on LinkedIn" class="team-linkedin">
          <!-- LinkedIn SVG icon -->
        </a>
      </div>
      <!-- Repeat for each team member -->
    </div>
  </div>
</section>
```

- **Firm intro**: 2-3 paragraphs centred above the team grid. Focus on mission, approach, and values.
- **Team cards**: Photo (square or circle crop), name, title, short bio, LinkedIn link. Grid layout: 1 column mobile, 2 tablet, 3-4 desktop.
- **Photos**: Professional headshots on a neutral background. Consistent style across all team members.

#### 3.5 Credentials & Trust (`#credentials`)

The trust section. Display certifications, memberships, awards, and client logos.

```html
<section id="credentials" class="credentials">
  <div class="container">
    <h2 class="section-title">Why Choose Us</h2>

    <!-- Stats / Key Numbers -->
    <div class="stats-row">
      <div class="stat">
        <span class="stat-number">[15]+</span>
        <span class="stat-label">Years Experience</span>
      </div>
      <div class="stat">
        <span class="stat-number">[500]+</span>
        <span class="stat-label">Clients Served</span>
      </div>
      <div class="stat">
        <span class="stat-number">[98]%</span>
        <span class="stat-label">Client Retention</span>
      </div>
      <div class="stat">
        <span class="stat-number">[12]</span>
        <span class="stat-label">Team Members</span>
      </div>
    </div>

    <!-- Certifications & Memberships -->
    <div class="cert-section">
      <h3 class="credentials-subtitle">Certifications & Memberships</h3>
      <div class="logo-bar">
        <img src="assets/logos/cert-1.png" alt="[Certification Name]" loading="lazy">
        <img src="assets/logos/cert-2.png" alt="[Membership Name]" loading="lazy">
        <img src="assets/logos/cert-3.png" alt="[Award Name]" loading="lazy">
        <!-- Repeat for each certification/membership -->
      </div>
    </div>

    <!-- Client Logos (optional) -->
    <div class="client-section">
      <h3 class="credentials-subtitle">Trusted By</h3>
      <div class="logo-bar">
        <img src="assets/logos/client-1.png" alt="[Client Name]" loading="lazy">
        <img src="assets/logos/client-2.png" alt="[Client Name]" loading="lazy">
        <!-- Repeat for notable clients -->
      </div>
    </div>
  </div>
</section>
```

- **Stats row**: 3-4 key numbers in a horizontal row. Large numbers, small labels. Centre-aligned. Use CSS counters or just static text.
- **Logo bar**: A horizontally scrollable row of greyscale logos (certification bodies, industry memberships, client logos). Use CSS `filter: grayscale(100%)` for consistency, with colour on hover.
- **Awards**: If the firm has won awards, list them here with the award logo and year.
- This section builds trust through social proof and authority — it is critical for professional services.

#### 3.6 Testimonials (`#testimonials`)

Client testimonials with names, titles, and companies.

```html
<section id="testimonials" class="testimonials">
  <div class="container">
    <h2 class="section-title">What Our Clients Say</h2>

    <div class="testimonials-grid">
      <blockquote class="testimonial-card">
        <p class="testimonial-text">"[Testimonial text — 2-4 sentences about the experience and results]"</p>
        <footer class="testimonial-author">
          <img src="assets/team/client-1.jpg" alt="[Client Name]" class="testimonial-avatar" loading="lazy">
          <div>
            <cite class="testimonial-name">[Client Name]</cite>
            <span class="testimonial-role">[Title], [Company]</span>
          </div>
        </footer>
      </blockquote>
      <!-- Repeat for 3-6 testimonials -->
    </div>
  </div>
</section>
```

- **Card layout**: 1 column mobile, 2 tablet, 3 desktop. White cards with a subtle left border in the accent colour.
- **Avatar**: Small circular photo of the client (optional — use initials circle if no photo available).
- **Attribution**: Full name, title, and company. This is critical for credibility in professional services.
- Use larger quote marks as a decorative element (CSS `::before` with a large quote character).

#### 3.7 Contact (`#contact`)

A professional contact section with a form, phone, email, and optional Calendly embed.

```html
<section id="contact" class="contact">
  <div class="container contact-grid">
    <div class="contact-info">
      <h2 class="section-title">Get in Touch</h2>
      <p class="contact-lead">Ready to discuss how we can help? Book a free consultation or send us a message.</p>

      <div class="contact-detail">
        <h3>Phone</h3>
        <a href="tel:[phone number]" class="phone-link">[Formatted Phone Number]</a>
      </div>

      <div class="contact-detail">
        <h3>Email</h3>
        <a href="mailto:[email]" class="email-link">[email@example.com]</a>
      </div>

      <div class="contact-detail">
        <h3>Office</h3>
        <address>
          <p>[Street Address]</p>
          <p>[City, State Postcode]</p>
        </address>
      </div>

      <div class="contact-detail">
        <h3>Hours</h3>
        <p>Monday - Friday: 9:00 AM - 5:00 PM</p>
      </div>

      <div class="contact-social">
        <a href="[linkedin-url]" target="_blank" rel="noopener" aria-label="LinkedIn"><!-- LinkedIn SVG icon --></a>
        <a href="[facebook-url]" target="_blank" rel="noopener" aria-label="Facebook"><!-- Facebook SVG icon --></a>
      </div>
    </div>

    <div class="contact-form-wrap">
      <!-- Option A: Contact Form -->
      <form class="contact-form" action="#" method="POST" novalidate>
        <div class="form-group">
          <label for="contact-name">Full Name *</label>
          <input type="text" id="contact-name" name="name" required>
          <span class="form-error" aria-live="polite"></span>
        </div>
        <div class="form-group">
          <label for="contact-email">Email *</label>
          <input type="email" id="contact-email" name="email" required>
          <span class="form-error" aria-live="polite"></span>
        </div>
        <div class="form-group">
          <label for="contact-phone">Phone</label>
          <input type="tel" id="contact-phone" name="phone">
        </div>
        <div class="form-group">
          <label for="contact-service">Service of Interest</label>
          <select id="contact-service" name="service">
            <option value="">Select a service</option>
            <option value="[service-1]">[Service 1]</option>
            <option value="[service-2]">[Service 2]</option>
            <option value="[service-3]">[Service 3]</option>
            <option value="other">Other</option>
          </select>
        </div>
        <div class="form-group">
          <label for="contact-message">Message *</label>
          <textarea id="contact-message" name="message" rows="5" required></textarea>
          <span class="form-error" aria-live="polite"></span>
        </div>
        <button type="submit" class="btn btn-primary btn-lg">Send Message</button>
        <p class="form-note">We typically respond within 1 business day.</p>
      </form>

      <!-- Option B: Calendly embed (uncomment if user prefers) -->
      <!--
      <div class="calendly-embed">
        <iframe src="https://calendly.com/[username]/consultation" width="100%" height="700" frameborder="0" title="Book a consultation"></iframe>
      </div>
      -->
    </div>
  </div>
</section>
```

- Two-column layout on desktop: contact info left, form right. Stacked on mobile.
- Form fields: Name (required), Email (required), Phone (optional), Service dropdown (optional), Message (required).
- Client-side validation with inline error messages. Add a `TODO` comment noting the form needs a backend or form service.
- Option B: Calendly embed for direct booking. Commented out by default — the conversational path should ask which the user prefers.
- LinkedIn is the most important social link for professional services.

#### 3.8 Footer

```html
<footer class="footer">
  <div class="container footer-inner">
    <div class="footer-brand">
      <p class="footer-name">[Business Name]</p>
      <p class="footer-tagline">[One-line description]</p>
    </div>
    <div class="footer-links">
      <a href="#services">Services</a>
      <a href="#about">About</a>
      <a href="#contact">Contact</a>
    </div>
    <div class="footer-legal">
      <p>&copy; [Year] [Business Name]. All rights reserved.</p>
      <!-- Optional: Privacy Policy / Terms links -->
    </div>
  </div>
</footer>
```

### 4. CSS Architecture

Mobile-first with breakpoints at 768px and 1024px.

```css
/* ============================================
   Design Tokens
   ============================================ */
:root {
  /* Colours — Professional & Authoritative */
  --color-primary: #1e293b;         /* Slate / navy */
  --color-background: #ffffff;      /* Clean white */
  --color-surface: #f8fafc;         /* Light grey */
  --color-text: #1e293b;            /* Dark slate */
  --color-text-muted: #64748b;      /* Medium grey */
  --color-accent: #0d9488;          /* Teal */
  --color-accent-hover: #0f766e;
  --color-border: #e2e8f0;
  --color-white: #ffffff;

  /* Alternative: Gold accent */
  /* --color-accent: #b8860b; */
  /* Alternative: Navy + gold is classic professional services */
  /* --color-primary: #0f172a; --color-accent: #d4a017; */

  /* Typography — Clean sans-serif throughout */
  --font-heading: 'Inter', system-ui, sans-serif;
  --font-body: 'DM Sans', 'Inter', system-ui, sans-serif;

  /* Spacing */
  --space-xs: 0.5rem;
  --space-sm: 1rem;
  --space-md: 2rem;
  --space-lg: 4rem;
  --space-xl: 6rem;
  --space-section: 8rem;

  /* Sizing */
  --container-max: 1200px;
  --nav-height: 64px;
  --border-radius: 8px;
  --border-radius-lg: 16px;

  /* Transitions */
  --transition-fast: 150ms ease;
  --transition-base: 300ms ease;
}

/* ============================================
   Reset & Base
   ============================================ */
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
html { scroll-behavior: smooth; scroll-padding-top: var(--nav-height); }
body {
  font-family: var(--font-body);
  color: var(--color-text);
  background: var(--color-background);
  line-height: 1.6;
  -webkit-font-smoothing: antialiased;
}
img { max-width: 100%; height: auto; display: block; }
a { color: inherit; text-decoration: none; }
ul { list-style: none; }

.container {
  max-width: var(--container-max);
  margin: 0 auto;
  padding: 0 var(--space-sm);
}
@media (min-width: 768px) {
  .container { padding: 0 var(--space-md); }
}

/* ============================================
   Key Patterns
   ============================================ */

section { padding: var(--space-xl) 0; }
@media (min-width: 768px) { section { padding: var(--space-section) 0; } }

.section-title {
  font-family: var(--font-heading);
  font-size: clamp(2rem, 4vw, 3rem);
  font-weight: 700;
  margin-bottom: var(--space-xs);
}

.section-subtitle {
  color: var(--color-text-muted);
  margin-bottom: var(--space-lg);
  font-size: 1.1rem;
  max-width: 600px;
}

/* Hero — two column */
.hero { padding-top: calc(var(--nav-height) + var(--space-xl)); }
.hero-content {
  display: grid;
  grid-template-columns: 1fr;
  gap: var(--space-lg);
  align-items: center;
}
@media (min-width: 768px) {
  .hero-content { grid-template-columns: 1fr 1fr; }
}
.hero-title {
  font-size: clamp(2rem, 4vw, 3.5rem);
  font-weight: 700;
  line-height: 1.15;
  margin-bottom: var(--space-sm);
}

/* Services grid */
.services-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: var(--space-md);
}
@media (min-width: 768px) {
  .services-grid { grid-template-columns: repeat(2, 1fr); }
}
@media (min-width: 1024px) {
  .services-grid { grid-template-columns: repeat(3, 1fr); }
}
.service-card {
  background: var(--color-white);
  border: 1px solid var(--color-border);
  border-radius: var(--border-radius-lg);
  padding: var(--space-md);
  transition: box-shadow var(--transition-base);
}
.service-card:hover {
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.08);
}
.service-icon { font-size: 2rem; margin-bottom: var(--space-sm); }
.service-name {
  font-family: var(--font-heading);
  font-size: 1.25rem;
  font-weight: 600;
  margin-bottom: var(--space-xs);
}
.service-link {
  display: inline-block;
  margin-top: var(--space-sm);
  color: var(--color-accent);
  font-weight: 500;
}

/* Team grid */
.team-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: var(--space-md);
  margin-top: var(--space-lg);
}
@media (min-width: 768px) {
  .team-grid { grid-template-columns: repeat(2, 1fr); }
}
@media (min-width: 1024px) {
  .team-grid { grid-template-columns: repeat(3, 1fr); }
}
.team-card { text-align: center; }
.team-photo {
  width: 160px; height: 160px;
  border-radius: 50%;
  overflow: hidden;
  margin: 0 auto var(--space-sm);
}
.team-photo img { width: 100%; height: 100%; object-fit: cover; }

/* Stats row */
.stats-row {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: var(--space-md);
  margin-bottom: var(--space-lg);
  text-align: center;
}
@media (min-width: 768px) {
  .stats-row { grid-template-columns: repeat(4, 1fr); }
}
.stat-number {
  display: block;
  font-family: var(--font-heading);
  font-size: clamp(2rem, 4vw, 3rem);
  font-weight: 700;
  color: var(--color-accent);
}
.stat-label {
  color: var(--color-text-muted);
  font-size: 0.9rem;
}

/* Logo bar */
.logo-bar {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: center;
  gap: var(--space-md);
  margin-top: var(--space-sm);
}
.logo-bar img {
  height: 40px;
  width: auto;
  filter: grayscale(100%);
  opacity: 0.6;
  transition: all var(--transition-base);
}
.logo-bar img:hover { filter: grayscale(0%); opacity: 1; }

/* Testimonials */
.testimonials { background: var(--color-surface); }
.testimonials-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: var(--space-md);
}
@media (min-width: 768px) {
  .testimonials-grid { grid-template-columns: repeat(2, 1fr); }
}
@media (min-width: 1024px) {
  .testimonials-grid { grid-template-columns: repeat(3, 1fr); }
}
.testimonial-card {
  background: var(--color-white);
  padding: var(--space-md);
  border-radius: var(--border-radius-lg);
  border-left: 4px solid var(--color-accent);
  position: relative;
}
.testimonial-card::before {
  content: '\201C';
  font-size: 4rem;
  color: var(--color-border);
  position: absolute;
  top: 0.5rem;
  left: 1rem;
  line-height: 1;
  font-family: Georgia, serif;
}
.testimonial-text {
  padding-top: var(--space-md);
  font-style: italic;
  margin-bottom: var(--space-sm);
}
.testimonial-author {
  display: flex;
  align-items: center;
  gap: var(--space-xs);
}
.testimonial-avatar {
  width: 40px; height: 40px;
  border-radius: 50%;
  object-fit: cover;
}
.testimonial-name { font-weight: 600; display: block; }
.testimonial-role { font-size: 0.85rem; color: var(--color-text-muted); }

/* Contact grid */
.contact-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: var(--space-lg);
}
@media (min-width: 768px) {
  .contact-grid { grid-template-columns: 1fr 1fr; }
}

/* Contact form */
.contact-form .form-group { margin-bottom: var(--space-sm); }
.contact-form label {
  display: block;
  font-weight: 500;
  margin-bottom: 0.25rem;
  font-size: 0.9rem;
}
.contact-form input,
.contact-form select,
.contact-form textarea {
  width: 100%;
  padding: 0.75rem;
  border: 1px solid var(--color-border);
  border-radius: var(--border-radius);
  font-family: var(--font-body);
  font-size: 1rem;
}
.contact-form input:focus,
.contact-form select:focus,
.contact-form textarea:focus {
  outline: none;
  border-color: var(--color-accent);
  box-shadow: 0 0 0 3px rgba(13, 148, 136, 0.1);
}
.form-error {
  display: block;
  color: #dc2626;
  font-size: 0.85rem;
  min-height: 1.2rem;
}

/* Buttons */
.btn {
  display: inline-block;
  padding: 0.875rem 2rem;
  border-radius: var(--border-radius);
  font-family: var(--font-body);
  font-weight: 600;
  font-size: 1rem;
  cursor: pointer;
  transition: all var(--transition-fast);
  text-align: center;
  border: none;
}
.btn-primary {
  background: var(--color-accent);
  color: var(--color-white);
}
.btn-primary:hover { background: var(--color-accent-hover); }
.btn-outline {
  background: transparent;
  color: var(--color-primary);
  border: 2px solid var(--color-border);
}
.btn-outline:hover { border-color: var(--color-primary); }
.btn-lg { padding: 1rem 2.5rem; font-size: 1.1rem; }
```

### 5. JavaScript (script.js)

Implement the following in vanilla JS (no frameworks):

1. **Smooth scroll** — handled by CSS `scroll-behavior: smooth`, but add JS fallback for anchor clicks with offset for the sticky nav.
2. **Mobile menu toggle** — toggle `nav-open` class on body, update `aria-expanded`.
3. **Navbar scroll effect** — add `scrolled` class to `#navbar` when `scrollY > 10`, adding a subtle shadow.
4. **Form validation** — validate required fields (name, email, message) on submit. Check email format with a regex. Display inline error messages in `.form-error` spans. Prevent submission if validation fails. Add a `TODO` comment noting the form needs a backend.
5. **Scroll reveal** — use `IntersectionObserver` to add `.revealed` class to sections as they enter the viewport. CSS handles the animation (fade-up).
6. **Stats counter animation** — when the stats row enters the viewport, animate numbers counting up from 0 to their final value over 1.5 seconds. Use `IntersectionObserver` to trigger once.

### 6. Deploy

```bash
# Via Waymaker CLI
cd website-professional-services
waymaker push

# Or via MCP tool
# Use host_app_upload with all files
```

---

## Conversational Path

### Step 1: Gather Business Details

Ask the user these questions in order (skip any they've already answered):

**Essential (ask first):**

1. What is your business name?
2. What do you do, in one sentence? (e.g., "Financial advisory for small businesses", "Architecture and interior design for commercial spaces")
3. Who is your ideal client? (e.g., "Small business owners with 5-50 employees", "Property developers in Sydney")
4. What are your main services? List 3-6 with a brief description of each.

**Content (ask next):**

5. Tell me about your firm — founding story, mission, what sets you apart. 2-3 paragraphs.
6. Who are your team members? For each person I need: full name, title/role, and a 1-2 sentence bio. Do you have headshots?
7. What certifications, memberships, or industry body logos should I display? (e.g., CPA, RIBA, ISO certified, member of [industry association])
8. Any awards or notable achievements?
9. Share 3-6 client testimonials. For each: the quote, the client's name, their title, and their company.
10. How should clients contact you? (a) A contact form on the site, (b) A Calendly booking link (provide URL), (c) Phone/email only.
11. What is your phone number and email address?
12. What is your office address?

**Optional (ask last):**

13. Do you have key stats to display? (e.g., "15+ years experience", "500+ clients served", "98% retention rate")
14. Do you have notable client logos I can display in a "Trusted By" section?
15. What are your social media profiles? (LinkedIn is most important for professional services)
16. Do you have a preferred colour scheme? The default is navy/slate with teal accents, but I can use your brand colours.

### Step 2: Build the Website

Using the information gathered, build the complete website:

1. **Create `index.html`** with all 6 sections populated with the user's content. Fill in the ProfessionalService structured data (JSON-LD) with real business details.
2. **Create `styles.css`** with the complete design token system and responsive layout from the IDE path above. Adjust colours if the user has brand guidelines.
3. **Create `script.js`** with all interactive features — mobile menu, form validation, scroll effects, stats counter.
4. Use placeholder text for any content the user hasn't provided yet (mark with `<!-- TODO: Replace with actual content -->` comments).
5. If the user prefers a Calendly embed over a contact form, uncomment Option B and remove Option A.
6. Populate the services dropdown in the contact form with their actual service names.

### Step 3: Deploy

```
Use MCP tool: host_app_upload
Files: index.html, styles.css, script.js, plus any asset files
App name: "[business-slug]" or custom name
```

Confirm the live URL with the user. Walk through each section:
- Does the hero value proposition capture what they do and who they serve?
- Are all services listed with accurate descriptions?
- Are team bios and photos correct?
- Do certifications and logos display properly?
- Are testimonials attributed correctly?
- Does the contact form or Calendly embed work?
- Is the phone, email, and address correct?

---

## Design Tokens

| Token | Value |
|-------|-------|
| Primary | `#1e293b` (slate / navy) |
| Background | `#ffffff` (clean white) |
| Surface | `#f8fafc` (light grey) |
| Accent/CTA | `#0d9488` (teal) |
| Text | `#1e293b` (dark slate) |
| Text Muted | `#64748b` (medium grey) |
| Font Headings | Inter (sans-serif) |
| Font Body | DM Sans (sans-serif) |

**Alternative palettes** (ask the user):
- Navy + gold: `--color-primary: #0f172a; --color-accent: #d4a017`
- Charcoal + teal: `--color-primary: #374151; --color-accent: #0d9488`
- Slate + blue: `--color-primary: #334155; --color-accent: #2563eb`

## Technical Requirements

- Semantic HTML5 (`nav`, `main`, `section`, `footer`, `address`, `blockquote`, `cite`)
- Mobile-first CSS (375px base, 768px tablet, 1024px desktop)
- Compressed images, lazy loading for team photos and logos
- `tel:` links for phone numbers
- Proper heading hierarchy (one `h1` on the value proposition, logical `h2`-`h4`)
- Alt text on all images with descriptive content
- ProfessionalService + LocalBusiness structured data (JSON-LD) for SEO
- Smooth scroll navigation with offset for sticky nav
- Contact form with client-side validation (required fields, email format)
- Calendly embed option for direct booking
- Greyscale logo bar for certifications and client logos
- Stats counter animation triggered on scroll
- No dependencies — vanilla HTML, CSS, JS only
- No render-blocking resources — fonts loaded with `display=swap`

## Acceptance Criteria

- [ ] All 6 sections present and populated (hero, services, about/team, credentials, testimonials, contact)
- [ ] Mobile responsive (375px through 1024px+)
- [ ] Services displayed in a card grid (1/2/3 columns responsive)
- [ ] Team members shown with headshots, names, titles, bios, and LinkedIn links
- [ ] Credentials section displays stats, certification logos, and client logos
- [ ] Testimonials show quotes with full attribution (name, title, company)
- [ ] Contact form validates required fields with inline error messages
- [ ] Sticky nav with "Book a Consultation" CTA
- [ ] Page loads < 3 seconds
- [ ] Semantic HTML with proper heading hierarchy
- [ ] ProfessionalService structured data is valid (test at https://validator.schema.org/)
- [ ] Deploy succeeds to Waymaker Host

## Complexity Advisory

Both build paths work well for website blueprints. Websites are single-phase builds with straightforward HTML/CSS — conversational and IDE paths produce equivalent results.
