### hi, I'm Jeba 👋

I build things, break things, fix them, and somehow call it development.

Currently deep in MERN, Next.js, APIs, and system design — turning random 2am ideas into projects that (mostly) work on the first try.

```js
const jeba = {
  role: "full-stack dev intern",
  stack: ["React", "Node", "Next.js", "PostgreSQL", "MongoDB"],
  currentlyLearning: "system design, and why Redis makes everything faster",
  weakness: "adding 'just one more feature' before shipping",
  status: "probably debugging something that worked five minutes ago",
};
```

---

### things I've actually shipped

**[Artist](https://github.com/jeba57)** — a multi-role marketplace architecture (buyer/seller/admin) built on a feature-based, service-repository pattern. Role-based access control (RBAC) via JWT middleware gates every route, a seller onboarding pipeline validates government ID and bank details through an admin-approval workflow, and a webhook-driven fulfillment pipeline handles AWB generation and live shipment tracking end to end. Relational data modeled in PostgreSQL via Prisma, Redis layered in for session/caching performance, containerized with Docker for consistent local + prod parity. Razorpay + COD payment flows. Next.js · PostgreSQL · Prisma · Redis · Docker

**[Veloura](https://veloura-frontend.onrender.com)** — a production-style booking platform with a three-tier role system and an admin-approval gate sitting between "customer requests a slot" and "money actually moves." JWT-based auth, Razorpay payment integration triggered only after approval, transactional email notifications via Resend, and a hero built with Framer Motion that makes people assume it's a paid template. It isn't. MERN stack · Razorpay · Resend · Framer Motion

**[CYRA](https://github.com/jeba57/CYRA)** — a full-stack health platform with a cycle-tracking REST API that auto-computes rolling averages via Prisma upsert logic, an encrypted document store for medical records (Web Crypto, salted hashing, zero plaintext), and an AI-powered check-in layer on the Gemini API. Session-based auth middleware locks down every route — 20-30 real users track actual cycles on it, not test data. Next.js · Prisma · PostgreSQL · Gemini API

---

### stack

Languages: `JavaScript` `TypeScript` `Java` `C++` `SQL`
Frontend: `React` `Next.js` `Tailwind` `Framer Motion` `GSAP`
Backend: `Node.js` `Express` `REST APIs` `JWT` `NextAuth` `Resend`
Data & infra: `MongoDB` `PostgreSQL` `Prisma` `Redis` `Supabase` `Docker`
Shipping it: `Git` `Postman` `Cypress` `Vercel` `Render`

---

<img align="right" src="https://github-readme-stats.vercel.app/api?username=jeba57&show_icons=true&theme=transparent&hide_border=true&hide_title=true" width="380" alt="Jeba's GitHub stats" />

**currently:** shipping a booking platform at Wisdom Tech by day, arguing with Prisma migrations by night.

**next up:** a real-time collaboration engine (Yjs + CRDTs) — because eventually you have to find out how Google Docs actually works.

📫 [jebakhatun57@gmail.com](mailto:jebakhatun57@gmail.com) · [LinkedIn](https://linkedin.com/in/jebakhatun) — I reply faster than most of my builds finish.
