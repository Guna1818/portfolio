# Creative Portfolio Website — Build Prompt for Gunaseelan P

Paste this into Claude Code, v0, Cursor, Bolt, or similar. It merges a bold, editorial "creative studio" aesthetic (big type, generous whitespace, bento-style grids, playful micro-interactions) with a clean tech/cloud portfolio.

---

Build a modern, responsive one-page portfolio website with a **creative-agency aesthetic**: oversized bold typography, generous whitespace, a bento-grid layout for sections, subtle cursor-aware hover effects, and smooth scroll-triggered reveal animations. Use HTML, CSS, and vanilla JavaScript (or React/Next.js if the tool defaults to it — component-based is fine).

## Visual Direction
- **Layout style:** Editorial/creative-studio feel — think large hero name treatment, asymmetric bento grid for skills/projects/achievements, lots of negative space, not a boxy "template" look.
- **Palette:** Dark background (near-black, e.g. `#0A0A0A`) with off-white text (`#F5F5F0`) and a single vivid accent (electric blue `#3B82F6` or teal `#14E0C0`) used sparingly for highlights, underlines, buttons, and hover states.
- **Typography:** Pair a bold, oversized display sans (e.g. "Space Grotesk", "General Sans", or "Neue Montreal"-style) for headings/name with a clean readable sans (e.g. "Inter" or "IBM Plex Sans") for body copy. Name in hero should be huge — dominate the viewport.
- **Photo/avatar:** Circular or softly-masked profile photo in the hero or About section (placeholder image tag with alt text "Gunaseelan P" — I'll swap in my own photo). Add a subtle grayscale-to-color hover effect or a thin accent-colored ring around it.
- **Motion:**
  - Fade/slide-up reveals on scroll for each section (staggered for grid items).
  - Cursor-following spotlight or magnetic-button hover effect on CTA buttons and project cards.
  - Animated accent underline on nav links on hover.
  - Optional: subtle marquee/ticker strip of skills or tech stack scrolling horizontally.
- **Responsive:** Single column on mobile, bento grid collapses gracefully, hamburger nav.
- **No external image dependencies** except the profile photo placeholder — use inline SVG or Lucide icons via CDN for socials/skills.

## Personal Info
- Name: Gunaseelan P
- Title: Cloud Computing Engineer | AWS Certified Cloud Practitioner
- Location: Bengaluru, Karnataka, India
- Email: psguna2003@gmail.com
- Phone: +91-8531909125
- LinkedIn: linkedin.com/in/guna1818
- GitHub: github.com/Guna1818

## Sections

### 1. Hero
- Oversized name treatment ("Gunaseelan P" as the dominant visual element, could be split across two lines or layered behind the profile photo).
- Title + tagline: "Building secure, scalable cloud infrastructure with 99.9% uptime."
- CTA buttons: "View Projects" (scroll to projects) and "Download Resume" — style as pill buttons with magnetic hover.
- Social icons (LinkedIn, GitHub, Email) — small, bottom corner or beside name.
- Profile photo placeholder, subtly masked (circle or soft blob shape), positioned to balance the big type.

### 2. About / Summary
AWS Cloud Practitioner Essential certified Computer Science graduate with hands-on experience in cloud-based automation, technical documentation, performance optimization, and production support. Skilled in Git, CI/CD, Docker, TCP/IP, HTTP, DNS, troubleshooting, monitoring, and administration. Passionate about supporting reliable systems and secure, scalable cloud solutions.
- Display as a large, readable pull-quote-style paragraph, not a cramped block.

### 3. Experience (timeline layout)
**Cloud Computing Intern** — Confidential (Remote / Bengaluru) — Jan 2024 – Dec 2025
- Designed and deployed AWS infrastructure using EC2, S3, IAM, and VPC, ensuring 99.9% availability and SLA compliance.
- Hardened cloud security via Security Groups, MFA enforcement, and tightened VPC configs, reducing attack surface by 25%.
- Authored technical documentation, incident response runbooks, and operational checklists.
- Established disaster recovery procedures and monitoring practices aligned with AWS frameworks.
- Worked with Git, CI/CD, and Docker to support deployment workflows.
- Evaluated SaaS/IaaS/PaaS models in cross-functional discussions.
- Use a vertical timeline with an accent-colored line/dot marker, animating in as the user scrolls.

### 4. Projects (bento-style card grid, 2 cards)
**Serverless Text-to-Speech API**
- Stack: AWS Lambda, API Gateway, S3, Amazon Polly, IAM
- Architected a serverless REST API with sub-2-second latency audio synthesis.
- Implemented 20+ language support; reduced Lambda cold-start time by 40%.
- Cut S3 storage costs by 30% using lifecycle rules; served audio via pre-signed URLs.
- Applied IAM least-privilege roles; passed security review with zero findings.
- GitHub link placeholder (`github.com/Guna1818`) + "View Code" button.

**Static Website Hosting with CDN**
- Stack: Amazon S3, CloudFront, ACM, IAM
- Hosted a production portfolio site on S3 with CloudFront CDN, sub-50ms global latency.
- Enforced HTTPS-only access via custom SSL/TLS certificate through ACM.
- GitHub link placeholder + "View Code" button.
- Cards should have a hover-lift effect with an accent-colored glow/border, and tech-stack pills at the bottom of each card.

### 5. Skills (grouped bento cells or pill/badge tags)
- **Cloud:** AWS, Serverless, EC2, S3, IAM, VPC, CloudFormation, CloudWatch, Route 53, CloudFront, DynamoDB, Auto Scaling
- **DevOps:** Terraform, Git, GitHub Actions, CI/CD, Docker, AWS CLI, Bash Scripting
- **Networking:** TCP/IP, HTTP, DNS, Computer Networks
- **Programming:** Python, Linux, MySQL
- Optional: horizontal marquee strip of skill icons/names scrolling continuously.

### 6. Achievements (stat highlights — large numbers with labels, bento grid)
- 99.9% uptime delivered
- Sub-150ms API response time
- 30% S3 storage cost reduction
- 25% reduction in cloud attack surface
- 30% reduction in MTTR (mean time to recovery)
- Numbers should be huge (display font), counting-up animation on scroll into view.

### 7. Education
**B.E. — Computer Science & Engineering**, Anna University, Tamil Nadu — Aug 2021 – May 2025
- CGPA: 7.4/10
- Coursework: Cloud Computing, AWS, Computer Networks, Database Systems, Operating Systems, Software Engineering

### 8. Certifications
- AWS Certified Cloud Practitioner Essential
- Python Programming — Coursera and GUVI

### 9. Contact / Footer
- Bold "Let's Connect" heading, oversized like the hero name.
- mailto: CTA button with magnetic hover effect.
- Email, phone, LinkedIn, GitHub as clickable icon links.
- Footer: copyright + small "Built with ❤️" line.

## Technical requirements
- Sticky nav bar (transparent, becomes solid/blurred on scroll) with smooth-scroll links to each section.
- Scroll-triggered fade/slide-up animations (Intersection Observer or CSS `@scroll-timeline`/JS fallback).
- Bento-grid CSS layout (CSS Grid with varied cell spans) for Skills and Achievements sections.
- Fully responsive: single column on mobile, bento grid stacks, nav collapses into hamburger.
- Lightweight — no heavy frameworks required unless the tool defaults to React.

---

**Note:** Replace GitHub project link placeholders with actual repo URLs, and swap the hero/about profile photo placeholder with my real photo before publishing.
