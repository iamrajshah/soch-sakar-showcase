<div align="center">

# Soch Sakar · सोच साकार

**A little curiosity. A clear explanation.**

An idea-to-explainer video application: research, review, generate and share.

![Founder pilot](https://img.shields.io/badge/status-founder%20pilot-87513c)
![Next.js](https://img.shields.io/badge/Next.js-16-222222)
![React](https://img.shields.io/badge/React-19-39738c)
![Remotion](https://img.shields.io/badge/video-Remotion-39738c)

[![Watch the narrated product overview](assets/overview.png)](demo/soch-sakar-overview.mp4)

[Watch / download the short overview](demo/soch-sakar-overview.mp4)

</div>

## What it does

Start with an educational idea. Soch Sakar researches the topic and proposes an angle, script and scene visuals. Review and edit the plan before generating Hindi narration, captions and supported motion graphics. Review the finished file, then download or explicitly approve it for a connected Instagram account.

The four-step workflow keeps the creator in control:

| Idea | Plan | Review | Share |
|---|---|---|---|
| Save a topic, preferences and references | Research, edit scenes/captions and request revisions | Approve the plan; generate and review the actual output | Approve the exact video, caption and account; publish or schedule |

![Scene planning illustration](assets/plan.png)

## Built so far

- Email-link sign-in, profile setup and owner-isolated saved projects with cursor pagination.
- Daylight Modern interface with English, Hindi, Marathi and Gujarati app languages, separate from narration preferences.
- Automatic source retrieval and AI-assisted planning/review; editable scripts, captions, terminology and supported visual recipes.
- Indian female/male Hindi narration, measured speech timing, Remotion motion graphics and private MP4 preview/download.
- Durable generation jobs with bounded retries, cancellation, worker leases and safe stale-approval recovery.
- Instagram connection, caption/hashtag preview, exact-file sharing approval, scheduling and publication history.
- Usage reservations/accounting, project deletion/write fences and capped onboarding implementation.

![Review illustration](assets/review.png)

## Architecture

![System architecture](assets/architecture.svg)

| Layer | Implementation |
|---|---|
| Web | Next.js static export, React, TypeScript and responsive CSS modules |
| Identity and transactional data | Supabase Auth, PostgreSQL, RLS and scoped RPCs |
| API / private artifacts | Cloudflare Workers, private R2 and scheduled dispatch |
| Planning and research | Gemini and Tavily through a private operator-run planner |
| Narration and video | Kokoro, measured PCM timings, Remotion and FFmpeg on private local compute |
| Distribution | Meta/Instagram account authorization and approved-video publishing |

Postgres coordinates ownership, revisions, quota, jobs and publication state. R2 stores versioned plans/references/media. A private tunnel connects only the planner and image validator. The render worker makes authenticated outbound calls; it does not receive database service credentials or Instagram tokens.

## Decisions that matter

**Review before cost and sharing.** Plan approval freezes the generation input. Final-video approval binds the actual MP4 digest. Changing content does not silently approve new output.

**Recover uncertainty safely.** A lost provider response is reconciled using the same saved container rather than blindly creating another post. Interrupted saves retain their command identity, while stale edits and obsolete approvals receive explicit recovery guidance.

**Keep the pilot honest.** Hosting the web app does not host the renderer. Hindi narration is verified; supported scene recipes do not promise arbitrary photorealistic video. Automatic research is a review aid, not a guarantee of factual correctness.

## Current status and boundaries

As of **1 December 2026**, the founder has accepted the implemented pilot through F09.1 and its reported bug/review fixes. Live account connection and specifically authorized publishing/scheduling have prior independent evidence. This public overview is **not** a recording or proof of a new public post.

Public registration remains closed. Processing still needs operator-run local services. Daily autonomous creation, hosted rendering and monetization are deferred; broader public-release/device/recovery checks remain separate gates. No paid infrastructure was activated for this showcase. Free-provider allowances may change.

## About the video and images

The approximately 50-second overview uses the selected SS brand, Hindi female synthetic narration and English explanatory text. Every application panel shown is a **synthetic illustration**, not a captured authenticated screen. The solar animation demonstrates a supported educational-motion style. It is a product introduction, not a rendering benchmark or an end-to-end acceptance receipt.

No personal account handles, customer media, credentials, private endpoints or operational resource IDs are included. The application source, detailed implementation handbook, migrations and review ledgers remain in a private repository. See [asset provenance](ASSET-PROVENANCE.md).

## Ownership

Created by Rajesh Shah. The working product name is **Soch Sakar / सोच साकार**; trademark clearance is not complete. This repository is a public portfolio/showcase, not an open-source application release. No application source license or permission to reuse the product branding is granted here. Third-party components retain their own licenses.
