# Professional Services Website — Product Requirements

**Status:** Approved
**Author:** Waymaker
**Date:** 2026-03-03

## Problem Statement

Professionals — accountants, lawyers, financial advisors, management consultants, architects, and similar service providers — live and die by credibility. A potential client considering a new accountant or lawyer will search online, and within seconds they form a judgment based on what they find. Without a website, that judgment is formed by a sparse LinkedIn profile, an outdated directory listing, or nothing at all. None of these communicate competence, specialisation, or trustworthiness.

A LinkedIn profile is not a substitute for a professional website. LinkedIn controls the layout, buries contact information behind login walls, and places competitors' profiles in the sidebar. A dedicated website, by contrast, is a controlled environment where the professional can present their qualifications, explain their services, showcase client results, and make it easy to get in touch — all without distraction.

For professional services, the website is the digital equivalent of a well-appointed office. It signals that the practitioner takes their work seriously, invests in their practice, and is established enough to warrant a proper online presence. The cost of not having one is invisible but real: every potential client who searches, finds nothing credible, and moves on to a competitor who does have a website.

## Goals

1. **Establish credibility instantly** — Within 5 seconds of landing, the visitor should understand who the professional is, what they do, and why they are qualified.
2. **Clearly communicate services** — List all service offerings with enough detail for a potential client to self-qualify ("yes, they do what I need").
3. **Generate enquiries** — Drive visitors to make contact via form, phone, or booking link. Every section should nudge toward the contact CTA.
4. **Rank for local and service-specific searches** — Appear in results for "[service] [location]" queries (e.g. "tax accountant Brisbane" or "family lawyer Sydney CBD").
5. **Build trust through social proof** — Surface testimonials, credentials, and professional memberships to overcome the "can I trust this person with my [money/legal matter/business]?" hesitation.

## Non-Goals

- **This is not a client portal.** The site does not include login functionality, document sharing, or secure messaging. Client portals are separate software (e.g. Karbon, Clio, Practice Ignition).
- **This is not a blog or thought leadership platform.** There is no blog section. Content marketing is a separate initiative.
- **This is not an e-commerce or payment processing site.** The site does not accept payments or sell products.
- **This is not a multi-office directory.** The blueprint is designed for a single practice or location.

## Sections

### Hero Banner

**Purpose:** Establish credibility immediately. The hero must communicate three things in under 5 seconds: who you are, what you do, and who you do it for. This is not the place for vague corporate language — it should be specific and confident.

**Content Questions:**
- What is your business name?
- In one sentence, what services do you provide?
- Who is your ideal client? (e.g. "Small business owners," "Families and individuals," "Tech startups")
- Do you have a professional headshot or team photo?

**Design Notes:** Clean, authoritative layout. Business name and one-liner prominently displayed. Professional headshot or team photo (not a stock image — authenticity matters for trust). A single primary CTA: "Get in Touch" or "Book a Consultation." The colour palette should feel trustworthy — navy, charcoal, or slate. Avoid busy backgrounds or decorative elements that undermine professionalism.

---

### Services

**Purpose:** Clearly list all service offerings so a potential client can quickly determine whether this professional can help them. Services should be specific enough to be useful ("Business Tax Returns & BAS Lodgement") rather than vague ("Tax Services").

**Content Questions:**
- What are your main services? (Aim for 3-6 distinct offerings)
- Can you write a 2-3 sentence description of each service?
- Do you offer packages or tiered pricing?
- Are there services you specialise in versus services you offer generally?

**Design Notes:** Card-based layout — one card per service. Each card has a heading, a brief description (2-3 sentences), and optionally an icon. If the professional has a signature or flagship service, it should be visually distinguished (larger card, highlighted border, or "Most Popular" label). A subtle CTA on each card: "Learn More" or "Enquire About This Service" that scrolls to the contact section.

---

### Team / About

**Purpose:** People hire people, not businesses. This section introduces the humans behind the practice — their qualifications, experience, and personality. For solo practitioners, this is the "About Me" section. For small firms, it introduces key team members.

**Content Questions:**
- Who are the key people in the practice? (Names, titles, roles)
- What are their qualifications and professional memberships?
- Do you have professional headshots for each person?
- What is the founding story of the practice? Why did you start it?

**Design Notes:** For solo practitioners: full-width split layout with photo on one side, bio on the other. For teams: a grid of profile cards with headshot, name, title, and a brief bio. Qualifications and memberships listed as credential badges or text beneath the bio. The tone should be warm and approachable — this is where the professional becomes a person. Avoid corporate jargon; write like a human.

---

### Credentials & Trust

**Purpose:** Display professional accreditations, memberships, certifications, awards, and notable clients or projects. This section answers the unspoken question: "Are they legitimate?" In regulated professions (accounting, law, financial advice), credentials are not optional — they are expected.

**Content Questions:**
- What professional bodies are you a member of? (e.g. CPA Australia, Law Society, CFA Institute)
- What certifications or licences do you hold?
- Have you received any awards or industry recognition?
- Can you name notable clients or projects? (With permission)

**Design Notes:** Logo grid for professional body memberships (e.g. CPA, Law Society, AICD logos). Awards displayed as badges or a simple list with year. If notable clients can be named, display their logos. This section should be compact and scannable — it is about visual trust signals, not long-form content. A light grey or off-white background to visually separate it from adjacent sections.

---

### Testimonials

**Purpose:** Social proof from real clients. In professional services, a single strong testimonial from a named client can be more persuasive than any amount of self-promotion. This section lets past clients speak on behalf of the practice.

**Content Questions:**
- Do you have 3-5 client testimonials you can share?
- Can you include the client's name and company? (Even first name + industry is better than anonymous)
- Do you have any case studies or measurable outcomes you can reference? (e.g. "Saved $120K in tax over 3 years")

**Design Notes:** Card layout — each testimonial in its own card with quotation marks, the testimonial text, and the client's name and company (or industry). If a testimonial includes a measurable outcome, highlight the number in a larger font or accent colour. A carousel is acceptable for 5+ testimonials, but a static grid of 3 cards is cleaner for fewer. Avoid anonymous testimonials — they carry no weight.

---

### Contact

**Purpose:** Make it as easy as possible for a potential client to get in touch. This is the conversion section — every other section on the page exists to drive the visitor here. The form should be short, the phone number should be prominent, and if a booking link exists, it should be front and centre.

**Content Questions:**
- What is the best phone number for enquiries?
- What is the email address?
- What is the office address? (If applicable)
- What fields should the contact form include? (Recommended: name, email, phone, service interest dropdown, message)
- Do you have a booking link for consultations? (e.g. Calendly, Acuity)

**Design Notes:** Two-column layout on desktop — contact form on one side, contact details and map on the other. The form should be concise: name, email, phone (optional), service interest (dropdown), and message. A booking link (Calendly, Acuity) should be displayed as a prominent alternative to the form: "Prefer to book directly? Schedule a call." Phone number displayed in large, clickable format. Office address with an embedded Google Maps iframe if applicable.

---

## Design Specification

| Token | Value |
|-------|-------|
| Colour Palette | Professional and trustworthy — navy blue, charcoal, or slate as primary. White or light grey background. Gold or teal accents for CTAs. |
| Typography | Clean sans-serif throughout (e.g. Inter, DM Sans). Slightly larger body text for readability. Bold headings. |
| Mood | Authoritative, trustworthy, approachable. Professional but not cold. |
| Layout | Clean sections with clear separation. Generous whitespace. Cards for services and testimonials. Sticky CTA in the header. |

## Content Requirements

What the user must provide:

- Business name and one-sentence service description
- Ideal client description (who they serve)
- Professional headshot or team photo (not stock imagery)
- 3-6 service descriptions with names and 2-3 sentence explanations
- Bios for key team members with qualifications, titles, and headshots
- Founding story or "about" narrative
- Professional body memberships and logos (CPA, Law Society, etc.)
- Certifications, licences, and awards
- 3-5 client testimonials with names and companies (or industries)
- Contact details: phone, email, office address
- Contact form field preferences (recommended: name, email, phone, service interest, message)
- Booking link (Calendly, Acuity, or similar) if available
- Social media profile URLs (LinkedIn at minimum)

## Technical Requirements

- Single-page layout with smooth scroll navigation
- Semantic HTML: `nav`, `main`, `section`, `footer`
- Mobile-first responsive design (375px → 768px → 1024px+)
- Performance: compressed images, lazy loading, minimal JS
- Accessibility: proper heading hierarchy, alt text, colour contrast (WCAG AA)
- SEO: meta title + description, Open Graph tags, semantic markup
- Contact form with fields: name, email, phone (optional), service interest (dropdown), message
- Calendly or Acuity embed/link for direct booking
- `tel:` links on all phone numbers for one-tap mobile calling
- `ProfessionalService` and `LocalBusiness` structured data (JSON-LD) for rich search results
- Proper heading hierarchy (`h1` for business name, `h2` for sections, `h3` for service names)
- Credential logos displayed as optimised images with alt text
- Sticky header with primary CTA ("Get in Touch") visible at all scroll positions
- Google Maps iframe embed for office location (if applicable)

## Success Criteria

| Metric | Target |
|--------|--------|
| Mobile responsive | Works on 375px+ screens |
| Page load | < 3 seconds on 3G |
| Accessibility | WCAG AA compliant |
| SEO ready | Meta tags, semantic HTML, ProfessionalService structured data |
| Build time (with AI) | < 30 minutes |
| Services clear | All offerings visible and described without requiring additional clicks |
| Contact accessible | CTA visible in header at all times; form reachable in 1 click |
| Credentials visible | Professional memberships and certifications visible above the fold or within 1 scroll |
