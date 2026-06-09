# System Design Deep Dive

A comprehensive collection of system design documents covering architecture, tech stacks, and scalability patterns for major internet-scale systems.

## Contents

| # | System | File | Key Topics |
|---|--------|------|------------|
| 1 | **Netflix** | [01-Netflix.md](01-Netflix.md) | CDN (Open Connect), adaptive bitrate streaming, transcoding pipeline, recommendation engine, Chaos Engineering |
| 2 | **Google Maps** | [02-Google-Maps.md](02-Google-Maps.md) | Map tiling (S2 geometry), Contraction Hierarchies routing, real-time traffic, Street View, Places search |
| 3 | **WhatsApp** | [03-WhatsApp.md](03-WhatsApp.md) | Erlang/BEAM concurrency, Signal Protocol E2E encryption, WebSocket management, multi-device architecture |
| 4 | **TinyURL** | [04-TinyURL.md](04-TinyURL.md) | Base62/MD5 encoding, distributed key generation, caching cascade, analytics pipeline, rate limiting |

## What's Inside Each Document

Each file covers:
- **Requirements** — functional and non-functional
- **High-Level Architecture** — Mermaid diagrams showing system components and data flow
- **Deep Dive Components** — detailed explanations of each subsystem
- **Tech Stack** — all technologies used (backends, databases, infrastructure, ML)
- **Scaling to Billions** — how each system handles massive traffic (caching, sharding, async processing, auto-scaling)
- **Database Design** — entity relationships and schema decisions
- **Key APIs** — request/response formats
- **Key Trade-offs** — design decisions and their implications
- **Interesting Facts** — real-world numbers and trivia

## How to Use

Browse the `.md` files directly on GitHub — all diagrams use **Mermaid** syntax, which renders natively. For local viewing, use any Markdown editor with Mermaid support (VS Code with the Markdown Preview Mermaid Support extension).

## Purpose

These documents serve as a reference for system design interview preparation and as a knowledge base of architectural patterns used by major tech companies. Each system is analyzed from first principles: requirements → architecture → implementation → trade-offs → scaling.
