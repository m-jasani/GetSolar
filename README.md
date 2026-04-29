# ☀️ Get Solar — Frontend Web Application

### Production-grade solar energy company website built with Next.js 15 & React 19

**Live at:** `https://getsolar.cloud` &nbsp;|&nbsp; **Industry:** Renewable Energy — Australian Market &nbsp;|&nbsp; **Role:** Frontend Developer

<br/>
<img width="600"  alt="Image" src="https://github.com/user-attachments/assets/0f959637-dfcc-41ab-914d-022dc2420656" />
<img width="488" height="806" alt="Image" src="https://github.com/user-attachments/assets/4add2d04-541e-47de-9c14-bea65e334595" />
<img width="475" height="743" alt="Image" src="https://github.com/user-attachments/assets/b5327067-162c-4be4-8fa1-02d9fabeb191" />

<br/>

> ⚠️ **Note:** This repository contains no source code as this is a proprietary client project.
> This README documents my frontend architecture, technical decisions, and implementation details
> to demonstrate my work to potential employers and collaborators.

</div>

---

## 📋 Table of Contents

- [Project Overview](#-project-overview)
- [Tech Stack](#-tech-stack)
- [Architecture](#-architecture)
- [Key Pages & Features](#-key-pages--features)
- [Standout Technical Features](#-standout-technical-features)
- [Component Architecture](#-component-architecture)
- [API Integration Layer](#-api-integration-layer)
- [Firebase OTP Authentication](#-firebase-otp-authentication)
- [Solar Savings Calculator](#-solar-savings-calculator-custom-built)
- [Animations & UX](#-animations--ux)
- [Best Practices Applied](#-best-practices-applied)
- [Project Structure](#-project-structure)
- [Skills Demonstrated](#-skills-demonstrated)

---

## 🌍 Project Overview

**Get Solar** is a full-scale digital presence for a solar energy company operating in the **Australian market**. I was responsible for building the entire **public-facing frontend** from scratch — a multi-page Next.js application that serves as the company's primary customer acquisition platform.

### What the website does:

| Feature | Description |
|---|---|
| 🛍️ Product Catalog | Browse solar panels, inverters, and battery products |
| 📋 Quote System | Lead capture with Firebase phone OTP verification |
| 🧮 Savings Estimator | Custom calculator — estimates annual solar savings by city |
| 📍 Location Pages | Service area coverage across Australian states |
| 📚 Resource Hub | Educational guides, datasheets, installation steps |
| 💰 Finance Partners | Lending partners and financing options |
| 🔧 Services | Residential, commercial & industrial solutions |
| ⭐ Testimonials | Customer reviews carousel |
| 📊 Trust Signals | CEC & NETCC certification badges |

---

## 🛠 Tech Stack

### Core
| Technology | Version | Purpose |
|---|---|---|
| **Next.js** | 15.1.6 | React framework — Pages Router, SSR, Image optimization, Head management |
| **React** | 19.0.0 | Latest React with functional components + hooks |
| **Tailwind CSS** | 3.4.1 | Utility-first styling with custom brand colors & font extension |
| **PostCSS** | 8 | CSS processing pipeline |

### Data & Forms
| Library | Version | Purpose |
|---|---|---|
| **Axios** | 1.8.1 | HTTP client — centralized instance with dynamic URL detection |
| **Formik** | 2.4.6 | Form state, validation, touched/error tracking |
| **Yup** | 1.6.1 | Schema-based validation (email, phone regex, file validation) |
| **he** | 1.2.0 | HTML entity decoder for safe rich-text rendering |

### Authentication
| Library | Version | Purpose |
|---|---|---|
| **Firebase** | 11.3.1 | Phone OTP auth, invisible reCAPTCHA via `signInWithPhoneNumber` |

### UI & Animations
| Library | Version | Purpose |
|---|---|---|
| **AOS** | 2.3.4 | Animate On Scroll — fade-up/down with passive listener |
| **react-slick** | 0.30.3 | Image + testimonial carousels with responsive breakpoints |
| **slick-carousel** | 1.8.1 | CSS/JS for react-slick |
| **react-countup** | 6.5.3 | Animated stats counter (0 → target) |
| **react-intersection-observer** | 9.15.1 | Viewport detection to trigger counter animation |
| **react-icons** | 5.4.0 | 30+ icons from rx, fa6, io5, hi, md, fi, bs, gi, ai, lia |
| **react-toastify** | 11.0.5 | Non-blocking toast notifications |

### Next.js Built-ins
`next/head` · `next/link` · `next/image` · `next/router` · `next/font`

---

## 🏗 Architecture

The frontend follows a **clean component-based architecture** where each page section is isolated as its own component:

```
_app.js (Global Wrapper)
    ├── <Top />              ← Fixed navigation (renders on ALL pages)
    ├── <Component />        ← Active page content
    ├── <ToTopButton />      ← Global floating button
    ├── <WhatsAppButton />   ← Global WhatsApp CTA
    └── <Footer />           ← Global footer

index.js (Homepage Assembler)
    ├── <HomeOffer />        ← Hero offers carousel
    ├── <Counter />          ← Animated statistics
    ├── <HomeServices />     ← Services section
    ├── <HomeBenefits />     ← Benefits + finance
    ├── <HomeProduct />      ← Products grid
    ├── <WhyChooseGetSolar />← Trust section
    ├── <HappyCustomer />    ← Testimonials slider
    └── <HomeContactUs />    ← Final CTA
```

> **Design principle:** The homepage is NOT a monolithic file. Each section is independently developed, maintained, and reusable across other pages.

---

## 📄 Key Pages & Features

### 🏠 Homepage
Composed of **8 individual section components**, each independently fetching its own API data. Includes per-page SEO metadata via `next/head`.

### 🛒 Products Page (`/products`)
- Brand logo carousel (auto-play, responsive)
- Product category grid with dynamic data
- Session-based auto-popup for Get-Quote modal
- `useRouter` navigation to dynamic product detail pages

### 👥 About Us Page (`/about-us`)
- Company history as a **custom horizontal timeline**
  - `index` state tracks position
  - `nextSlide()` / `prevSlide()` custom navigation functions
  - Displays 5 items at a time
- Team member carousel (react-slick)
- Star rating display with IoStar icons
- `he.decode()` on all rich text fields

### 📞 Contact Us Page (`/contact-us`)
- Full Firebase Phone OTP verification flow
- 6-digit OTP input with **auto-focus between boxes** (useRef array)
- Social media links (Facebook, YouTube, Instagram, Google, LinkedIn, App Store)
- react-toastify for feedback

### 📍 Locations Page (`/locations`)
- Cities organized per Australian state: **Victoria, NSW, South Australia, Queensland**
- AOS entrance animations on city cards

### 📚 Resources Hub (`/resources`)
- Educational guide cards with domain-specific icons
- Accordion/expandable sections (FiChevronUp/Down)
- Links to: WiFi setup, solar panel guide, inverter guide, battery guide

### 📊 Educational Guides
Dedicated pages for: Choosing solar panels, inverters, batteries, WiFi inverter setup — each with FAQ sections and rich content.

---

## ⭐ Standout Technical Features

### 1. 🔐 Firebase Phone OTP — Two Touchpoints

Both **Get-Quote** and **Contact Us** verify mobile numbers before submitting. The flow:

```
Step 1: Invisible reCAPTCHA setup
        new RecaptchaVerifier(auth, "recaptcha-container", { size: "invisible" })

Step 2: Send OTP
        signInWithPhoneNumber(auth, "+61" + phone, appVerifier)
        .then(confirmationResult => setConfirmationResult(confirmationResult))

Step 3: 6-digit input (individual ref-controlled boxes with auto-focus)
        confirmationResult.confirm(otp.join(""))

Step 4: Submit lead to backend API only after OTP verified
        api.post('/quotation/add', formData)
```

### 2. 🧮 Custom Solar Savings Calculator

A fully custom-built estimator with **real Australian city solar data** — no third-party calculator library used:

```javascript
// City peak sun hours dataset (10 Australian cities)
const cityData = [
  { city: "Melbourne", output: 3.6 },
  { city: "Adelaide", output: 4.2 },
  { city: "Sydney", output: 3.9 },
  // ...
];

// Calculation algorithm
dailySolarOutput = selectedCityOutput × systemSize
dailySavingConsumption = dailyConsumption × electricityPrice
dailyExportSolarEnergy = dailySolarOutput - dailyConsumption
earningExportSolarEnergy = dailyExportSolarEnergy × feedinTariff
avgTotalDailySaving = dailySavingConsumption + earningExportSolarEnergy
annualSavings = avgTotalDailySaving × 365
```

Results displayed in 5 beautifully designed cards with react-icons (HiLightningBolt, HiCurrencyDollar, HiTrendingUp, HiSun, HiChartBar).

### 3. 📊 Viewport-Triggered Animated Counter

Stats section only animates when the user actually scrolls to it:

```javascript
// react-countup + react-intersection-observer
const { ref, inView } = useInView({ threshold: 0.5, triggerOnce: true });

// Counter starts ONLY when 50% of section is visible
// triggerOnce: true → never replays (professional UX)

// Data cleaning before animation:
parseFloat(data.kw_system.replace(/,/g, ""))
// "5,000" → 5000 → CountUp animates 0 → 5000
```

### 4. 🧠 Session-Based Smart Lead Popup

```javascript
useEffect(() => {
  const popUpOpened = sessionStorage.getItem("isGetQuoteOpened");
  if (!popUpOpened) {
    setIsGetQuoteOpen(true);
    sessionStorage.setItem("isGetQuoteOpened", true);
  }
}, []);
```

The Get-Quote modal auto-opens **once per browser session**. Won't re-trigger on navigation between pages. Maximizes lead capture without irritating users.

### 5. 🔄 OTP Resend Timer

```javascript
// 60-second countdown via setInterval in useEffect
// Cleanup: clearInterval on unmount → no memory leaks
// After 0: shows "Resend OTP" link → calls signInWithPhoneNumber again
```

### 6. 📱 Floating Action Buttons (Stacked)

Both global buttons properly spaced so they never overlap:
- **WhatsApp** (`bottom-8`) — opens with pre-filled message via `wa.me` deep link
- **Scroll to Top** (`bottom-24`) — `window.scrollTo({ top: 0, behavior: 'smooth' })`
  - Only appears after scrolling 100px (useEffect scroll listener with cleanup)

---

## 🧩 Component Architecture

### Reusable Components

| Component | Props | Purpose |
|---|---|---|
| `<SolarSection />` | `title, subtitle, description, description2` | Page hero banner — used on 10+ pages |
| `<Get-Quote />` | `isGetQuoteOpen, setIsGetQuoteOpen` | Lead capture modal with OTP |
| `<Solar-Saving-Estimator />` | `isOpen, onClose` | Calculator modal |
| `<Counter />` | — | Animated stats (IntersectionObserver) |
| `<HappyCustomer />` | — | Testimonials slider (reused on About Us) |
| `<ToTopButton />` | — | Global floating button |
| `<WhatsAppButton />` | — | Global WhatsApp CTA |

### Config-Driven Navigation

Navigation links are defined as a **data array**, not hardcoded JSX:

```javascript
const newAnimationLInk = [
  { href: "/", label: "Home" },
  { href: "/products", label: "Products" },
  { href: "/services", label: "Services" },
  { href: "/finance-partners", label: "Finance" },
  { href: "/locations", label: "Location" },
  { href: "/resources", label: "Resources" },
  { href: "/about-us", label: "About Us" },
];
// Rendered with .map() — adding a nav item = 1 line of code
```

---

## 🔌 API Integration Layer

### Centralized Axios Instance (`src/utils/api.js`)

```javascript
// SSR-safe dynamic URL detection
const isLocalhost = typeof window !== 'undefined'
  && window.location.protocol === "http:";

export const API_URL = isLocalhost
  ? "http://localhost:2200"          // Development
  : "https://solar-node.azziptech.com"; // Production

const api = axios.create({ baseURL: API_URL });
```

**Why this matters:**
- ✅ **Zero .env setup** — automatically detects dev vs production
- ✅ **SSR-safe** — `typeof window` guard prevents server-side crashes
- ✅ **Single source of truth** — all 25+ pages use the same configured instance
- ✅ **API_URL exported** — used for constructing media file URLs inline: `src={${API_URL}/benefit/${img}}`

### Data Fetching Pattern

Consistent async pattern across all 25+ pages:

```javascript
useEffect(() => { fetchData(); }, []);

const fetchData = async () => {
  const res = await api.get('/endpoint');
  setData(res?.data?.data);  // Optional chaining — safe from API shape changes
};
```

### Public API Endpoints Used

```
GET /benefitP/          → Benefits section
GET /service_sectionP/  → Services section
GET /producttitleP/     → Product titles/categories
GET /contactusP/        → Contact info + social links
GET /counterP/          → Statistics (KW, projects, savings, experience)
GET /categoryP/cwp      → Product categories with products
GET /brandP/pwb         → Brands with products
GET /aboutP/            → About us content
GET /projectP/          → Projects
GET /offersection/      → Hero offer images
```

---

## 🔥 Firebase OTP Authentication

### Setup (`src/utils/firebase.js`)

```javascript
import { initializeApp } from "firebase/app";
import { getAuth } from "firebase/auth";

const app = initializeApp(firebaseConfig);
export const auth = getAuth(app);
```

### Invisible reCAPTCHA (no CAPTCHA puzzle for users)

```javascript
window.recaptchaVerifier = new RecaptchaVerifier(
  auth,
  "recaptcha-container",
  { size: "invisible" }  // User never sees a CAPTCHA
);
window.recaptchaVerifier.render();
```

### 6-Digit OTP Input UX

```javascript
const otpRefs = useRef([]);  // Array of 6 refs

// Auto-focus next box on each digit entry
// Backspace moves focus to previous box
// Paste handling for copying OTP from SMS
```

---

## 🧮 Solar Savings Calculator (Custom Built)

### User Inputs
- City (10 Australian cities)
- System Size (kW)
- Daily Consumption (kWh)
- Feed-in Tariff (c/kWh)
- Electricity Price (c/kWh)

### Algorithm
```
Daily Solar Output   = City Peak Sun Hours × System Size (kW)
Self-Consumption $   = Daily Consumption × Electricity Price
Export Energy (kWh)  = Daily Solar Output − Daily Consumption
Feed-in Earnings $   = Export Energy × Feed-in Tariff
Total Daily Saving   = Self-Consumption $ + Feed-in Earnings $
Annual Savings       = Total Daily Saving × 365
```

### UX Features
- Modal with scroll lock (`document.body.classList.add("overflow-hidden")`)
- Real-time result display — no page reload
- Custom validation without Formik (simpler, appropriate for this form)
- Nested "Get Quote" CTA inside calculator results

---

## 🎬 Animations & UX

### AOS (Animate On Scroll) — Used Across All Pages

```javascript
useEffect(() => {
  AOS.init({ duration: 800, once: true });

  const handleAOSRefresh = () => AOS.refresh();

  // passive: true → browser perf optimization (no scroll jank)
  window.addEventListener('scroll', handleAOSRefresh, { passive: true });

  // Cleanup → no memory leaks
  return () => window.removeEventListener('scroll', handleAOSRefresh);
}, []);
```

### HTML Attributes Applied in JSX
```jsx
<div data-aos="fade-up">     // Fades up from below
<div data-aos="fade-down">   // Fades down from above
```

### React-Slick Carousels

```javascript
// Responsive carousel config
const settings = {
  dots: true,
  infinite: true,
  autoplay: true,
  responsive: [
    { breakpoint: 768, settings: { slidesToShow: 1 } },
    { breakpoint: 1024, settings: { slidesToShow: 2 } }
  ]
};
```

---

## ✅ Best Practices Applied

### Memory Leak Prevention
Every `useEffect` with event listeners has a cleanup:
```javascript
return () => {
  window.removeEventListener('scroll', handleAOSRefresh);
  clearInterval(timer);
};
```

### SSR-Safe Code
```javascript
// Guards before accessing browser globals
if (typeof window !== 'undefined') {
  // safe to access window, localStorage, etc.
}
```

### Optional Chaining for API Safety
```javascript
// Won't crash if API response shape changes
res?.data?.data?.field
item?.title || ""
```

### HTML Entity Decoding
```javascript
// All CMS-sourced content decoded before render
he.decode(item.title || "")   // "Solar &amp; Energy" → "Solar & Energy"
```

### Scroll Lock on Modals
```javascript
useEffect(() => {
  if (isOpen) document.body.classList.add("overflow-hidden");
  else document.body.classList.remove("overflow-hidden");
  return () => document.body.classList.remove("overflow-hidden");
}, [isOpen]);
```

### Accessibility
- `aria-label` on all floating buttons
- Semantic HTML elements: `<nav>`, `<footer>`, `<section>`
- Descriptive `alt` text on all images
- `tel:` protocol links for phone numbers

### Brand Consistency
```javascript
// Custom font registered in tailwind.config.mjs
fontFamily: { Rajdhani: ["Rajdhani", "sans-serif"] }

// Brand colors applied consistently
Primary Blue:  #0052B4   → buttons, backgrounds
Dark Blue:     #004AAC   → navigation bar
Accent Green:  #36BA6F   → labels, decorative elements
```

---

## 📁 Project Structure

```
Solar_Front/
├── public/
│   └── assets/img/
│       ├── logo.png, noBgColor.png, noBgWhite.png
│       ├── netcc-logo.png          ← CEC trust badge
│       └── cec_square.webp         ← Certification badge
├── src/
│   ├── pages/
│   │   ├── _app.js                 ← Global wrapper + floating buttons
│   │   ├── _document.js            ← Custom HTML head
│   │   ├── index.js                ← Homepage assembler
│   │   ├── about-us.js
│   │   ├── products.js
│   │   ├── productDetail.js
│   │   ├── services.js
│   │   ├── contact-us.js
│   │   ├── locations.js
│   │   ├── resources.js
│   │   ├── finance-partners.js
│   │   ├── projects.js
│   │   ├── solution.js
│   │   ├── city.js
│   │   ├── offer-detail.js
│   │   ├── solar-datasheet.js
│   │   ├── inverter-datasheet.js
│   │   ├── battery-datasheet.js
│   │   ├── step-guide.js
│   │   ├── choosing-the-right-solar-panel.js
│   │   ├── choosing-the-right-inverter.js
│   │   ├── choosing-the-right-battery.js
│   │   ├── connect-Inverter-to-wifi.js
│   │   ├── terms-and-condition.js
│   │   └── Components/
│   │       ├── Top.js               ← Fixed navigation (primary)
│   │       ├── Header.js            ← Alternative header variant
│   │       ├── Footer.js            ← Site footer
│   │       ├── SolarSection.js      ← Reusable page banner
│   │       ├── Solar-Saving-Estimator.js ← Calculator modal
│   │       ├── Get-Quote.js         ← OTP lead capture modal
│   │       ├── Counter.js           ← Animated stats
│   │       ├── Home-Offer.js        ← Hero carousel
│   │       ├── Home-Services.js     ← Services section
│   │       ├── Home-Benefits.js     ← Benefits + floating cards
│   │       ├── Home-Product.js      ← Products grid
│   │       ├── Home-Contactus.js    ← Contact CTA
│   │       ├── Happy-Customer.js    ← Testimonials
│   │       ├── ToTopButton.js       ← Scroll to top
│   │       └── WhatsAppButton.js    ← WhatsApp float
│   ├── styles/
│   │   └── globals.css
│   └── utils/
│       ├── api.js                   ← Axios + dynamic URL
│       ├── firebase.js              ← Auth init
│       └── ResendOTP.js             ← OTP timer component
├── tailwind.config.mjs              ← Custom Rajdhani font + brand colors
├── next.config.mjs
├── postcss.config.mjs
└── eslint.config.mjs
```

---

## 💼 Skills Demonstrated

<table>
<tr>
<td><strong>Next.js 15</strong></td>
<td>Pages Router, _app.js, _document.js, Head, Link, Image, useRouter, SSR-safe code</td>
</tr>
<tr>
<td><strong>React 19</strong></td>
<td>useState, useEffect, useRef, useCallback, functional components, hooks patterns</td>
</tr>
<tr>
<td><strong>Tailwind CSS</strong></td>
<td>Responsive design, custom theme extension (font + colors), utility-first patterns</td>
</tr>
<tr>
<td><strong>Axios</strong></td>
<td>Centralized instance, dynamic base URL, optional chaining, consistent data patterns</td>
</tr>
<tr>
<td><strong>Formik + Yup</strong></td>
<td>Form state, schema validation, touched/error handling, custom validators</td>
</tr>
<tr>
<td><strong>Firebase Auth</strong></td>
<td>Phone OTP, signInWithPhoneNumber, invisible reCAPTCHA, confirmationResult</td>
</tr>
<tr>
<td><strong>AOS</strong></td>
<td>Scroll animations, passive listeners, proper setup + cleanup in useEffect</td>
</tr>
<tr>
<td><strong>react-slick</strong></td>
<td>Carousels with responsive breakpoint configuration</td>
</tr>
<tr>
<td><strong>react-countup</strong></td>
<td>Animated counters triggered by IntersectionObserver (viewport detection)</td>
</tr>
<tr>
<td><strong>react-icons</strong></td>
<td>Multi-library icon usage (10+ icon sets)</td>
</tr>
<tr>
<td><strong>react-toastify</strong></td>
<td>Non-blocking notification system</td>
</tr>
<tr>
<td><strong>Component Design</strong></td>
<td>DRY principle, reusable components, config-driven rendering, prop-based customization</td>
</tr>
<tr>
<td><strong>Performance</strong></td>
<td>Passive scroll listeners, memory leak prevention, lazy loading, triggerOnce animations</td>
</tr>
<tr>
<td><strong>Security</strong></td>
<td>HTML entity decoding (he), SSR-safe guards, sessionStorage for state management</td>
</tr>
<tr>
<td><strong>Accessibility</strong></td>
<td>aria-labels, semantic HTML, tel: links, descriptive alt text</td>
</tr>
<tr>
<td><strong>Business Logic</strong></td>
<td>Custom solar savings calculator, OTP lead verification, session-based popup</td>
</tr>
</table>

---

## 🚀 What I Built

As the **sole frontend developer** on this project, I:

- ✅ Built **25+ pages** from scratch using Next.js 15 & React 19
- ✅ Developed a **custom solar savings calculator** with Australian city data
- ✅ Implemented **Firebase phone OTP** verification at two lead capture touchpoints
- ✅ Created **15+ reusable components** following DRY and single-responsibility principles
- ✅ Integrated **10+ third-party libraries** with proper patterns and cleanup
- ✅ Built a **session-aware auto-popup** system for lead generation
- ✅ Designed all **responsive layouts** from mobile to desktop (Tailwind CSS)
- ✅ Implemented **SEO metadata** on all pages via next/head
- ✅ Added **trust signals** (CEC/NETCC certification badges) for the solar industry
- ✅ Created **AOS scroll animations** across all sections with correct performance patterns
- ✅ Built both **global floating buttons** (WhatsApp + Scroll-to-top) with proper stacking

---

<div align="center">

### 📬 Connect With Me

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com)
[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:your@email.com)

<br/>

*Built with ❤️ using Next.js 15, React 19, Tailwind CSS, and Firebase*

</div>
