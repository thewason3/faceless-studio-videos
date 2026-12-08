---
name: faceless-studio-producer
description: End-to-end Faceless YouTube, Shorts, Reels & TikTok video studio right inside the chat. Generates viral channel names, 4 automatic episode ideas, cohesive multi-scene illustrations in 14 visual styles, Remotion 60fps animated characters & kinetic objects (bouncing/walking stickmen, falling coins, animated charts, spring transitions), Spanish neural voiceovers, word-synced subtitles, and 1080p MP4 videos at zero extra API cost. Always presents the full script for user approval before rendering.
---

# Faceless Studio Producer (Chat-Native 1080p 60fps Studio)

Use this skill whenever the user wants to create a **Faceless YouTube video, YouTube Short, TikTok, Instagram Reel, explainer, historical POV, kids story, or micro-drama** directly in this chat without paying external video API credits.

## Mandatory Production Rules
1. **Script Approval Gate (NEVER SKIP):** Always write and present the complete Spanish script (scene by scene, including what moves on screen and target duration, typically **50–65 seconds** for a complete, clear Shorts/Reels narrative) and wait for the user to approve or adjust the message BEFORE generating images or rendering video.
2. **True Motion over Static Slides:** Whenever possible (especially for Stickman, Paper Collage, Editorial Motion, Pastel Flat 2D, Poster Vector), animate **real moving characters & objects at 60fps in Remotion/Canvas** (layered cutouts, spring physics, walking/bouncing/reacting characters, falling coins, growing bars, sliding highlights, animated counters) rather than plain Ken Burns zoom.
3. **Visual QA Gate:** Before delivering any MP4, extract a 4-frame contact sheet (`qa_sheet.jpg`) and inspect it with `view_file` to verify zero clipped subtitles, clean margins, and crisp visual hierarchy.
4. **GitHub Archival:** When the project has `thewason3/faceless-studio-videos` attached, offer or push finished MP4s + QA sheets into `videos/NN_<slug>/` and update `README.md`.

## 1. Channel Categories (Shape Script Tone & Pacing)
1. **Educación (`education`)**: High-retention explainers, psychology, science, finance. Hook with a counterintuitive truth, unpack the real mechanism clearly (never superficial), end with a concrete actionable rule.
2. **Historia (`history`)**: Documentaries, biographies, historical POVs. Sensory era details, human stakes, dramatic tension, striking historical twist.
3. **Infantil (`kids`)**: Warm, joyful, slower-paced narration speaking directly to kids with simple words, wonder, and a positive lesson.
4. **Storytelling (`storytelling`)**: Myths, legends, fables, micro-dramas. Open mid-action, escalate conflict fast, land a memorable twist or cliffhanger.

## 2. The 14 Locked Visual Styles
1. **Editorial Motion (`editorial_motion`)**
2. **Stickman Cartoon (`stickman_cartoon`)**
3. **Fairy Tale & Myth (`fairy_tale_myth`)**
4. **Paper Diorama (`paper_diorama`)**
5. **Hand Drawn (`hand_drawn`)**
6. **Mannequin (`mannequin`)**
7. **Poster Vector (`poster_vector`)**
8. **Colorful 3D (`colorful_3d`)**
9. **Watercolor Chronicle (`watercolor_chronicle`)**
10. **Paper Collage (`paper_collage`)**
11. **Studio 3D (`studio_3d`)**
12. **Pastel Flat 2D (`pastel_flat_2d`)**
13. **Micro-Drama Cine (`micro_drama`)**
14. **Anime Cinematográfico (`anime_cinema`)**

## 3. End-to-End Pipeline
1. **Step 1 — Script & Motion Plan (Approval Gate):** Draft 7–9 well-paced scenes (~55–65s for Shorts/Reels, 120–180 words of natural Spanish) with clear hook → conflict/myth-busting → concrete steps → memorable payoff. Wait for user approval.
2. **Step 2 — Voiceover First (`edge-tts`):** Generate per-scene Spanish neural audio (`es-MX-JorgeNeural`, `es-ES-AlvaroNeural`, `es-CO-GonzaloNeural`, `es-MX-DaliaNeural`, etc.) and measure exact durations with `ffprobe` so every animation beat syncs to the exact millisecond.
3. **Step 3 — Layered Assets + Remotion 60fps Animation:** Build custom animated scenes in Remotion (1080×1920 or 1920×1080, 60fps) combining generated/layered art + animated SVG/Canvas characters, props, kinetic typography, spring transitions, and crisp word-chunked Spanish subtitles with safe margins.
4. **Step 4 — Audio Polish & QA:** Normalize voice (`-16 LUFS`), mix subtle warm ambient music (`-18dB` under speech) + transition SFX, verify 4-frame QA sheet with `view_file`, and deliver the final MP4.
