---
title: "Cloud Picks for AI Geeks: Popular Services with Free Tiers"
date: 2026-11-20T10:00:00+08:00
draft: false
description: "Servers, dev environments, app hosting, databases, AI models, networking and email: six kinds of cloud resources with free tiers."
summary: "Before you give your agents a home, build a site or run a model, check these free-tier cloud resources."
categories: ["AI Tinkering Notes"]
tags: ["Free cloud", "VPS", "PaaS", "AI", "Agents"]
---

You don't need to spend money to give your AI agents a home, put up a small site, or run a model experiment. Below are well-regarded cloud resources with free tiers, grouped into six kinds by what they're for, each with what it is and how far the free plan goes.

![An open toolbox holding small icons of a server, a database, a model, an envelope and a network](inline.webp)

## Cloud servers and VPS

{{< pick name="Oracle Cloud Always Free" url="https://www.oracle.com/cloud/free/" mark="" >}}The best-loved always-free cloud servers, with generous ARM instances; sign-up needs a card for verification, and popular regions are often out of capacity.{{< /pick >}}

{{< pick name="Google Cloud Free Tier" url="https://cloud.google.com/free" mark="" >}}One e2-micro VM free forever in selected US regions, plus trial credit for new users; a card is required.{{< /pick >}}

{{< pick name="AWS Free Tier" url="https://aws.amazon.com/free/" mark="" >}}New accounts get trial credit to try EC2, S3, Lambda and more; a card is required, so set a billing alert.{{< /pick >}}

{{< pick name="Azure Free Account" url="https://azure.microsoft.com/free/" mark="" >}}Twelve months of popular services free for new accounts, plus first-month credit; a card is required.{{< /pick >}}

{{< pick name="EUserv VS2-free" url="https://www.euserv.com/en/virtual-private-server/root-vserver/v2/vs2-free.php" mark="" >}}A free IPv6-only mini VPS from a long-running German host; tiny and often out of stock, fine for IPv6 experiments and light services.{{< /pick >}}

{{< pick name="Openworld" url="https://openworld.eu.org" mark="wait" >}}A community-run free Proxmox VPS in Europe, renewed week by week; often out of stock, so you wait for restocks.{{< /pick >}}

{{< pick name="weeny.cloud" url="https://weeny.cloud" mark="wait" >}}Lightweight VPS built for AI agents; free slots come through a waitlist.{{< /pick >}}

{{< pick name="Altare" url="https://altare.gg" mark="own" >}}An "always free" cloud from Relic Inc: new teams get a shared 4 GB RAM, 1.25-core pool, including a Debian sandbox with root SSH that never sleeps. You must verify with the phone app first; quotas can change at any time, and the terms ban proxies.{{< /pick >}}

{{< pick name="Hoody" url="https://hoody.com" mark="own" >}}Free cloud computers with no card and no expiry: 2 cores, 3 GB RAM and 20 GB disk shared by up to 3 machines, 10 Mbit/s with no traffic cap. Slots depend on capacity, and free machines may be reviewed and reclaimed after a year (30 days notice).{{< /pick >}}


## Dev environments and notebooks

{{< pick name="InstaBox" url="https://instabox.sh" mark="own" >}}Cloud Linux machines for developers and agents; the free plan gives 4 cores and 8 GB, pauses when idle, and runs browser VS Code and Jupyter fine.{{< /pick >}}

{{< pick name="GitHub Codespaces" url="https://github.com/features/codespaces" mark="" >}}VS Code dev containers in the browser, with free core-hours every month for personal accounts.{{< /pick >}}

{{< pick name="Google Colab" url="https://colab.research.google.com" mark="" >}}Free Jupyter notebooks with limited GPU access, the classic first stop for model experiments.{{< /pick >}}

{{< pick name="Kaggle Notebooks" url="https://www.kaggle.com" mark="" >}}Free weekly GPU/TPU hours, plus a deep library of datasets and competitions.{{< /pick >}}

{{< pick name="Lightning AI Studios" url="https://lightning.ai" mark="" >}}Cloud dev studios with ready-to-use GPU environments and a monthly free allowance.{{< /pick >}}


## App hosting

{{< pick name="GitHub Pages" url="https://pages.github.com" mark="own" >}}Free static site hosting; pairs with Actions for automatic builds and supports custom domains with HTTPS.{{< /pick >}}

{{< pick name="Cloudflare Workers & Pages" url="https://workers.cloudflare.com" mark="" >}}Run JS/TS on Cloudflare's global edge; the free plan allows 100,000 requests a day, with unlimited bandwidth for static sites.{{< /pick >}}

{{< pick name="Vercel" url="https://vercel.com" mark="" >}}The go-to for front ends and Next.js; the free Hobby plan is for non-commercial use.{{< /pick >}}

{{< pick name="Netlify" url="https://www.netlify.com" mark="" >}}A veteran host for static sites and functions; the free plan covers personal projects.{{< /pick >}}

{{< pick name="Render" url="https://render.com" mark="" >}}Free web services that run real back ends; they sleep after about 15 idle minutes, so the first visit cold-starts slowly.{{< /pick >}}

{{< pick name="Deno Deploy" url="https://deno.com/deploy" mark="" >}}Serverless JS/TS hosting with fast deploys and enough free quota for small personal projects.{{< /pick >}}

{{< pick name="blitz.cloud" url="https://blitz.cloud" mark="own" >}}An EU PaaS from Germany: five free apps plus a managed database, sleeping after 15 idle minutes; its terms forbid proxies.{{< /pick >}}

{{< pick name="Cloady" url="https://cloady.com" mark="own" >}}An app platform from NeptoLab: deploy from GitHub, a Docker image or a template, with an MCP server built in. Germany, US East and US West get an always-free 0.5 vCPU, 1 GB RAM and 5 GB disk, with 10 GB of traffic and 4 CPU-hours a month, paused after 7 idle days; other regions only get a one-month trial.{{< /pick >}}

{{< pick name="alwaysdata" url="https://www.alwaysdata.com" mark="own" >}}A long-running French host with a free-for-life plan: 1 GB disk, 256 MB RAM and a quarter CPU for PHP, Python, Node and databases. Personal non-profit use only, sites on an alwaysdata.net address, no always-on services. In the first year you must log in every 120 days or the account is suspended and deleted 30 days later.{{< /pick >}}

{{< pick name="Hugging Face Spaces" url="https://huggingface.co/spaces" mark="" >}}One-click Gradio, Streamlit or Docker demos on free CPU instances, the standard way to show off AI work.{{< /pick >}}


## Databases and storage

{{< pick name="Supabase" url="https://supabase.com" mark="" >}}An open-source Firebase alternative with Postgres, auth and storage; two free projects, paused after a week of inactivity.{{< /pick >}}

{{< pick name="Neon" url="https://neon.com" mark="" >}}Serverless Postgres with Git-style branching that scales to zero when idle.{{< /pick >}}

{{< pick name="Turso" url="https://turso.tech" mark="" >}}An edge database built on libSQL, a SQLite fork, with a generous free tier.{{< /pick >}}

{{< pick name="MongoDB Atlas" url="https://www.mongodb.com/products/platform/atlas-database" mark="" >}}An always-free M0 shared cluster with 512 MB of storage, plenty to learn document databases.{{< /pick >}}

{{< pick name="Cloudflare R2" url="https://www.cloudflare.com/developer-platform/products/r2/" mark="" >}}S3-compatible object storage with 10 GB free each month and no egress fees.{{< /pick >}}

{{< pick name="IronShard" url="https://ironshard.ai" mark="own" >}}S3-compatible storage from Denmark with 10 GiB free and a built-in MCP endpoint, handy as a shared drive for several agents.{{< /pick >}}


## AI models and agent platforms

{{< pick name="OpenRouter" url="https://openrouter.ai" mark="" >}}One API for hundreds of models, always with a batch of rate-limited :free models.{{< /pick >}}

{{< pick name="Groq" url="https://groq.com" mark="" >}}Very fast inference on its own LPU chips, with a rate-limited free tier for open models.{{< /pick >}}

{{< pick name="Google AI Studio" url="https://aistudio.google.com" mark="" >}}The Gemini API has a free tier, though it isn't available in every country or region.{{< /pick >}}

{{< pick name="Cloudflare Workers AI" url="https://developers.cloudflare.com/workers-ai/" mark="" >}}Open models on Cloudflare's edge with a daily free allowance, a natural fit with Workers.{{< /pick >}}

{{< pick name="Pollinations.ai" url="https://pollinations.ai" mark="own" >}}Open-source text and image generation APIs, OpenAI-compatible, with free credit earned through quests.{{< /pick >}}

{{< pick name="AgentScope" url="https://platform.agentscope.io" mark="own" >}}Alibaba Tongyi's open-source multi-agent framework, with a platform for deploying and hosting agents online.{{< /pick >}}


## Networking and email

{{< pick name="Tailscale" url="https://tailscale.com" mark="" >}}WireGuard-based networking, free for personal use, that links machines anywhere into one private network in minutes; you can also self-host a Headscale control server.{{< /pick >}}

{{< pick name="Cloudflare Tunnel" url="https://www.cloudflare.com/products/tunnel/" mark="" >}}Publish home or internal services safely without opening public ports, for free.{{< /pick >}}

{{< pick name="Amelu" url="https://amelu.org" mark="own" >}}Free email on your own domain with IMAP and SMTP, so any phone mail app can send and receive.{{< /pick >}}

{{< pick name="Cooper Email" url="https://cooperemail.com" mark="own" >}}An email API built for AI agents, with five free inboxes and 5,000 emails a month.{{< /pick >}}

---

**Note**: free quotas and rules change often, so check each provider's site (compiled on November 20, 2026, updated December 12). Many platforms ban proxies or mining on free machines, and breaking that rule can get the account suspended.

**Images**: AI-generated illustrations.
