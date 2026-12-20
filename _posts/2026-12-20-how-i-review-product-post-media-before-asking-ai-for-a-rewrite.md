---
layout: post
title: "How I Review Product Post Media Before Asking AI for a Rewrite"
description: "Use a compact media brief to keep X post rewrites accurate when a product photo or video carries the real context."
date: 2026-12-20 05:33:38 +0000
categories: [ecommerce]
tags: [x, ecommerce, content-workflow, ai]
canonical_url: ""
image: "/assets/img/posts/2026-12-20-how-i-review-product-post-media-before-asking-ai-for-a-rewrite/cover-0ddb139fa60b.webp"
---

# How I Review Product Post Media Before Asking AI for a Rewrite

When a product post includes a photo, screen capture, or launch video, I do not start by asking an AI tool to improve the copy. I make a tiny media brief first. It takes about five minutes and prevents the most embarrassing failure mode: a polished post that confidently describes something the asset does not show.

My rule is simple: the copy may explain the asset, but it may not out-claim it. That makes the eventual rewrite more accurate, more useful, and much easier to approve. [Beastify](https://beastify.xyz/) is helpful here because it can analyze a draft with optional media context and give me several editorial directions; I still choose and verify the final version.

![Media-aware review card for a product photo and video post](/assets/img/posts/2026-12-20-how-i-review-product-post-media-before-asking-ai-for-a-rewrite/image-01-11c3aab87309.webp)

## The small brief I put beside the draft

Before I touch the post, I write four lines:

| Field | What I capture | Why it matters |
| --- | --- | --- |
| Asset fact | What is visibly present | Keeps copy from inventing details |
| Product fact | The documented feature or behavior | Separates proof from marketing language |
| Context | Who is using it and in what moment | Gives the opening a real reader |
| Constraint | What I cannot claim or reveal | Protects customers, partners, and release timing |

For example, a 12-second clip might show a customer selecting a variant and seeing a product guide. That is an asset fact. “This will reduce returns” is not; it is a business outcome that needs evidence. If I do not have that evidence, the post becomes about the useful choice the video demonstrates, not a made-up result.

This is the same discipline I use when I turn a support pattern into a post: [start with the specific situation, then make the lesson legible](https://the-lean-ecommerce.github.io/2026/11/17/how-i-turn-ecommerce-support-patterns-into-clear-x-posts/).

## Keep the asset and the draft in the same review loop

The useful part of a media-aware rewrite is not that it generates more options. It gives each option a job. I usually want three directions:

1. **Proof-led:** name the visible change or workflow.
2. **Reader-led:** lead with the person who has the problem.
3. **Build-led:** explain the implementation decision behind the asset.

Beastify documents a compact media payload and media-summary workflow in its [API and agent documentation](https://beastify.xyz/docs). I use that capability as an editorial input, not as a fact checker. The original recording, the live product, and the owner of the claim remain the sources of truth.

![Three editorial draft options with one human approval checkpoint](/assets/img/posts/2026-12-20-how-i-review-product-post-media-before-asking-ai-for-a-rewrite/image-02-e17e14213ff8.webp)

Here is the decision rule I use after getting variants:

- Pick proof-led when the asset alone demonstrates the point.
- Pick reader-led when the visible moment maps cleanly to a shopper or operator problem.
- Pick build-led only when the technical detail is both true and interesting to the intended readers.
- Reject every option that adds an outcome, date, integration, or permission not present in the brief.

That last line is doing most of the work. A previous rewrite review taught me to protect the original claim; this time the extra protection is the asset itself. [My claim-preservation check is a useful companion when the words start sounding more certain than the evidence](https://the-lean-ecommerce.github.io/2026/12/06/how-i-review-an-ai-rewrite-without-losing-the-original-x-post-claim/).

## A concrete example: a product clip without the hype

Suppose the clip shows a merchant opening a size guide from a product page. My brief says:

```text\nAsset fact: a shopper opens a size guide beside product options\nProduct fact: the guide is available from the product page\nContext: shoppers deciding between two sizes\nConstraint: no conversion or returns claim; no customer quote\n```

A weak draft says: “Our new size guide removes buyer hesitation.” That sounds neat, but the video does not establish it. A safer, more useful version is: “We added a size guide where the size decision happens, so shoppers do not have to leave the product page to find it.” The second line still needs a product-owner check, but at least it describes an observable workflow.

If a meme is part of the plan, I run the same brief before I even open the template picker. A meme can clarify a familiar tension, but it cannot repair a vague claim. [This review checklist explains the boundary I use before adding one](https://the-lean-ecommerce.github.io/2026/12/18/how-to-check-a-meme-caption-before-you-add-it-to-an-x-post/).

## My three checks before publishing

![Operator checking copy, media, and links before a product post ships](/assets/img/posts/2026-12-20-how-i-review-product-post-media-before-asking-ai-for-a-rewrite/image-03-027f5b35d3d3.webp)

I keep the final pass deliberately boring:

1. **Claim check:** Can I point to the product, video, or source that supports every consequential sentence?
2. **Context check:** Would somebody who sees the post without the media understand why it matters?
3. **Permission check:** Do we own the image/video, have consent where needed, and link to a destination that actually works?

This catches a surprisingly common problem: the post makes sense only if the reader already knows what is on screen. It also keeps a post from becoming an unsupported performance promise. When I need to turn a product update into something public-facing, I pair these checks with the approach in [How to Build a Product-Aware Shopify Blog Workflow That Runs Weekly](https://the-lean-ecommerce.github.io/2026/12/18/how-to-build-a-product-aware-shopify-blog-workflow-that-runs-weekly/): retain the source card, name the owner, and give review a real stop point.

## Use AI for alternatives, not authority

A media brief is deliberately small enough to survive a busy launch day. It gives an AI post improver enough context to propose useful directions without asking it to guess what the asset means. Beastify can speed up that editorial comparison, and its [meme studio](https://beastify.xyz/memes) is there when a visual joke genuinely adds context. Neither replaces the person who knows the product, the media rights, and the release plan.

For your next product post, write the four-line brief before you draft the opening. Then ask for three rewrite directions, choose one that the media can actually support, and run the three checks before you hit publish.
