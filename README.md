# KathaSetu · কথাসেতু

**Stories, places and the Gita, told by the people who keep them.**

KathaSetu ("bridge of stories") is a free, live platform that gives traditional storytellers an artist-owned home online, gives sacred places stories with sources, gives regional authors readers, and gives **anyone, anywhere in the world** a verse of the Bhagavad Gita that speaks to what they are going through, in English, Bengali or Hindi. It works on any phone, needs no app, and costs nothing per user.

**I built it end to end, solo, with Claude.**

🔗 **Live:** https://kathasetu.onrender.com/  
🎬 **Demo video:** https://drive.google.com/file/d/1CTIO6DHH0nBENMsNiJuMhd4mB_jITarr/view?usp=sharing  
📄 **Prototype document:** [docs/prototype.pdf](docs/prototype.pdf)  
👤 **Innovator's CV:** [docs/innovator_cv.pdf](docs/innovator_cv.pdf)

> The site runs on a free tier, so the first visit after a quiet spell can take up to a minute to wake up.

![KathaSetu home page](screenshots/01-home.jpg)

| 701 | 46 | 513 | ₹0 |
|:---:|:---:|:---:|:---:|
| Gita verses | life situations the Gita Explorer recognises | automated tests, written with Claude | cost per user, no paid AI |

---

## Built with Claude

I'm a student, building alone. Claude was my engineering partner from the first file to the live launch, working directly in my project folder on my PC across many sessions.

| 1 · I describe | 2 · Claude builds | 3 · Claude tests | 4 · I review |
|---|---|---|---|
| What a feature must do, for whom, and what must never happen | Writes and edits the backend and frontend code in my project folder | Runs the test suite after every change and fixes what breaks | I try it on the live site, push back, and we repeat |

**What Claude built with me:** the FastAPI (Python) backend and React + TypeScript frontend; the Gita Explorer's five-step pipeline; the artist Studio, scroll viewer, QR cards and moderation; sourced Places with forgiving search; the showcase Patachitra film, painted, scored and captioned entirely in code; AES-256-GCM encryption and security hardening; **513 automated tests**; and Docker deployment on free tiers.

> **The lesson:** Claude let one student build, test and ship what would normally take a team. And because Claude did the building, the finished product needs no AI to run, so it can stay free for everyone, forever.

## The problem: living traditions everywhere are losing their context

I saw each of these first in West Bengal, but they exist in every country:

- **Storytellers lose their name and their story.** Around the world, folk artists sell through middlemen and social posts that strip away who made the work and what it means. *In West Bengal:* the Patua scroll painters of Naya, Pingla.
- **Sacred places without trustworthy stories.** Visitors to temples, shrines and heritage sites everywhere meet stories that mix history and legend with no sources. *In West Bengal:* Nistarini Kali Mandir (Ranaghat) and Dakshineswar.
- **Regional-language writers without reach.** Authors who write in local languages rarely get a digital channel. *In West Bengal:* Soumen Mukherjee's Bengali chronicle *Smarane-Barane*.
- **People seeking wisdom get quote lists.** People across the world turn to the Bhagavad Gita in hard moments, before an exam, after a layoff, after a loss, and search gives them generic quotes instead of guidance for their situation.

## The solution: one free bridge, four ways in

### 🪔 Gita Explorer
Describe what you're going through in your own words, in English, Bengali or Hindi. It recognises **46 real-life situations across 9 areas of life** and returns the verses that fit, why they fit, and one small step for today. It runs with **no paid AI**, so each new question costs nothing.

Every question goes through a five-step pipeline:

1. **Direct lookup:** "2.47", "BG 18.66" or "chapter 2 verse 47" opens the verse at once.
2. **Safety first:** words of distress bring the Government of India's **Tele-MANAS helpline (14416)** and emergency number 112 to the top, before any verse.
3. **Understanding the situation:** a router over 46 curated life situations, each with chosen verses and the reason each one fits.
4. **Ranking:** BM25 keyword matching with an optional meaning-based (embedding) layer; poor fits are held back, and an unrelated question gets nothing forced.
5. **Guidance:** a short card covering your moment, how the verse guides you, and one gentle step for today.

| Asked | Recognised as | Verse |
|---|---|---|
| "I am anxious before my exam" | Exam anxiety & fear of results | 2.47 |
| "मेरी नौकरी चली गई" (Hindi: I lost my job) | Startup failure, layoff or business loss | 2.14 |
| "আমার মন খুব অস্থির" (Bengali: my mind is very restless) | Overthinking & a restless, racing mind | 6.26 |
| "I just lost a big match" | Lost a match & blaming yourself | 2.14 |
| "My mother passed away" | Death of a loved one | 2.27 |
| "मुझे बहुत गुस्सा आता है" (Hindi: I get very angry) | Uncontrollable anger | 2.62 |

<p>
  <img src="screenshots/02-gita-explorer-exam-anxiety.jpg" width="49%" alt="Gita Explorer answering exam anxiety with verse 2.47">
  <img src="screenshots/04-gita-verse-2-47.jpg" width="49%" alt="Verse 2.47 in Sanskrit, transliteration and English">
</p>
<p>
  <img src="screenshots/03-gita-explorer-lost-job-bengali.jpg" width="49%" alt="Gita Explorer answering a Bengali question about losing a job">
  <img src="screenshots/05-safety-helpline.jpg" width="49%" alt="Tele-MANAS helpline shown first for distress">
</p>

*It offers reflection, not medical advice.*

### 🌍 Why it can reach the whole world

- **Free at any scale.** No paid AI runs per question, so the ten-millionth person costs the same as the first: nothing. It stays free in every country, including where paid apps are out of reach.
- **Any phone, any connection.** A light web app, nothing to install, no sign-up to read. A link shared on a messaging app is enough.
- **New languages and groups are data, not code.** Adding a language or a group (nurses, farmers, carers, migrants far from home) means writing new situations and phrases; the engine doesn't change.
- **Safety travels with it.** Distress always brings a helpline first. Today that's India's Tele-MANAS (14416) and 112; showing each visitor their own country's helpline is on the roadmap.

### 🎨 Stories
Artists publish scroll paintings (up to 15 panels, with their own recorded voice) or films from a phone in minutes. They **keep ownership** and get a permanent link and printable QR card for every work. Works can be private, shared or public, with collaborators who can view or edit. Supports 8 traditions, from Bengal Patachitra and Kalighat Pata to Madhubani, Phad and Gond.

![The Living Scroll of Bengal, a showcase Patachitra film](screenshots/06-stories-patachitra-film.jpg)

The showcase film *বাংলার পটচিত্র: জীবন্ত পটের কথা* (The Living Scroll of Bengal) was painted, scored and captioned entirely in code for the app.

### 🛕 Places
49 sacred and cultural sites in 16 states. **Every statement is marked as recorded history or living tradition and names its source.** There are 7 heritage trails and 30 traveller questions, and search handles spelling variants, typos and Bengali or Hindi names.

<p>
  <img src="screenshots/08-places.jpg" width="49%" alt="Places directory">
  <img src="screenshots/07-place-nistarini-kali-mandir.jpg" width="49%" alt="Nistarini Kali Mandir, with history and tradition marked separately">
</p>

### 📚 Living Library
Authorised previews of regional books that you turn like a real book, starting with *Smarane-Barane* by Soumen Mukherjee (shown with the author's permission), plus an encrypted request route for new authors.

![Living Library](screenshots/09-living-library.jpg)

**The model fits any culture:** an artist-owned gallery with QR cards, places where history and legend are kept apart with sources, and a library for writers in their own language. Scan a QR code at a stall, temple or festival, or open a link shared from anywhere in the world, and the story opens on the phone.

---

## How it's built

| | |
|---|---|
| **Frontend** | React + TypeScript, mobile-first, nothing to install |
| **Backend** | FastAPI (Python) |
| **Data** | Turso (SQLite in the cloud) |
| **Media** | Private Supabase Storage |
| **Email** | Brevo |
| **Hosting** | One Docker container on Render, all free tiers (₹0); also runs offline on a laptop |

**Privacy by design:** names, emails, contacts and private works are encrypted with AES-256-GCM; passwords are hashed with scrypt; there's CSRF protection, a strict security policy and rate limits; GPS/EXIF data is removed from every photo; and the server refuses to start without its encryption key.

**Quality:** 513 automated tests pass, covering search quality, every API route, encryption, access rules, uploads, moderation and the cloud setup. The system was tested end to end before launch.

**Grows without new code:** a new district is a set of sourced places plus QR boards; a new book is a catalogue entry and page photos; a new user group or language for the Gita Explorer is new situations and phrases.

## Roadmap: from West Bengal to the world

| When | What happens |
|---|---|
| **Done** | Built with Claude, 513 tests passing, live since 1 December 2026; the Gita Explorer already answers anyone in the world in English |
| **Phase 1 · proving ground** | Pilots in West Bengal, where the problem was first seen: the Gita Explorer at a school or college, a sports club and a workplace; the first artists of Naya, Pingla onboarded with consent; first QR boards with permission at Nistarini Kali Mandir |
| **Phase 2 · across India** | Bihar and Jharkhand (11 places and a trail already on the app), then Odisha, Assam and beyond; Bengali and Hindi Gita translations from permitted sources |
| **Phase 3 · the world** | Gita guidance in more of the world's languages; each visitor's own country's helpline; the artist-owned Stories and sourced Places model opened to storytelling communities and heritage sites in any country |

**First-year targets:** 10,000 Gita Explorer users · 50 folk artists and 150 works · 5,000 visitors at 10 QR sites · 10 regional authors. These are pilot targets, not results yet.

## About this repository

This is a **showcase repository**: it holds the project overview, screenshots, the prototype document and the innovator's CV. KathaSetu's source code is kept private for now. To see the product, [try it live](https://kathasetu.onrender.com/).

**Sources and credits:** Gita text in Sanskrit and transliteration from the open gita/gita dataset (Unlicense); English translation by Shri Purohit Swami (1935), public domain in India. *Smarane-Barane* preview pages are shown with the author's permission. Fonts are open-licensed (SIL OFL). Every artwork stays the property of its creator.

## About the builder

**Soumargha Mukherjee**, solo founder and developer, building with Claude. B.Tech CSE student at Haldia Institute of Technology, also pursuing IIT Madras's BS in Data Science and Applications.  
[LinkedIn](https://www.linkedin.com/in/soumargha-mukherjee-97ab76317) · [GitHub](https://github.com/Atma21371)

---

© 2026 Soumargha Mukherjee. All rights reserved. Screenshots, documents and text in this repository may not be reused without permission.
