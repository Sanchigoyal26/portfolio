# Portfolio Website — Documentation

## 1. My Details
- **Name:** Sanchi Goyal
- **Roll number:** 590027285
- **Batch:** 52
- **Course:** B.Tech, Computer Science — UPES, Dehradun
- **Date:** _(add submission date here)_

## 2. Template / Starting Point
Built from scratch — plain HTML, CSS, and JavaScript, no frameworks or build tools. The only external
dependency is Google Fonts (Fraunces, Inter, JetBrains Mono).

## 3. AI Tools Used
- **Google Flow** — used to generate the looping background video for the hero section.
- **Claude (Anthropic)** — used as a coding assistant to scaffold the HTML/CSS/JS structure, help with
  styling decisions, and debug a video-loading issue when testing locally.

## 4. Prompts Used

**Video generation (Google Flow):**
> A sleek, minimalist, high-gloss liquid ribbon wave slowly undulating across the lower third of a
> pitch-black background. The liquid wave features a vibrant, flowing gradient of metallic colors:
> deep cobalt blue, ultraviolet purple, glowing electric pink, fiery orange, and bright golden yellow.
> The texture is ultra-smooth, resembling liquid silk or fluid metallic chrome with realistic reflections
> and soft highlights. The animation is a gentle, smooth, continuous wave motion. Seamlessly looping
> 5-second video with identical start and end frames, for an infinite, flawless loop. Cinematic lighting,
> 4K resolution.

I generated a few variations of this before settling on the one I used, since I wanted the motion slow
enough that the loop point wouldn't be noticeable.

**Coding prompts (Claude):**
- Asked for a responsive single-page structure in plain HTML/CSS/JS covering a header/nav, hero,
  about, projects, contact, and footer with a download-documentation button, per the assignment brief.
- Asked for a design that didn't look like a generic AI-generated template — specified a dark theme
  with a distinctive color palette and font pairing rather than default styling.
- Once the base structure was in place, I filled in my own bio, skills, coursework, and project details
  directly in the HTML myself.
- Ran into a `net::ERR_UNEXPECTED` console error when the hero video wouldn't play locally — asked
  Claude to help debug it, which turned out to be a known Chrome limitation with playing video over the
  `file://` protocol (fixed by testing through a local server instead).
- Asked for a way to avoid the page looking flat black after the hero section ends — added a blurred,
  darkened still from the same video as an ambient background running through the rest of the page.

## 5. Method / Approach
1. Read through the assignment brief and listed out every required section before starting.
2. Generated the hero background loop in Google Flow (prompt above), picking the take that looped most
   seamlessly.
3. Used Claude to scaffold the initial HTML/CSS/JS layout, then went through it section by section to
   swap in my own content — name, bio, skills (competitive coding, AI/ML), languages (C/C++, Python,
   HTML, CSS, JS), coursework (DSA, OOPS, Operating Systems), and my three projects.
4. Wrote the extended project description for my major project, the Global Alliances & Sanctions
   Visualizer, myself, since I built it last semester and know the pipeline (Pandas → NetworkX →
   Plotly, wrapped in a Tkinter GUI) in detail.
5. Tested the site locally, hit the video playback bug mentioned above, and fixed it.
6. Added my own profile photo and adjusted the video's crop position so the colorful part of the loop
   stayed visible instead of being cropped out by the hero section's height.
7. Pushed everything to a public GitHub repository and enabled GitHub Pages under Settings → Pages.
8. Checked the live link on both desktop and phone to confirm responsiveness before submitting.

## 6. Live Link + GitHub Repo
- **Live site:** _(add your GitHub Pages URL here)_
- **GitHub repo (portfolio):** https://github.com/Sanchigoyal26
- **GitHub repo (Global Alliances & Sanctions Visualizer):** _(add repo link here)_

