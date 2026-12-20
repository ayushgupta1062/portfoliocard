# Ayush Gupta · Software Engineer

A single-file developer badge with project examples and a downloadable contact card that works offline.

**Live demo: [https://portfoliocard-blue.vercel.app/](https://portfoliocard-blue.vercel.app/)** &nbsp; <a href="https://portfoliocard-blue.vercel.app/"><kbd>🟢 Live</kbd></a>

## Preview

<table>
  <tr>
    <td width="50%" align="center" valign="middle">
      <img src="docs/screenshot-dark.png" width="380" alt="Ayush Gupta’s dark charcoal profile badge with an orange contact button">
    </td>
    <td width="50%" align="center" valign="middle">
      <img src="docs/screenshot-light.png" width="380" alt="Ayush Gupta’s cream profile badge with a black contact button">
    </td>
  </tr>
  <tr>
    <td align="center"><strong>Dark mode</strong></td>
    <td align="center"><strong>Light mode</strong></td>
  </tr>
</table>

Built for the AveFold Software Engineer practical assignment using OpenAI Codex

## About me

I’m a full-stack Software Engineer (SDE-1) building AI-powered products end to end, from backend APIs to polished React.js interfaces. I specialize in Java and Spring Boot for REST APIs with JWT authentication, and I also work with JPA/Hibernate, Node.js, MySQL, PostgreSQL, and MongoDB.

I’ve built a chatbot using the Groq API, and at Ethara AI I build Python tools for LLM evaluation and work on AI agents, LLM training (SFT and RLHF), prompt engineering, and red-teaming. My B.Tech in Computer Science and Engineering (AI/ML) at AKTU Lucknow (2022–2026) gave me a strong foundation in machine learning.

I’ve delivered 3+ production web applications and am comfortable writing clean, testable code in Agile teams using Docker, Git, and CI.

**Contact** · [GitHub](https://github.com/ayushgupta1062) · [LinkedIn](https://linkedin.com/in/ayush-gupta-851612295) · [ayush.gupta1062@gmail.com](mailto:ayush.gupta1062@gmail.com)

## Experience

### Software Engineer · Ethara AI
May 2026–Present

- Built Python tools for Trinity, an internal framework that creates and checks challenging evaluation tasks for AI models.
- Added automated tests and code checks to continuous integration and ran each task in an isolated Docker container.
- Created LLM training data, ranked model responses for RLHF, and wrote prompts and red-teaming tests.

### Full Stack Developer Intern · ScalerHouse
December 2025–April 2026

- Delivered production web apps for Kyonkat Groomers and Pragyan Public School. I integrated OTP login and Razorpay payments for Kyonkat Groomers.
- Built reusable components, fixed 10+ cross-browser bugs, and reduced page load time by 25%.

## Selected projects

**Trinity** uses three AI agents to write, review, and track challenging evaluation tasks. The framework uses Python, Docker, and Git, with SHA-256 hashing, signed commits, and Git hooks.

**SalonIQ** is a salon CRM with five modules for appointments, staff, clients, billing, and analytics. It sends WhatsApp confirmations through Twilio and uses the Groq API for its LLM chatbot. The stack includes React.js, Node.js, PostgreSQL, Prisma, and JWT authentication with three user roles.

## Tech skills

| Area | Skills |
| --- | --- |
| Backend | Java, Spring Boot, REST APIs, JWT, JPA/Hibernate, Node.js |
| AI/LLM | LLM training, SFT, RLHF, prompt engineering, AI agents, LLM evaluation |
| Frontend | React.js, Next.js, HTML5, CSS3 |
| Databases | MySQL, PostgreSQL, MongoDB, Supabase |
| Tools/DevOps | Git, GitHub, Docker, Postman, Swagger, Linux |
| Fundamentals | DSA, OOP, DBMS, System Design, Agile/Scrum |

## Features

- Hover over, focus, or tap any of the three skill chips to see a project example.
- Follow the system theme or choose light or dark mode. The choice syncs across tabs when local storage is available.
- Copy the email address or download a vCard 3.0 with the bio, location, email, and profile links.
- Select **See how it's built** to flip the badge and inspect five engineering decisions and live browser diagnostics. Only the visible face takes keyboard focus.
- Reduced motion disables the entrance, tilt, and pulse and replaces rotation with a crossfade. The card also supports forced colors, printing, and a static view without JavaScript.

## Security notes

- The page uses system fonts, inline SVG, CSS, and one script. It loads no external resources and uses no analytics, cookies, or trackers.
- The meta Content Security Policy (CSP) allows only the script matching its SHA-256 hash. It blocks scripted network requests, form submissions, and changes to the base URL.
- The script renders text with `textContent`, validates email and profile destinations, and opens external links with `rel="noopener noreferrer"`.
- The browser creates the vCard locally, escapes field values, folds long lines, and revokes the temporary Blob URL after 30 seconds.
- `vercel.json` enables clean URLs and sets response headers for all routes. The header CSP adds `frame-ancestors 'none'` to prevent framing. Other headers disable MIME sniffing, limit referrer information, and deny camera, microphone, and geolocation access.

## How to run locally

Double-click `index.html` in a modern browser. No dependencies, server, or build step are required. The same file can be served from the repository root as a static site.

## Testing performed

Headless Chrome 159 passed all 20 combinations of five viewport sizes, light and dark themes, and standard and reduced motion.

| Viewport | Bio lines | Result |
| --- | ---: | --- |
| 320 × 568 | 3 | Passed |
| 375 × 812 | 2 | Passed |
| 768 × 1024 | 2 | Passed |
| 1366 × 768 | 2 | Passed |
| 1920 × 1080 | 2 | Passed |

Each run checked theme persistence after reload, keyboard navigation, focus isolation on both faces, email copy feedback, and the contents of the downloaded vCard. The bio fit without clipping, and neither desktop size required scrolling. No horizontal overflow, external requests, console errors, or CSP violations appeared.

Clipboard writes and permission failures were simulated. The Vercel configuration was checked locally. Production response headers and physical iOS Safari were not tested.

## How to edit

1. Update the profile values in `CONFIG` near the top of the inline script. The card and vCard `NOTE` both use `CONFIG.bio`.
2. Keep the static HTML fallback and the description, Open Graph, and Twitter tags in sync for visitors without JavaScript and link previews.
3. After any script change, run the following command from the project folder to update the CSP hash. Only this maintenance command requires Node.js.

```powershell
node -e "const fs=require('node:fs'),s=fs.readFileSync('index.html','utf8'),js=s.match(/<script>([\s\S]*?)<\/script>/)[1].replace(/\r\n?/g,'\n'),h='sha256-'+require('node:crypto').createHash('sha256').update(js).digest('base64');fs.writeFileSync('index.html',s.replace(/sha256-[^']+/,h));console.log(h)"
```

Reload the page and verify that the controls work without CSP errors.
