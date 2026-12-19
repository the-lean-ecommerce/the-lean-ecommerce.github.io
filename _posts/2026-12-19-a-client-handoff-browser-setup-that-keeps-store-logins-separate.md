---
layout: post
title: "A Client Handoff Browser Setup That Keeps Store Logins Separate"
description: "Set up a client handoff browser workspace with isolated store logins, review panes, and a clear release checklist."
date: 2026-12-19 21:31:27 +0000
categories: [ecommerce]
tags: [shopify, client-handoff, browser-workflow, developer-tools, melon]
canonical_url: ""
image: "/assets/img/posts/2026-12-19-a-client-handoff-browser-setup-that-keeps-store-logins-separate/cover-b348a833c3d7.webp"
---

A client handoff browser setup should separate the client store account from your personal account, while keeping the preview, implementation evidence, and release notes in one reviewable place. I use a project-scoped workspace for that job: the boundary is the point, not an elaborate tab taxonomy.

That matters when a quick final check turns into a login swap, a theme preview, a production admin tab, and a pull request review all open at once. The error I am trying to prevent is ordinary but expensive: making a change in the wrong store, or handing off a browser state nobody else can reconstruct.

[Melon](https://melon.surf/) is useful here because its documented **Spaces** group tabs with a project folder, tools, and separate site data. Its [project README](https://github.com/ybouane/melon#melon) says each Space keeps its own cookies, logins, and site data. That is a practical boundary for client work; it is not a substitute for least-privilege staff accounts, Shopify permissions, or a proper deployment process.

![Separate personal and client browser session containers](/assets/img/posts/2026-12-19-a-client-handoff-browser-setup-that-keeps-store-logins-separate/image-01-a318bb1ad3dc.webp)

## Start with two boundaries, not twenty tabs

I make the browser layout answer two questions before I open a client URL:

1. **Which identity is allowed in this pane?** Personal, agency, or this specific client.
2. **What kind of evidence belongs here?** Live storefront, admin, preview, code, or handoff note.

For a client store, create one Space tied to the project folder. Open the production storefront and the client admin only after confirming that the Space is the client one. Keep your own stores and personal shopping in another Space. The benefit is not merely tidiness: project-scoped cookies make an accidental account crossover less likely.

Melon's README also documents tool tabs for a terminal, editor, files, Git, agents, notes, search, and capture in the same project context. Pick only the tools that make the handoff easier to audit. If the work is a theme adjustment, I usually need a local preview, one source diff, and one note with the release decision—not every possible tool.

| Pane | What belongs there | What does not |
| --- | --- | --- |
| Storefront | Production URL and an incognito-style customer check | Theme editor and personal account tabs |
| Preview | Theme preview or local development URL | The production admin action that changes data |
| Implementation | PR, diff, terminal, or editor | A vague screenshot with no source context |
| Handoff note | Scope, test path, rollback owner, URLs | Credentials or a copied customer record |

This is the same idea behind my [launch workspace arrangement](https://the-lean-ecommerce.github.io/2026/12/18/ecommerce-launch-workspace-keep-preview-admin-code-and-agents-together/): put the evidence you need next to the decision, not in an unrelated window.

## Make the client Space boringly explicit

The naming convention I reach for is `client-store — release name`. Add a visual color or icon that differs from your personal Space. It sounds cosmetic, but a conspicuous boundary is useful when you are moving quickly between a store preview and an admin action.

Then add only these starting tabs:

- the public storefront home page;
- the exact product, collection, or template affected;
- the approved preview URL or local development server;
- the pull request or commit comparison;
- a single Markdown note called `handoff.md`.

Melon supports split and resizable panes, and its layouts are saved according to the project documentation. Put preview and diff side by side for a visual change; put the handoff note under them only if you will update it during review. For a broader walkthrough of keeping a preview near an agent's changes, see [how to review AI agent changes next to a local preview](https://how-to.the-lean-ecommerce.com/2026/12/12/how-to-review-ai-agent-changes-next-to-a-local-preview/).

![Ecommerce handoff review checklist](/assets/img/posts/2026-12-19-a-client-handoff-browser-setup-that-keeps-store-logins-separate/image-02-2516c2869e2f.webp)

## Use a release card instead of a memory test

A handoff needs a small, inspectable record. This is the template I would put in `handoff.md`:

```md
# Client release card

- Scope: product-template spacing adjustment
- Source: PR #123 / commit abc123
- Preview checked: /products/example?preview_theme_id=...
- Production check: desktop, mobile, add-to-cart
- Client action needed: none
- Rollback: revert commit abc123
- Owner and time: initials + timestamp
```

The value is the constraints. A teammate can see what was changed, what was actually checked, and how to back out—without inferring it from a sea of browser history. Do not place passwords, recovery codes, customer exports, or live access tokens in this note. Link to the approved system of record instead.

If a client requires two identities, do not solve it by leaving both accounts authenticated in the same context and hoping the avatar is enough. Use a separate Space, a separate approved staff account, or both. The correct choice depends on the client's access policy; browser separation reduces confusion but does not change who is authorized.

## Review the change in the order a shopper experiences it

I review storefront changes left to right: public page, product selection, cart, and the next obvious action. Then I compare the implementation pane to the requested scope. That sequence catches a subtle failure mode: the diff is technically correct, but the storefront still communicates the wrong thing.

![Storefront preview beside a code diff review](/assets/img/posts/2026-12-19-a-client-handoff-browser-setup-that-keeps-store-logins-separate/image-03-d79ecafe40d7.webp)

Before marking a handoff ready, answer these four questions:

1. Can I name the exact page and device width I checked?
2. Can I point to the code, setting, or admin action that produced it?
3. Did I avoid altering live store data while checking a preview?
4. Could someone else reverse the change from the handoff note?

For a deeper theme-specific version of this routine, I like the four-pane review pattern in [this Shopify theme launch post](https://the-lean-ecommerce.gitlab.io/2026/12/19/the-four-panes-i-use-to-review-a-shopify-theme-change-before-launch/). And if your handoff includes documentation, use the same project boundary for the tabs, code, and terminal described in [this client-project workflow](https://how-to.the-lean-ecommerce.com/2026/12/13/how-to-organize-a-client-project-across-tabs-code-and-a-terminal/).

## Where this setup stops helping

A project browser workspace will not repair unclear ownership, excessive Shopify permissions, or a missing rollback plan. It also will not prove that an AI coding agent made a safe change. Melon's documentation says its agents run in the Space's project folder with inline approvals and change review; treat that as a convenience for context, then apply the same code review and release checks you would use without an agent.

The setup is best when one person or a small team needs to move between a defined client project and other work without carrying cookies, tabs, and unfinished notes across the boundary. If your team already has a managed browser profile policy, use that policy first and adapt the pane layout around it.

## The next action

Create one client Space before the next handoff. Add the storefront, preview, implementation view, and a release card—then close every tab that cannot help a reviewer make a safer decision. The goal is not a prettier browser. It is a handoff another person can understand and reverse.
