# Awesome AI Visibility [![Awesome](https://awesome.re/badge.svg)](https://awesome.re) [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) [![Maintained by SEO for AI](https://img.shields.io/badge/maintained%20by-SEO%20for%20AI-008aa2)](https://getseoforai.com)

A curated list of tools, frameworks, and techniques for making your small business visible in ChatGPT, Perplexity, Claude, Gemini, and Google AI Overviews. Maintained by [SEO for AI](https://getseoforai.com).

> Traditional SEO ranks pages. AI search cites sources. This list helps you get cited.

## Start here

If you run a small business and want to see whether AI models know who you are, run the free [AI visibility checker](https://getseoforai.com/checker.html). It asks ChatGPT, Claude, Perplexity, and Gemini about your brand in one click, and tells you where you are cited and where you are not. If you want a step-by-step plan to fix it, the [$15 AEO workbook](https://britdesign.gumroad.com/l/aeo-workbook) walks through the same process we use with clients. Neither is required to use this list.

## Contents

- [Free AI Visibility Checkers](#free-ai-visibility-checkers)
- [Paid AI Visibility Tools](#paid-ai-visibility-tools)
- [AEO and GEO Frameworks and Guides](#aeo-and-geo-frameworks-and-guides)
- [llms.txt Generators and Examples](#llmstxt-generators-and-examples)
- [Schema Markup Tools](#schema-markup-tools)
- [Prompt Sets for Auditing Your Own AI Visibility](#prompt-sets-for-auditing-your-own-ai-visibility)
- [Newsletters and Blogs Covering AI Search](#newsletters-and-blogs-covering-ai-search)
- [YouTube Channels Covering AI Search](#youtube-channels-covering-ai-search)
- [Community](#community)
- [Case Studies and Post-Mortems](#case-studies-and-post-mortems)
- [Academic Research on LLM Citation Behaviour](#academic-research-on-llm-citation-behaviour)
- [Books](#books)
- [Contributing](#contributing)
- [License](#license)

---

## Free AI Visibility Checkers

Tools that query LLMs on your behalf and tell you whether your brand is mentioned, cited, or missing.

- **[SEO for AI Checker](https://getseoforai.com/checker.html)** — Free. Runs a brand query through ChatGPT, Claude, Perplexity and Gemini and returns a side-by-side citation report. Starting point for anyone auditing their own visibility.
- **[Profound Free Brand Check](https://www.tryprofound.com/)** — Free tier. Shows where your brand appears across AI answer engines and how often. Useful for a one-off baseline before paying for tracking.
- **[Peec AI Free Scan](https://peec.ai/)** — Free scan. Tracks brand mentions across ChatGPT, Perplexity and Gemini. Good for small businesses wanting a quick sanity check.
- **[AthenaHQ Visibility Check](https://www.athenahq.ai/)** — Free check. Returns a visibility score and a list of prompts your brand did and did not show up for. Helpful for scoping the gap before committing to a paid tool.
- **[Otterly.AI Free Prompt Scan](https://otterly.ai/)** — Free one-off scan. Monitors brand mentions in AI search. Good first signal if you are not ready to subscribe.
- **[Goodie AI Free Tier](https://goodie.ai/)** — Free tier. Tracks citations across ChatGPT and Perplexity. Useful for comparing week-on-week movement without commitment.
- **[AI Search Grader by HubSpot](https://www.hubspot.com/ai-search-grader)** — Free. Scores how your brand shows up in AI search and gives a rough gap analysis. Fast baseline from a known name.
- **[Bluefish AI Visibility Scan](https://www.bluefish.ai/)** — Free scan. Shows which LLMs cite your domain and which do not. Worth running alongside the HubSpot grader for a second opinion.
- **[RankScale AEO Checker](https://rankscale.ai/)** — Free tier. Checks answer-engine visibility and gives actionable fixes. Good if you want a checklist not just a score.
- **[Parse Free Brand Search](https://parse.gl/)** - Free. Open brand search, no signup, returns a Parse Score and which AI surfaces cite your brand. Good 30-second baseline before committing to paid tracking.

## Paid AI Visibility Tools

Tools that cost money but track AI citations over time and across many prompts.

- **[Semrush AI Toolkit](https://www.semrush.com/features/ai-toolkit/)** — Paid. Bolted onto Semrush subscriptions. Tracks brand citations across ChatGPT, Perplexity, and Google AI Overviews. Worth it if you already pay Semrush.
- **[Ahrefs Brand Radar](https://ahrefs.com/brand-radar)** — Paid. Monitors brand mentions across AI answers and traditional SERPs in one view. Strong option if Ahrefs is already your stack.
- **[Profound](https://www.tryprofound.com/)** — Paid. Enterprise-grade answer-engine tracking with share-of-voice reports. Overkill for a solo, right-sized for an in-house marketing team.
- **[Peec AI](https://peec.ai/)** — Paid. Daily tracking of brand mentions across AI search engines. Priced for small teams.
- **[AthenaHQ](https://www.athenahq.ai/)** — Paid. Generative engine optimisation platform with prompt tracking and competitor benchmarking. Good fit for agencies.
- **[Otterly.AI](https://otterly.ai/)** — Paid. Monitors AI search results for your brand and competitors. Affordable for small businesses.
- **[Goodie AI](https://goodie.ai/)** — Paid. AI visibility and content recommendations in one dashboard. Useful if you want guidance plus tracking.
- **[BrightEdge BrandEdge](https://www.brightedge.com/)** — Paid. Enterprise SEO platform with an AI search module. Fits large organisations with existing BrightEdge contracts.
- **[Conductor AI Search](https://www.conductor.com/)** — Paid. Enterprise tracking of AI Overviews and answer engines. Comparable to BrightEdge in scope.
- **[seoClarity SCAIVA](https://www.seoclarity.net/)** — Paid. AI visibility analytics inside seoClarity. Useful for SEO teams consolidating tools.
- **[Xfunnel](https://xfunnel.ai/)** — Paid. Answer-engine optimisation tracking with competitor views. Priced for mid-market.
- **[Mangools AI Search](https://mangools.com/)** — Paid. Lightweight AI search tracking inside a Mangools subscription. Reasonable value if you already use KWFinder.
- **[AlsoAsked AI Mode](https://alsoasked.com/)** — Paid. Maps related questions people ask AI assistants. Useful for planning answer-first content.
- **[Parse](https://parse.gl/)** - Paid. Tracks how your brand appears in ChatGPT and Google AI Overviews, benchmarks you against competitors, and tells you what to fix. 577,000+ brands tracked.

## AEO and GEO Frameworks and Guides

Written guides that explain the playbook behind answer-engine optimisation (AEO) and generative engine optimisation (GEO).

- **[Princeton GEO Paper (Aggarwal et al.)](https://arxiv.org/abs/2311.09735)** — Free. The original academic framing of GEO with measured lift from different content tactics. Foundational reading.
- **[Search Engine Land GEO Guide](https://searchengineland.com/guide/what-is-generative-engine-optimization-geo)** — Free. Plain-English primer on GEO for marketers. Good starter if the academic paper is heavy going.
- **[Search Engine Journal AEO Guide](https://www.searchenginejournal.com/answer-engine-optimization/)** — Free. Practical AEO checklist aimed at in-house SEOs. Useful as an onboarding doc for a new hire.
- **[Ahrefs Guide to LLM SEO](https://ahrefs.com/blog/llm-seo/)** — Free. Covers how LLMs pick sources and what to change on your site. Clear and actionable.
- **[Moz AI Search Hub](https://moz.com/learn/seo/ai-search)** — Free. Moz's collected explainers on AI search. Handy single landing page to bookmark.
- **[Semrush GEO Study](https://www.semrush.com/blog/generative-engine-optimization/)** — Free. Data-backed breakdown of what pushes citations up. Worth reading for the graphs alone.
- **[SparkToro AI Search Report](https://sparktoro.com/blog/tag/ai-search/)** — Free. Rand Fishkin's running commentary on how AI search is shifting referral patterns. Sharp and honest.
- **[Backlinko AI Overviews Study](https://backlinko.com/)** — Free. Quantitative look at what gets cited in Google AI Overviews. Benchmarks to compare your pages against.
- **[SEO for AI Workbook](https://britdesign.gumroad.com/l/aeo-workbook)** — Paid ($15). Step-by-step AEO workbook aimed at UK and US small businesses. Written by the maintainers of this list.
- **[Animalz GEO Playbook](https://www.animalz.co/blog/)** — Free. Long-form content agency perspective on GEO. Strong on editorial craft as a ranking factor.
- **[Kevin Indig Growth Memos](https://www.kevin-indig.com/)** — Free. Regular essays on AI search strategy. Heavier on data than most marketing blogs.

## llms.txt Generators and Examples

Tools to create an `llms.txt` file (a proposed standard that tells LLMs what matters on your site).

- **[llms.txt Official Spec](https://llmstxt.org/)** — Free. Jeremy Howard's proposed standard. Start here before generating anything.
- **[llms.txt Generator (WriteSonic)](https://writesonic.com/llms-txt-generator)** — Free. Point it at your site and it generates a draft `llms.txt`. Needs a human edit before publishing.
- **[LLMsTxt Hub Generator](https://llmstxt.site/)** — Free. Simple web tool that turns sitemap data into a draft file. Lightest-weight option.
- **[Mintlify llms.txt](https://mintlify.com/docs/settings/llms-txt)** — Free for Mintlify users. Auto-generates `llms.txt` from a docs site. Good if your docs already live on Mintlify.
- **[Firecrawl llms.txt Generator](https://www.firecrawl.dev/generate-llmstxt)** — Free tier. Crawls a site and returns a structured `llms.txt`. Handy for content-heavy sites.
- **[Anthropic docs llms.txt](https://docs.anthropic.com/llms.txt)** — Free example. Anthropic's own file. Useful reference for how a large docs site structures it.
- **[Stripe llms.txt](https://stripe.com/llms.txt)** — Free example. Clean, minimal format. Good template to copy.
- **[Perplexity llms.txt](https://www.perplexity.ai/llms.txt)** — Free example. Worth studying because the people behind the answer engine know what they want fed in.
- **[Cloudflare llms.txt](https://developers.cloudflare.com/llms.txt)** — Free example. Developer-docs flavour. Useful if your site is technical.

## Schema Markup Tools

Structured data is one of the few signals LLMs and AI Overviews read reliably.

- **[Google Rich Results Test](https://search.google.com/test/rich-results)** — Free. Validates schema against Google's requirements. Non-negotiable final check before shipping.
- **[Schema.org](https://schema.org/)** — Free. The canonical vocabulary. Bookmark the FAQPage, Service, LocalBusiness, and Product types.
- **[Schema Markup Generator (Merkle)](https://technicalseo.com/tools/schema-markup-generator/)** — Free. Fast generator for the most common types. The default option most SEOs reach for.
- **[Schema App](https://www.schemaapp.com/)** — Paid. Enterprise-grade schema management across a large site. Worth it for sites with thousands of pages.
- **[WP SEO Structured Data Schema](https://wordpress.org/plugins/wp-seo-structured-data-schema/)** — Free. WordPress plugin that adds the main schema types without code. Fine for a small site.
- **[Yoast SEO Schema](https://yoast.com/wordpress/plugins/seo/)** — Freemium. Yoast's built-in schema covers the basics for most WordPress sites. Usually already installed.
- **[Rank Math Schema](https://rankmath.com/)** — Freemium. Stronger schema options than Yoast on the free tier. Good alternative if you are switching.
- **[Schema Pro](https://wpschema.com/)** — Paid. Premium WordPress schema plugin with global rules. Saves time on larger sites.
- **[JSON-LD Playground](https://json-ld.org/playground/)** — Free. Paste raw JSON-LD and see how it parses. Useful for hand-written schema.
- **[Hall Analytics Schema Generator](https://hallanalysis.com/json-ld-generator/)** — Free. Lightweight alternative to Merkle. No sign-up.

## Prompt Sets for Auditing Your Own AI Visibility

Copy-paste prompts you can run against each major assistant to test your own brand.

- **[ChatGPT Visibility Prompt Pack](https://getseoforai.com/prompts/chatgpt.html)** — Free. Ten prompts tuned for ChatGPT's citation behaviour. Start here.
- **[Claude Visibility Prompt Pack](https://getseoforai.com/prompts/claude.html)** — Free. Prompts that surface Claude's source attribution patterns. Claude cites differently to ChatGPT.
- **[Perplexity Audit Prompts](https://getseoforai.com/prompts/perplexity.html)** — Free. Prompts designed around Perplexity's link-heavy answers. The fastest way to see if your domain is in the index.
- **[Gemini Visibility Prompt Pack](https://getseoforai.com/prompts/gemini.html)** — Free. Prompts aligned to Gemini's grounding behaviour. Useful paired with an AI Overviews check.
- **[AI Overviews Prompt Pack](https://getseoforai.com/prompts/ai-overviews.html)** — Free. Queries to run in Google to surface AI Overview coverage for your category. Repeat weekly.
- **[Ross Simmonds' GEO Prompt List](https://foundationinc.co/lab/)** — Free. Prompts Foundation use in client audits. Good second set to run alongside ours.
- **[Aleyda Solis AI Search Prompts](https://www.aleydasolis.com/)** — Free. Veteran international SEO's prompt set. Biased toward multi-language checks.

## Newsletters and Blogs Covering AI Search

Regular reading to keep up with a space that moves weekly.

- **[SparkToro Blog](https://sparktoro.com/blog)** — Free. Rand Fishkin's posts on AI search and zero-click behaviour. Data-led and plainly written.
- **[Kevin Indig's Growth Memo](https://www.kevin-indig.com/)** — Free. Weekly essay on AI search and SEO strategy. One of the most cited in the space.
- **[Search Engine Land](https://searchengineland.com/)** — Free. Industry news site with a dedicated AI search tag. Set a filter and scan weekly.
- **[Search Engine Journal](https://www.searchenginejournal.com/)** — Free. Similar to SEL with a slightly more practitioner slant. Worth subscribing alongside it.
- **[Marie Haynes Newsletter](https://www.mariehaynes.com/newsletter/)** — Paid. Deep analysis of Google updates and AI Overviews. Pays for itself for anyone doing SEO work.
- **[The SEO Mindset Newsletter](https://www.mindvalleyseo.com/)** — Free. Bite-sized AI search updates. Good lunchtime read.
- **[Animalz Revue](https://www.animalz.co/blog/)** — Free. Content-marketing-first view on GEO. Strong on editorial quality as a signal.
- **[Ahrefs Blog](https://ahrefs.com/blog/)** — Free. Regular data-backed posts, including LLM traffic studies. One of the best free resources in SEO.
- **[Foundation Inc Lab](https://foundationinc.co/lab/)** — Free. Ross Simmonds' agency blog. Consistent GEO content.
- **[Detailed.com](https://detailed.com/)** — Free. Glen Allsopp's longer reports. Not AI-specific, but his data on who dominates SERPs applies directly.
- **[Growth Memo](https://www.growth-memo.com/)** — Free. Kevin Indig's Substack version. Subscribe to whichever format you prefer.

## YouTube Channels Covering AI Search

Video creators consistently covering AI search.

- **[Ahrefs YouTube](https://www.youtube.com/@AhrefsCom)** — Free. Includes a growing run of LLM and AI-search explainers. Well-produced, data-heavy.
- **[Semrush YouTube](https://www.youtube.com/@Semrush)** — Free. Tutorial-style coverage of the AI Toolkit and AEO basics. Useful if you use their tools.
- **[Search Engine Journal YouTube](https://www.youtube.com/@searchenginejournal)** — Free. Panel discussions and news recaps. Good for keeping up without reading.
- **[Income School](https://www.youtube.com/@IncomeSchool)** — Free. Practical affiliate-site perspective on surviving AI search. Unusually honest about failure.
- **[Matt Diggity](https://www.youtube.com/@MattDiggityMarketing)** — Free. Agency owner covering AEO experiments. Useful B-roll for strategy meetings.
- **[Mike Futia — Stellar SEO](https://www.youtube.com/@StellarSEOMike)** — Free. Mid-market SEO with regular AI search videos. Clear delivery.
- **[Neil Patel](https://www.youtube.com/@neilpatel)** — Free. Basic AEO explainers with wide reach. Fine starter content.
- **[Aleyda Solis](https://www.youtube.com/@aleydasolis)** — Free. Weekly SEO office hours, increasingly focused on AI search. Strong on international angles.
- **[Kyle Roof](https://www.youtube.com/@KyleRoofSEO)** — Free. Testing-driven SEO with AI search experiments. Useful when you want data not opinion.

## Community

Places where practitioners talk about AI search in the open.

- **[r/SEO on Reddit](https://www.reddit.com/r/SEO/)** — Free. Large community with daily AI search threads. Noisy but useful.
- **[r/TechSEO](https://www.reddit.com/r/TechSEO/)** — Free. Smaller, sharper. Good for schema and llms.txt questions.
- **[r/bigseo](https://www.reddit.com/r/bigseo/)** — Free. Practitioner-led, less spam than r/SEO. Ask here first.
- **[SEO Signals Lab (Facebook)](https://www.facebook.com/groups/seosignalslab/)** — Free. Active Facebook group with AI search threads. Friendly to beginners.
- **[Online Geniuses Slack](https://onlinegeniuses.com/)** — Free. Large digital marketing Slack with an AEO channel. Worth the sign-up for the channel alone.
- **[Traffic Think Tank](https://trafficthinktank.com/)** — Paid. Membership community for in-house SEOs. High signal, includes AI search discussions.
- **[SEO for AI Discord](https://getseoforai.com/discord)** — Free. Our own Discord for small-business owners working on AI visibility. Biased, but small and focused.
- **[Indie Hackers AI Search Tag](https://www.indiehackers.com/tags/ai)** — Free. Founder-flavoured discussion on AI search impact. Good for small-business perspectives.
- **[Women in Tech SEO Slack](https://womenintechseo.com/)** — Free to join. Active AI search conversations. Welcoming community.

## Case Studies and Post-Mortems

Real-world accounts of what worked and what did not.

- **[Ahrefs LLM Traffic Study](https://ahrefs.com/blog/)** — Free. Measured LLM referral traffic across thousands of sites. Honest on how small it still is.
- **[Semrush GEO Case Studies](https://www.semrush.com/blog/)** — Free. Collection of customer write-ups. Mixed quality, but the wins are specific.
- **[SparkToro AI Referral Data](https://sparktoro.com/blog/)** — Free. Rand Fishkin on the realities of AI referral traffic. Good antidote to hype.
- **[Foundation Inc GEO Case Studies](https://foundationinc.co/lab/)** — Free. Agency-side wins, mostly B2B SaaS. Specific tactics included.
- **[SEO for AI Client Case Studies](https://getseoforai.com/case-studies)** — Free. Small-business wins we have published. Small sample, US and UK only.
- **[Animalz GEO Write-Ups](https://www.animalz.co/blog/)** — Free. Editorial-first wins. Strong on what content structure made the difference.
- **[Growth Memo Experiments](https://www.growth-memo.com/)** — Free. Kevin Indig's own experiments, positive and negative. Refreshingly honest on failure.
- **[Backlinko AI Overviews Study](https://backlinko.com/)** — Free. Quantitative post-mortem on what shows up in AI Overviews. Good benchmarks.

## Academic Research on LLM Citation Behaviour

Peer-reviewed and preprint research on how LLMs pick sources.

- **[GEO: Generative Engine Optimization (Aggarwal et al., 2023)](https://arxiv.org/abs/2311.09735)** — Free. The paper that named the discipline. Required reading.
- **[Evaluating Verifiability in Generative Search Engines (Liu et al., 2023)](https://arxiv.org/abs/2304.09848)** — Free. Early study on how often generative search cites real, supporting sources. Sobering results.
- **[Ranking-Aware LLM-Based Retrieval (various, 2024)](https://arxiv.org/)** — Free. A growing body of work on how ranking intersects with generation. Useful context for search engineers.
- **[Citation Bias in Large Language Models (various, 2024)](https://arxiv.org/)** — Free. Work exploring which domains LLMs over-cite. Useful for planning PR targets.
- **[Retrieval-Augmented Generation Benchmarks (various)](https://arxiv.org/)** — Free. RAG evaluations give indirect insight into how answer engines pick sources. Technical but worth skimming.
- **[Stanford HAI AI Index Report](https://aiindex.stanford.edu/report/)** — Free. Annual snapshot of the LLM landscape. Context, not tactics.

## Books

Long-form reading that covers the underlying ideas.

- **[The Art of SEO (Enge, Spencer, Stricchiola)](https://www.oreilly.com/library/view/the-art-of/9781098102593/)** — Paid. Thorough SEO textbook with AI-search chapters in recent editions. A reference, not a weekend read.
- **[SEO 2026 (Adam Clarke)](https://www.amazon.com/)** — Paid. Updated annually. Good entry point for beginners; includes AI search basics.
- **[They Ask, You Answer (Marcus Sheridan)](https://theyaskyouanswer.com/)** — Paid. Pre-dates AEO but defines the answer-first content philosophy AEO depends on. Highly practical.
- **[Traction (Weinberg, Mares)](https://www.amazon.com/)** — Paid. Not AI-specific. Useful framework for deciding whether AI search is your channel at all.
- **[Obviously Awesome (April Dunford)](https://www.aprildunford.com/obviously-awesome)** — Paid. Positioning guide. Your positioning is what LLMs end up summarising, so this matters more than it looks.
- **[Building a StoryBrand (Donald Miller)](https://storybrand.com/)** — Paid. Narrative clarity helps LLMs quote you cleanly. Widely used, sometimes overused.

---

## Contributing

Contributions are welcome. To keep the list useful:

- Only real, working tools and resources. No invented entries, no placeholders.
- One entry per line in the existing format: **name**, one-line description, link, free/paid tag, one sentence of why it matters.
- No superlatives ("best", "ultimate", "amazing"). Plain description.
- No affiliate links.
- Submissions that are self-promotional are welcome if the tool is genuinely useful and the description is honest about limits.

Open a pull request with your addition. See [CONTRIBUTING.md](CONTRIBUTING.md) for the full criteria and [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) for expected behaviour.

## License

[MIT](LICENSE). Use freely, credit where useful.

Maintained by [SEO for AI](https://getseoforai.com). Questions: hello@getseoforai.com.
