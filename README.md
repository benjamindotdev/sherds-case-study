# Sherds — Anonymous Job Matching Platform

Recruitment platform that removes gender bias by matching **employers/recruiters** and **candidates** through an algorithm by experience level, skills and other desired criteria.

---

## Product Overview

![Landing Page](assets/landing.png)

---

## My Role

- Senior Developer
- Owned frontend architecture and adding new features
- Built original MVP with Next.js and Convex
- Part of the team migrating the MVP to a scalable, production ready app
- Worked directly with founder on MVP scope and trade-offs

---

## Problem

- There is a gender bias in tech, making it difficult for women candidates to find positions
- Recruiters also struggle to find quality female candidates

---

## Solution

Sherds guarantees fairness by ensuring:

- Gender is not a consideration for the recruiter
- Name, gender, pictures, and other candidate specific fields are hidden from the recruiter until a match is made

---

## Architecture & Technical Decisions

- **Next.js App Router**, SSR-first approach
- Hetzner cloud instance, giving us a PostgreSQL instance, managed by nginx and Prisma
- Containerization through Docker for a shared dev environment

### Key decision
The initial MVP was built with a Convex backend. The second version was rebuilt with astack which guaranteed EU data privacy, using Hetzner, nginx and Prisma.

---

## Constraints & Trade-offs

- MVP timeline and limited resources
- EU data privacy restrictions

---

## Status

- MVP completed and actively evolving
- Core repository is private (startup-owned)
- Code access available on request