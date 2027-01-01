# Oleksandr Pashynskyi

Software developer in Brooklyn, New York. I build full-stack Python and React applications, media pipelines, and infrastructure defined in code.

B.Tech in Computer Systems, New York City College of Technology (CUNY), completed December 2026. IT Support Specialist at Citadel NY Inc. Open to software roles in New York City or remote.

**[oleksandrpashynskyi.com](https://oleksandrpashynskyi.com)**

## Audiogram Studio

[![Audiogram Studio: the transcript, a 9:16 video preview and the Look tab](https://oleksandrpashynskyi.com/media/audiogram/studio-look-tab.webp)](https://oleksandrpashynskyi.com/audiogram)

One voice recording in, captioned 9:16 and 16:9 videos out: word-timed captions, matched images, title cards and mastered audio. I built its web API, render engine, captioning workflow, thumbnail lab, agent CLI and MCP server. My City Tech capstone project. April 2026 to present.

Python, Flask, WebSockets, React, TypeScript, Tailwind CSS, faster-whisper on CUDA, FFmpeg, Docker.

- **Renders about 8x faster.** I profiled a CPU-bound frame compositor that starved the GPU encoder, rewrote it in NumPy with parallel frame production, and cut render time from 13x to 1.6x real time, with output verified byte-identical.
- **Bad takes removed automatically.** GPU speech recognition finds the reader's spoken "Again" marker and trims the failed take.
- **An MCP server** exposes engine and posting API tools, with automated tests, so AI assistants can edit transcripts, select images and generate titles.
- **Runs in Docker.** Packaged with Docker Compose behind an Nginx sign-in reverse proxy, with persistent volumes and Uptime Kuma health checks; I verified backup restore and CPU-only export on a Chromebook.
- **Checked before it ships.** pytest and Vitest suites, ruff and mypy, across 890+ commits on master.

The code is private. The **[showcase repository](https://github.com/oleksandrpashynskyi/audiogram-studio-showcase)** has the architecture, screenshots and selected code with tests.

## Multi-Agent AI Video Pipeline

Designed a 4-agent video pipeline on Grok Bot: editing and rendering through the Audiogram CLI, clip cutting, QA and deduplication, and review and posting. It is governed by 40+ written rules and structured handoffs. A single poster acts only after explicit direct approval, and pre-post duplicate checks, cut and caption QA, and post-publish cover checks run before and after publishing. Configured to publish through the Zernio API, Buffer, BulkPublish, the X API and browser uploads, across TikTok, Instagram, YouTube, X, Facebook and Snapchat. December 2026 to present.

## Homelab Private Cloud

Deployed and operate Linux VMs on Proxmox VE across 2 repurposed laptops, a main server and a separate backup server. Terraform and Ansible rebuild a test server end to end with one command in 6 min 16 s. Private remote access through Tailscale with no port forwarding, internal HTTPS through Traefik, secrets encrypted in Git with SOPS and age, and Proxmox Backup Server with nightly backups and delete protection. It runs Dockerized self-hosted apps, including Audiogram and VoiceAfi. December 2026 to present.

## Work

- **IT Support Specialist, Citadel NY Inc.** (June 2025 to now). Traced recurring Chromebook reimaging failures to missing encoding parameters and worked with Lenovo engineering on the fix. Part of a 12-person team processing 500+ client devices a week on average.
- **AI Code Evaluator (Contract), Outlier AI** (March to December 2024). Evaluated AI-generated Java, Python, C# and SQL coding tasks and kept a 97% quality rating; promoted to reviewer of peers' evaluations.

## Tools

- **Languages:** Python, TypeScript, JavaScript, Java, SQL
- **Frameworks and libraries:** Flask, React, Vite, Tailwind CSS, Zustand, Zod, NumPy, SciPy, OpenCV, Pillow, faster-whisper
- **Infrastructure:** Proxmox VE, Terraform, Ansible, Docker, Docker Compose, Nginx, Traefik, Tailscale, SOPS/age, AdGuard Home, Proxmox Backup Server
- **Tools and testing:** Git, GitHub, FFmpeg, CUDA, REST APIs, WebSockets, pytest, Vitest, React Testing Library, ruff, mypy
- **AI:** AI coding assistants (Claude Code, OpenAI Codex, ChatGPT, Antigravity), MCP servers, LLM evaluation

## Also

- **[leetcode-solutions](https://github.com/oleksandrpashynskyi/leetcode-solutions)**: documented Java and Python solutions, each with an explanation and its complexity.
