# Amazing Website Playbook (AntiGravity + Cursor) — P.A.G.E.S Framework

Source video: “How I vibecode Beautiful $10,000 AI Websites (AntiGravity)” :contentReference[oaicite:0]{index=0}

---

## 0) What “amazing” means (the 5 non-negotiables)
Your site should deliver these 5 outcomes (everything you build supports them):  
1) **Gorgeous design**  
2) **A hero animation** that stops scrolling  
3) **Conversion structure** (clear CTA path)  
4) **Compelling copy** (one message, repeated)  
5) **Easy deployment + management** :contentReference[oaicite:1]{index=1}

---

## 1) The P.A.G.E.S framework (your build order)
Use this exact order so you don’t design “pretty but pointless”.

### P — Purpose (Destination)
**Goal:** One clear purpose for the page (sell, book call, join list, start trial, etc.).  
If the purpose isn’t clear, the site is like a “blank shop.” :contentReference[oaicite:2]{index=2}

**If you’re selling a service:** build a landing page flow with:
- Hook + value prop
- Social proof / testimonials
- Clear CTA
- Optional email follow-up sequence :contentReference[oaicite:3]{index=3}

**Deliverable for this step:** a 1-sentence purpose + primary CTA.

**Copy/paste prompt (Cursor/AntiGravity):**
> You are my conversion strategist.  
> Business: [YOUR BUSINESS]  
> Offer: [OFFER]  
> Audience: [AUDIENCE]  
> Price/CTA: [BOOK A CALL / BUY / START TRIAL]  
> Create:  
> 1) One-sentence page purpose (single promise)  
> 2) Primary CTA + secondary CTA  
> 3) The ideal visitor journey in 5 steps (first scroll → conversion)

---

### A — Animation (Hero that “earns” attention)
**Goal:** A hero section that grabs attention instantly. The video highlights two hero approaches:  
- **Interactive animation-led**
- **Text-led hero** (still strong, but simpler) :contentReference[oaicite:4]{index=4}

The core technique shown: create **start + end hero frames**, then turn them into a short cinematic animation. The speaker emphasizes spending serious time on these hero frames because they “represent the product.” :contentReference[oaicite:5]{index=5}

#### A1) Build your inspiration + mood board fast
Browse strong brand identities to define your vibe and create a mood board. :contentReference[oaicite:6]{index=6}

**Prompt:**
> Give me 3 distinct art directions for a website hero for: [BRAND].  
> Each direction must include: mood, color palette, typography vibe, lighting style, texture/materials, and 3 reference keywords for image generation.

#### A2) Generate hero start/end frames
The flow shown uses tools like Google Whisk/Midjourney for the images, then Google Flow to animate between them. :contentReference[oaicite:7]{index=7}

**Hero Frame Prompt Template (paste into your image tool):**
- **Start frame:** “The clean ‘brand promise’ moment”
- **End frame:** “The cinematic ‘reveal’ moment (ingredients/inner workings/transformation)”

> Create a cinematic hero image for [BRAND] that communicates [PROMISE].  
> Style: [STYLE NOTES].  
> Composition: center subject, bold negative space for headline, premium product lighting, shallow depth-of-field.  
> Must feel like: [3 FEELING WORDS].  
> Include room for text overlay.

> Create the end-frame hero image showing the “inside story” of [PRODUCT/OFFER] — visualize [INGREDIENTS/PROCESS/TRANSFORMATION] in a beautiful, premium, cinematic way.  
> Same style continuity as start frame.

#### A3) Animate start → end
Upload both frames into your video tool and prompt a smooth transition. Quality settings matter. :contentReference[oaicite:8]{index=8}

**Animation Prompt:**
> Animate from start frame to end frame with a smooth, premium, cinematic transition.  
> Keep brand consistency.  
> Add subtle motion: drifting particles, soft parallax, gentle camera push-in.  
> No chaotic movement.  
> Duration: 3–6 seconds.

#### A4) Convert the animation to web-ready assets
The workflow shown converts video → frames (webp/jpg) using ezgif, then organizes those assets into the AntiGravity project. :contentReference[oaicite:9]{index=9}

**Checklist:**
- Download the chosen animation in best quality :contentReference[oaicite:10]{index=10}
- Convert video → webp → jpg frames (zip) :contentReference[oaicite:11]{index=11}
- Put assets in: `/public/hero/frames/` (or similar)
- Keep frame count reasonable (performance)

---

### G — Great Copy (one message, repeated)
Two key takeaways from the video:
- Don’t overwhelm users with multiple instructions—**one clear message** guides action. :contentReference[oaicite:12]{index=12}  
- Write benefits (“sell the benefits”), not just features. :contentReference[oaicite:13]{index=13}

**High-converting structure to generate:**
1) Hero headline (single promise)
2) Subhead (who it’s for + why now)
3) 3 benefit bullets
4) Proof block (logos, numbers, testimonials)
5) Feature/steps section (how it works)
6) CTA section + FAQ
7) Final CTA at bottom :contentReference[oaicite:14]{index=14}

**Copy/paste prompt (Cursor/AntiGravity):**
> You are my direct-response copywriter.  
> Brand: [BRAND]  
> Audience: [AUDIENCE]  
> Core promise: [ONE PROMISE]  
> Write website copy for a single-page landing site with this rule: ONE message throughout.  
> Output:  
> - 10 hero headline options (punchy, premium)  
> - 5 subhead options  
> - 3 benefit bullets (benefit-first)  
> - 2 CTA phrases (avoid “Buy now”; use “Unlock your first X”-style language) :contentReference[oaicite:15]{index=15}  
> - A testimonial section template (3 testimonials)  
> - FAQ (6 questions)  
> Tone: [TONE]  
> Reading level: clear, skimmable, mobile-first

---

### E — Elevate (UI “sniping”)
The video calls this “UI sniping”: identify *better* UI components and swap them into your build. :contentReference[oaicite:16]{index=16}  
Examples shown include pulling from component libraries like Magic UI and other UI galleries. :contentReference[oaicite:17]{index=17}

**Your rule:** If a section feels “template,” replace one element with something premium:
- CTA button style
- Headline text effect
- Testimonial cards
- Sticky nav / scroll indicator
- Pricing toggles, etc.

**Copy/paste prompt:**
> You are my UI director.  
> Page sections: [LIST YOUR SECTIONS]  
> Suggest 5 “UI snipes” that will make this feel $10k premium.  
> For each snipe, give:  
> - what component to upgrade  
> - the exact visual behavior (hover, animation, microinteraction)  
> - what library to use (Magic UI / 21st / etc.)  
> - implementation notes for Next.js + Tailwind

---

### S — Ship (deploy fast + iterate)
The video’s deploy path: **GitHub → Vercel → domain**. :contentReference[oaicite:18]{index=18}

**Ship checklist:**
- Push to GitHub repo :contentReference[oaicite:19]{index=19}
- Import project in Vercel (auto-detects Next.js in many cases) :contentReference[oaicite:20]{index=20}
- Deploy → test mobile → iterate quickly :contentReference[oaicite:21]{index=21}
- Add custom domain when ready :contentReference[oaicite:22]{index=22}

**Copy/paste prompt:**
> Act as my release engineer.  
> Project: Next.js + Tailwind landing page.  
> Give me:  
> 1) A pre-deploy checklist (perf + SEO + mobile)  
> 2) The exact GitHub + Vercel deployment steps  
> 3) A post-deploy QA checklist (5 minutes)  
> 4) A “first iteration plan” based on conversion (what to A/B first)

---

## 2) Competitive research (the shortcut to “it looks expensive”)
The video’s build starts with competitor research inside AntiGravity to extract positioning + branding patterns, then uses them for inspiration (not copying). :contentReference[oaicite:23]{index=23}

It also mentions using Firecrawl via MCP for broader web research inside the workflow. :contentReference[oaicite:24]{index=24}

**Copy/paste prompt (research mode):**
> Research 10 competitors for: [NICHE].  
> For each, extract:  
> - positioning statement  
> - headline style + CTA language  
> - color palette + typography vibe  
> - hero layout patterns  
> - proof patterns (testimonials, numbers, logos)  
> - what feels “premium” about them  
> Then summarize:  
> - 5 patterns to emulate  
> - 5 gaps we can exploit to differentiate  
> - 3 brand directions we can own

---

## 3) Cursor / AntiGravity implementation blueprint (Next.js + Tailwind)
Use this as your “build spec” so the agent can generate code cleanly.

### Folder plan
- `/app` (or `/pages`)  
- `/components/sections/*` (Hero, Proof, Features, CTA, FAQ, Footer)  
- `/components/ui/*` (buttons, cards, badges)  
- `/public/hero/frames/*` (your animation frames)

### Page sections (recommended order)
1) Hero (animated)
2) Proof strip (logos / numbers)
3) Benefits (3 bullets)
4) How it works (3 steps)
5) Testimonials
6) FAQ
7) Final CTA + footer

### Non-negotiable behaviors
- Mobile-first typography and spacing
- Sticky CTA on mobile (optional)
- Fast loading hero (lazy-load frames / reduce count)
- Clear CTA repeated 3–5 times across the page

**Copy/paste prompt (build the site):**
> Build a premium, cinematic single-page website using Next.js (App Router) + Tailwind.  
> Requirements:  
> - Sections: Hero(animated), Proof, Benefits, HowItWorks, Testimonials, FAQ, FinalCTA, Footer  
> - Hero uses a frame-by-frame animation from /public/hero/frames (provide a performant implementation)  
> - Add subtle scroll-based motion (but keep it smooth and lightweight)  
> - Strong typography scale and spacing, mobile-first  
> - Include dummy content placeholders I can edit  
> Output: complete code files + brief setup steps to run locally and deploy on Vercel.

---

## 4) Quick quality checklist (use before you ship)
- **Does the first screen communicate ONE promise in <5 seconds?** :contentReference[oaicite:25]{index=25}  
- **Is the hero visually “scroll-stopping” (animation or strong text-led)?** :contentReference[oaicite:26]{index=26}  
- **Do you have testimonials + a clear CTA at the bottom?** :contentReference[oaicite:27]{index=27}  
- **Is copy benefit-first (not feature-first)?** :contentReference[oaicite:28]{index=28}  
- **Did you “snipe” at least 3 UI upgrades to avoid template vibes?** :contentReference[oaicite:29]{index=29}  
- **Can you deploy/update in minutes via GitHub → Vercel?** :contentReference[oaicite:30]{index=30}

---

## 5) What to do next (repeatable system)
1) Pick a niche + offer  
2) Run competitor research (extract patterns + gaps) :contentReference[oaicite:31]{index=31}  
3) Lock purpose + single promise :contentReference[oaicite:32]{index=32}  
4) Build hero frames → animate → web assets :contentReference[oaicite:33]{index=33}  
5) Generate copy (one message) :contentReference[oaicite:34]{index=34}  
6) Build sections in Cursor/AntiGravity (Next.js + Tailwind)  
7) UI snipe upgrades :contentReference[oaicite:35]{index=35}  
8) Ship to Vercel + iterate :contentReference[oaicite:36]{index=36}
