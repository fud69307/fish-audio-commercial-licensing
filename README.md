# Fish Audio commercial use: which plan covers paid work, when the open weights are free, and what no license allows (plans, the $500k threshold, hosted-service rule)

Commercial rights at Fish Audio come from two documents that have almost nothing to do with each other. If you generate audio on the site or through the hosted API, your rights come from your subscription, and "Commercial use allowed" appears from the Plus tier upward at $15 a month, or $11 a month billed yearly ($132 a year). If you download the open weights and run them yourself, the Fish Audio Community License Agreement 1.0 takes over instead, and it allows commercial use free of charge while you and your affiliates stay under US$500,000 in annual revenue.

Nearly every muddled answer to "can I use Fish Audio commercially" comes from blending those two tracks. This article keeps them apart: the plans first, then what counts as commercial in practice, then the revenue line and the one use that no amount of money fixes on the open-weight side.

> **Quick pick:** If the audio earns money or ships to a client and you're generating it on Fish Audio's site or API, you need Plus or above. Plus is where commercial use starts, at $11/month billed yearly or $15 month to month. Pro adds team seats and eight times the credits; Max is for volume production. 👉 [Compare Fish Audio's plans and current prices](https://fish.audio/plan?fpr=updths)

## The four plans, and where commercial rights begin

| Plan | Credits and output limits | Price | Commercial rights | Get it |
| --- | --- | --- | --- | --- |
| **Free** | 8,000 credits/month, up to ~7 minutes of audio, 500 characters per generation, 3 public voice slots, standard speed | $0 | Feature list mentions "Commercial use" but never says "allowed" | [See the Free tier details](https://fish.audio/plan?fpr=updths) |
| **Plus** | 250,000 credits/month, up to ~200 minutes, 15,000 characters per generation, unlimited public + 10 private voice slots, priority on the newest models, Voice Design, 1 professional voice slot | $15/mo, or $11/mo billed yearly ($132/yr) | **Commercial use allowed** | [Choose Plus](https://fish.audio/plan?fpr=updths) |
| **Pro** | 2,000,000 credits/month, up to ~1,620 minutes, 30,000 characters per generation, 3 team seats, unlimited voice slots, 5 professional voice slots | $100/mo, or $75/mo billed yearly ($900/yr) | Commercial use allowed; this is the only card listing a 7-day money-back guarantee | [Choose Pro](https://fish.audio/plan?fpr=updths) |
| **Max** | 25,000,000 credits/month | $999/mo, or $749/mo billed yearly ($8,988/yr) | Commercial use allowed | [Choose Max](https://fish.audio/plan?fpr=updths) |

Three details in that table decide more purchases than the credit counts do.

The Free tier's feature list does include a "Commercial use" line, but only the paid tiers spell it out as "Commercial use allowed". Treat Free as an evaluation tier and put a paid plan behind anything that earns money, including a channel you've just turned monetization on for.

Billing is where the real savings sit. Yearly billing runs about three months cheaper than monthly across the paid tiers, and the page advertises at least 25% off for annual payment. You can switch between monthly and yearly at any time, with the change landing on your next billing cycle.

Expect to see other numbers while you research. Several write-ups still quote $9, $29 and $99 "Starter / Creator / Studio" packs. Those names don't exist on Fish Audio's own plan page, which lists Free, Plus, Pro and Max. If a price isn't on the official page, don't build a budget on it.

## Credits, resets, and the bill that sits outside your subscription

Credits are charged per UTF-8 byte of text, and the plan page's working figure is roughly 1,250 credits per minute of English speech. That's why Plus's 250,000 credits land near 200 minutes and Pro's two million near 1,620. Text in languages that take more bytes per character burns through credits faster than English does, so budget accordingly if you're dubbing into Japanese or Mandarin.

Quotas reset at the start of each billing cycle and unused credits don't roll over. Cancel or downgrade and the leftover balance lapses with the plan.

The API is separate. You don't need a subscription to use it, and API credits are pay-as-you-go, billed apart from your plan. If you're wiring Fish Audio into an app rather than producing files by hand, price the API on its own terms before you pick a tier. 👉 [Check Fish Audio's API pay-as-you-go pricing](https://fish.audio/developers/?fpr=updths)

Refunds deserve a close look before you commit to an annual plan. Only the Pro card advertises a 7-day money-back guarantee; the Free, Plus and Max cards say nothing about refunds at all. If a refund window is the thing that makes a yearly payment feel safe, that's an argument for Pro, or for starting monthly.

## What "commercial use" actually covers

The test that holds up across the odd cases: does the audio help produce income, or does it fulfil a paid deliverable? If yes to either, you're in commercial territory.

Situations that count as commercial:
- A monetized YouTube or TikTok channel, including ad revenue, sponsorships and paid newsletters
- Client work: a video, ad or pitch deck delivered under contract
- A product that ships the audio inside it: a game, an app, a paid course, a paid audiobook
- Your own company's marketing, demos and sales material

Situations that stay personal: hobby projects, roleplay, practice, videos nobody pays for.

The awkward middle case is the project that flips. A video gets monetized, a client signs, a free tool becomes a paid one. Upgrade to Plus at that point rather than at delivery; the rights question belongs in your quote, not in your invoice.

## The voice is a separate permission from the audio

Owning the rights to your output does nothing for the rights to the voice you used. Those are two requirements, and commercial work needs both.

Cloning your own voice is straightforward. Cloning anyone else's needs documented consent or a licence that covers your use, including commercial use if the work is commercial. Public figures and third-party performers are off limits without rights, whatever you're paying Fish Audio. Library voices follow the same personal-or-commercial split as the plans.

Keep the consent record. When a client asks in six months why the narrator sounds like a specific person, a saved approval is the whole answer.

## Open weights: the US$500,000 line, and the 30/90-day clock

Download a model and run it yourself and the Fish Audio Community License Agreement 1.0 governs, whatever plan you do or don't hold.

Commercial use is free while your Annual Revenue stays under US$500,000. That figure is broader than most people assume. It's the total gross revenue of you and your affiliates, from all sources, whether or not it came from Fish Audio, measured over the twelve months ending on the date in question, with other currencies converted at the market rate. A profitable agency with an unrelated core business can cross the line without earning a cent from speech synthesis.

Deploying for someone else adds their revenue to the test. If you install, host or operate the model for a third party as a contractor, integrator, consultant or on-premises vendor, their revenue also has to sit under US$500,000.

Two carve-outs keep normal studio work out of that second rule. Delivering only output you generated yourself, as an agency, studio or freelancer producing voiceovers, dubbing or audiobooks, doesn't pull the client's revenue in. Neither does shipping your own product to customers who never receive a copy of the model.

Cross the threshold and the process is gentler than the number suggests. Notify Fish Audio in writing at business@fish.audio within 30 days. The community terms keep applying for a 90-day transition period, after which commercial use needs a separate written licence. Cross the line and you haven't breached anything. If revenue later falls back under US$500,000, the free commercial grant resumes on its own.

## Hosted services: the use that no revenue level unlocks

Offer a text-to-speech service to third parties and the licence grants you nothing, at any revenue, at any scale. Hosted Service means letting others generate speech or audio from text, audio or voice samples they supply, through an API, an SDK, a model-hosting service, or a site or app whose main purpose is TTS, voiceover, voice generation or voice cloning. That needs a separate written agreement with Fish Audio.

Three things are explicitly not hosted services, and the boundaries are narrower than people hope:

1. Generating speech for content you create, select or control, or that your own product generates (narration, dubbing, game or app characters, an assistant's spoken replies), delivered inside your product or service.
2. A production service where you run the model, direct each generation, and hand over only finished output, with no self-serve or automated access for the client. This is the agency, studio and freelancer case.
3. A free, non-monetized research or demo service, such as a Hugging Face Space or a shared research server, not offered or promoted as a production service or API.

The line to watch is who holds the controls. A client portal where your customers type text and get audio back is a hosted service. A folder of finished WAV files is not.

## S2, Drama 3, and the LICENSE file in the folder you downloaded

Which model you pull matters as much as where you pull it from.

S2, released in March 2026 under the Fish Audio Research License, does not carry free commercial rights. Research and non-commercial use is free and unrestricted; commercial deployment requires a separate licence arranged through Fish Audio. The company said so plainly in its own release note: S2 is open weights, not open source by the OSI definition. The release itself was generous, with the full 4B-parameter Dual-AR weights, fine-tuning code, the production inference engine and a technical report, but the commercial column is a no. For comparison, that release's own table marks Llama 4, DeepSeek R1, Mistral Large 3 and GPT-OSS as free for commercial use, and S2 as not.

Drama 3, released on 13 October 2026 at 35.9B total parameters with 3B active, ships under Community License 1.0, so the US$500,000 threshold above applies to it. The smallest variant wants 25 GB of VRAM.

The GitHub repository's current LICENSE file is Community License 1.0 as well. Hugging Face metadata still labels the licence "fish-audio-research-license" on some repos while the LICENSE file inside is Community 1.0, so read the file, not the badge. If you need free commercial use from open weights, Drama 3 and the current fish-speech licence are the ones to check; older S2 weights are not.

## Rules that apply whichever route you take

Both documents converge on a set of hard restrictions:

- No speech imitating an identifiable person without their prior consent (a parent or guardian for a minor, the rights holder for someone deceased).
- No impersonation to deceive, defraud or harass, and no calls that break telemarketing or robocall law.
- No sexual content involving a minor or a voice presented as a minor's.
- No intentionally removing, disabling or obscuring watermarks or provenance signals. Ordinary editing, mixing, compression and format conversion are fine.
- No using the model, its output or derivatives to train or distill another foundation model or speech, audio or voice generation model. Synthetic-audio detectors are the exception.

The open-weight licence adds two obligations. Distribute copies and you attach the agreement and the NOTICE file crediting 39 AI, Inc. Ship a product or service built on the materials and you display "Built with Fish Audio" prominently on the related site, interface, blog, about page or documentation. Breaking a use restriction ends the licence automatically, with no notice period and no chance to cure. Suing Fish Audio over intellectual property terminates your licence on the filing date. The materials come as-is, with no warranties, and liability excludes lost profits.

Where you publish adds another layer on top. YouTube, TikTok, app stores, ad networks and audiobook retailers all run their own AI disclosure and monetization rules, and those change more often than pricing does. Holding commercial rights from Fish Audio doesn't exempt you from any of them.

## Which route fits your situation

- Hobby projects, practice, personal videos: Free, and revisit when money enters the picture.
- Monetized channel, client deliverables, paid courses or audiobooks produced on Fish Audio's site: Plus, billed yearly if you know you'll still be using it in twelve months.
- A small team, shared seats or enough volume that 250,000 credits a month runs out: Pro. It's also the only tier advertising a refund window.
- Heavy production volume: Max, at $749 a month on annual billing.
- Self-hosting with revenue under US$500,000: Community License 1.0, free, with attribution. Use Drama 3 or the current fish-speech licence, not S2.
- Any plan to let third parties generate speech through your own product or API: negotiate a written licence. The community grant doesn't reach hosted services at any revenue level.

Two things to confirm on the plan page before you pay: the credit allowance that applies to your chosen billing cycle, since monthly quotas reset and don't carry over, and whether the tier you're buying actually carries the commercial label you need. Prices and plan names on third-party sites drift out of date faster than Fish Audio's own page does.

👉 [Pick your Fish Audio plan and check the current prices](https://fish.audio/plan?fpr=updths)
