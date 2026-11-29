# Sivaji Gadidala Portfolio

Responsive portfolio for Rust backend, AI infrastructure, blockchain, and full-stack engineering roles.

## Live site

https://sivajisj2.github.io/portfolio-sj/

## Run locally

```sh
npm install
npm run dev
```

## Contact and scheduling

The enquiry form uses FormSubmit's documented HTML POST endpoint, named fields, a spam honeypot, a table email template, and a thank-you redirect. On first use, FormSubmit sends an activation email to the portfolio inbox; confirm it before expecting subsequent submissions to arrive. Meeting bookings open the public Sivaji Scheduler app, which displays available time slots.


## Latest project

**GroupTrip Planner Pro** is a tool-agnostic agent skill for group travel planning. It models preferences and constraints, produces explainable destination rankings, validates budgets and itinerary overlaps, and labels evidence before a plan is approved. It uses host-agent research tools without embedding API credentials.

- Repository: https://github.com/sivajisj2/agentic-trip-planner
- Agensi listing: https://www.agensi.io/skills/grouptrip-planner-pro

## Open-source contributions

- **Merged:** [vLLM Router #581](https://github.com/vllm-project/router/pull/581) — authenticated health checks for trusted prefill/decode workers while protecting arbitrary gateway registrations from receiving shared credentials.
- **Open:** [Hyperlane #10103](https://github.com/hyperlane-xyz/hyperlane-monorepo/pull/10103) — removal of stale provider SDK exports with regression coverage for declared package entry points.

## Projects

Project cards link to repositories under `sivajisj2`. Project READMEs document implementation details and prototype limits.

## Deployment

A GitHub Actions workflow builds the Vite application and publishes `dist/` to GitHub Pages on pushes to `main`.
