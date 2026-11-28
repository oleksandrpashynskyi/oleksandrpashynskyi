# Oleksandr Pashynskyi

Software developer in Brooklyn, New York. I built the studio that turns one voice into
finished video.

Finishing a B.Tech in Computer Systems at City Tech (CUNY), December 2026. Available now
for full-time software roles in New York City or remote.

**[oleksandrpashynskyi.com](https://oleksandrpashynskyi.com)** ·
[Résumé (PDF)](https://oleksandrpashynskyi.com/Oleksandr_Pashynskyi_Resume.pdf) ·
[LinkedIn](https://www.linkedin.com/in/oleksandr-pashynskyi-930119358/) ·
business.al3x@gmail.com

## Audiogram Studio

[![Audiogram Studio: the transcript, a 9:16 video preview and the Look tab](https://oleksandrpashynskyi.com/media/audiogram/studio-look-tab.webp)](https://oleksandrpashynskyi.com/audiogram)

One voice recording in, finished captioned videos out: word-timed captions, pictures,
title cards and mastered sound, in 9:16 and 16:9. Python, Flask, React, TypeScript,
faster-whisper, FFmpeg, Docker.

I use it for my own channels: 50+ videos published to YouTube, TikTok and Instagram,
with 15,000+ organic views.

- **Renders about 8x faster.** I profiled a CPU-bound frame compositor that starved the
  GPU encoder, rewrote it in NumPy with parallel frames, and cut renders from 13x to
  1.6x real time, held byte-identical to the original by tests on random inputs.
- **A stumble cut by voice.** Speech recognition finds the reader's spoken "Again" and
  cuts the failed take, which replaced manual editing in CapCut.
- **An MCP server** lets an AI assistant fix transcripts, choose images and write titles
  through the app's API.
- **2,800+ Python tests and 960+ front-end tests**, ruff and strict mypy, golden-frame
  fingerprints for the renderer, and 41 written decision records. Every change,
  including AI-written code, passes them before it ships.

The app's code is private. The **[showcase repository](https://github.com/oleksandrpashynskyi/audiogram-studio-showcase)**
has its architecture and code samples with their tests, and
**[one reading, start to finish](https://oleksandrpashynskyi.com/audiogram)** follows a
real video through it, from the recording to the finished files.

## Work

- **IT Support Specialist, Citadel NY Inc.** (June 2025 to now). Traced recurring
  Chromebook reimaging failures to missing encoding parameters and worked with Lenovo
  engineering on the fix. Part of a 12-person team that processes 500+ client devices a
  week.
- **AI Code Evaluator, Outlier AI** (March to December 2024). Reviewed AI-generated
  Java, Python, C# and SQL with a 97% quality rating; promoted to reviewing peers'
  evaluations.

## Tools

- **Languages:** Python, TypeScript, JavaScript, Java, SQL
- **Frameworks and libraries:** Flask, React, Vite, Tailwind CSS, NumPy, OpenCV, faster-whisper
- **Testing and quality:** pytest, Vitest, React Testing Library, ruff, mypy
- **Tools and platforms:** Git, Docker, FFmpeg, CUDA, REST APIs, WebSockets
- **AI-assisted development:** Claude Code, OpenAI Codex, MCP servers, multi-agent workflows, AI code review

## Also

- **[leetcode-solutions](https://github.com/oleksandrpashynskyi/leetcode-solutions)**:
  documented Java and Python solutions, each with an explanation and its complexity.
