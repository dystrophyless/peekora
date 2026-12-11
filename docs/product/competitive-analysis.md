# Competitive analysis and market research: Peekora

- **Date:** 2026-12-11. All sources were accessed on this date unless a different date is given.
- **Issue:** #7.
- **Basis:** the approved decision memo [`docs/memos/peekora-freelance-orders-wedge.md`](../memos/peekora-freelance-orders-wedge.md). This document does not change the approved concept. Proposed changes are collected in [section 10](#10-proposed-changes-for-the-owners-approval) and need the owner's approval.
- **Exchange rate used:** 83.25 ₽ per $1, the Bank of Russia rate for 8 Dec 2026 ([myfin.by](https://ru.myfin.by/article/kursy-valut-8-dekabra-dollar-832502-evro-899185-3134)). **Peekora's planned $10/month ≈ 833 ₽/month.**

**Rules for the data in this document**

- **Labels.** *Self-reported* means the vendor claims it about itself. **ESTIMATE** means my own arithmetic, with the inputs shown. "Not found" means I searched and found no source.
- **Reviews.** User complaints are quoted word for word from the linked page. Russian quotes come with an English translation. Names of reviewers are omitted.
- **Blocked sources.** Some sources could not be opened: tgstat.ru, habr.com, upwork.com, Reddit and VK returned 403 or blocked automated access. Wherever a fact comes from a search-engine snippet instead of the page itself, it is marked *(snippet)*.

---

## 1. Key findings

1. **The job is real and people already pay for it.** About 10 Telegram bots sell freelance orders taken from Telegram chats to Russian-speaking freelancers, typically at **449–2,190 ₽ per month, often per category**. Some users report paying for 2–3 years.
2. **Peekora's price is at the low end of the paid market.** 833 ₽ for all skills compares with 2,190 ₽ per category at Golubin bot, 790+ ₽ per category at GetClient and 449 ₽ at Лидопад. A free AI-branded competitor exists: AxonLeads.
3. **The competitors' weak spots match the users' complaints:**
   - matching by coarse category, so there is no filter for your own stack ("нет нормальных фильтров под свой стек", "no proper filters for your stack");
   - spam and junk in the feed;
   - a separate price for each category;
   - delivery only through a Telegram bot.

   Matching against a plain-language description, one price for all skills, and a web app plus email answer exactly these.
4. **The memo's claim that "LLM versions exist only as hobby open-source projects" is outdated.** At least four Russian-language products now advertise AI filtering: AxonLeads, freelance.tg, FFast_freelance_bot and ФайндЛид. Public descriptions show none of them matching against a freelancer's free-text description; they use keywords or categories plus an AI check. "AI" alone is no longer a differentiator. **Measured precision (the 👍 rate) is.**
5. **TrustMRR: GigRadar is still the best verified comparable, but it is weakening.**
   - MRR is $71,432 on Stripe.
   - Monthly Stripe revenue fell from $135,515 in Sep 2026 to $69,010 in Oct 2026.
   - The founder listed the company for sale on 2 Dec 2026 at $500,000 (0.6x).
6. **The cheap "alert only" tier has a clear price floor.** Upwork alert tools sell at $8–24/month (Upwex, Vollna). InstantAlert ("always be the first to respond") earns about $10 per subscriber. Peekora's $10 fits this range.
7. **The biggest risks are platform risks, not competitors:**
   - Telegram is throttled in Russia, with mass outages on 8–9 Dec 2026;
   - the state messenger MAX reports more than 90M daily users;
   - the account that reads chats can be banned;
   - Telegram's terms prohibit scraping content and using it in deployed AI, which is Peekora's core mechanism (see [section 7](#7-market-signals));
   - Polar's Acceptable Use Policy prohibits "lead generation" and "Job boards" (see [section 7](#7-market-signals)).
8. **The KILL/CONTINUE criteria remain valid** (see [section 9](#9-killcontinue-criteria-check)). No change is required. Two optional additions are proposed for approval.

---

## 2. TrustMRR: products with verified revenue

TrustMRR lists startups whose revenue is verified through a payment-provider connection, Stripe in all cases below. I checked the figures on the live startup pages on 2026-12-11. Candidates were found by scanning the TrustMRR sitemap ([startup-sitemap.xml](https://trustmrr.com/startup-sitemap.xml)) for relevant keywords.

### 2.1 Direct comparables: freelance order leads

| Product | What it does | MRR | Last 30 days | All-time | Subs | Founded | For sale |
|---|---|---|---|---|---|---|---|
| [**GigRadar**](https://trustmrr.com/startup/gigradar) | AI agent for Upwork agencies: job feed, alerts, auto-bidding | $71,432 | $70,700 | $6,048,453 | 293 | Oct 2021 | **Yes:** $500,000 (0.6x), listed 2026-12-02, 5 offers |
| [**Lancer.app**](https://trustmrr.com/startup/lancer-app) | AI auto-apply on Upwork | $17,680 | $16,172 | $218,820 | 114 | Apr 2025 | Yes: $699,999 (3.6x), listed 2026-01-13 |
| [Vollna](https://trustmrr.com/startup/vollna) | Upwork job alerts and filters | $30 | $30 | $9,018 | 3 | 2017 | No. Not representative: only Stripe is connected, while the profile claims about 4,500 users. |

### 2.2 Adjacent: instant alerts, social leads, job alerts

| Product | What it does | MRR | Last 30 days | Subs | Why it matters for Peekora |
|---|---|---|---|---|---|
| [**Bazzly**](https://trustmrr.com/startup/bazzly) | Reddit posts → customers, $199/mo | $47,945 | $60,315 | 236 | Monitoring social posts for buying intent can earn real money. Monthly revenue grew from $671 (Jan 2026) to $55,765 (Nov 2026). |
| [**DirectRoles**](https://trustmrr.com/startup/directroles) | Job alerts from company career pages (B2C) | $58,046 | $19,949 | 1,694 | For sale at $149,950 (0.6x). The seller's own text says "$15k+ MRR", which conflicts with the $58k figure shown. |
| [**InstantAlert**](https://trustmrr.com/startup/instantalert) | Instant Vinted listing alerts, €4.99–27.99/mo | $1,482 | $1,456 | 145 | The closest pricing analog: speed sold to individuals at about €10. **ESTIMATE:** ARPU ≈ $1,482 ÷ 145 ≈ $10.2. |
| [Pingjobs](https://trustmrr.com/startup/pingjobs) | An LLM matches job postings to a plain-language brief, €15/mo | $23.48 | $53.76 | 1 | Same "describe what you want" interface; no traction yet. |
| [Lead To Client](https://trustmrr.com/startup/lead-to-client) | "Finds public posts asking for the work you do", for freelancers | $0 | $0 | 0 | The closest concept on TrustMRR, founded 2026-11-24, no revenue. |
| [OpenTG](https://trustmrr.com/startup/opentg) | Telegram channel search, $10/mo | $10.14 | $10 | 1 | Telegram data with almost no monetization. |

- **Not on TrustMRR:** any Telegram freelance-order monitor, and also Upwex, GummySearch, Syften, F5Bot and KWatch. The CIS Telegram-orders niche has **no verified-revenue player** on TrustMRR.

### 2.3 Why GigRadar is the TrustMRR competitor

- It is the only product on TrustMRR with large verified revenue that sells **the same job** as Peekora to the **same kind of payer**: a freelancer who gets new orders fast enough to reply first.
- The source (Upwork) and the segment (agencies) differ from Peekora's, but its economics show what this job is worth.
- Bazzly and DirectRoles are adjacent, but Bazzly sells B2B Reddit leads and DirectRoles sells to job seekers.

**GigRadar's monthly Stripe revenue in 2026** ([trustmrr.com/startup/gigradar.md](https://trustmrr.com/startup/gigradar.md)):

| Jan | Feb | Mar | Apr | May | Jun | Jul | Aug | Sep | Oct | Nov |
|---|---|---|---|---|---|---|---|---|---|---|
| $131,714 | $149,518 | $155,698 | $153,187 | $153,210 | $124,051 | $136,139 | $125,558 | $135,515 | **$69,010** | **$78,871** |

- Last 12 months: $1,536,321.
- 30-day profit margin: 30%.
- Profile (self-reported): pricing "$129–$999/mo", team "2–5 people", "Bootstrapped", "30%+ payments received off stripe".

---

## 3. Choosing the three competitors

| # | Competitor | Type | Why it was chosen |
|---|---|---|---|
| 1 | **GigRadar** | Upwork, agencies, global | Verified TrustMRR revenue (memo requirement R4). Same job ("be first to reply"). Shows the economics and limits of the model. |
| 2 | **Golubin bot** | Telegram chats → orders for CIS freelancers | The most visible direct competitor: website, blog, public price list, a legal entity, running since about 2021. |
| 3 | **GetClient** | Telegram chats → orders for CIS freelancers | The direct competitor with the largest visible audience: 47K-subscriber channel, users reporting 2–3 years of use. |

**Considered and not selected** (they are covered as substitutes or emerging threats in [section 6](#6-substitutes-status-quo-and-emerging-entrants)):

- TGStat Alerts: the most mature keyword monitor, but a PR and brand-monitoring tool.
- LeadScanner, ФайндЛид and other keyword lead tools: horizontal products, not built for freelancers.
- Лидопад, Flexta, freelance.tg and AxonLeads: newer or with little public data.
- Freelance exchanges: Kwork, FL.ru and others.

---

## 4. Competitive teardowns

### 4.1 GigRadar ([gigradar.io](https://gigradar.io/))

**1. Target audience**

- **Upwork agencies.** The page title is "AI Agent for Upwork that Generates Leads for Agencies". It claims "over 500 Upwork agencies" and "4,000+ companies" (self-reported). [gigradar.io](https://gigradar.io/)
- **An agency profile is required:** "you are required to have an agency profile to use GigRadar". [gigradar.io](https://gigradar.io/) (FAQ)
- **Solo freelancers are excluded.** A competitor's review (UpHunt) quotes a GigRadar blog post as saying the product is not for "solo freelancers under $5K/month" because "the unit economics don't work yet". I could not find the original post. [uphunt.io](https://uphunt.io/blog/gigradar-review-2026)

**2. Value proposition**

- "Your AI Agent" for Upwork: "AI-powered bidder, real-time job feed alerts", conversion analytics and profile optimization. [gigradar.io](https://gigradar.io/)
- Speed claim: "over 400 proposals within the first 10–15 minutes after a job is posted". [gigradar.io](https://gigradar.io/)

**3. Core functionality**

- **Filtering:** an "Anti Spam System" against fake jobs, and a "Self-Learning AI Filter" the user trains by sorting jobs. [gigradar.io](https://gigradar.io/)
- **Alerts:** unlimited real-time job alerts at 0 credits, delivered via Slack and Telegram. [gigradar.io/pricing](https://gigradar.io/pricing)
- **Auto-bidding:** AI proposals, with the model chosen per proposal. [gigradar.io/pricing](https://gigradar.io/pricing)
  - Proposals are submitted through **GigRadar's own Upwork Business Manager account**: "Proposals submit from our BM, not from the agency's own account." [gigradar.io/blog/upwork-auto-bidding-bot](https://gigradar.io/blog/upwork-auto-bidding-bot)
- **CRM and analytics:** master inbox, follow-ups, deal pipeline, analytics. [gigradar.io/pricing](https://gigradar.io/pricing)
- **Integrations:** HubSpot, Google Calendar, webhooks, API and MCP. [gigradar.io/pricing](https://gigradar.io/pricing)

**4. Pricing** ([gigradar.io/pricing](https://gigradar.io/pricing))

| Plan | Price | Includes |
|---|---|---|
| Start | $129/mo, or $1,188/yr | 125 credits per month (they don't roll over), 1 profile, AI filter and proposals, alerts, CRM. 7-day trial, **card required**. |
| Unlimited | $499/mo | Unlimited credits and profiles, a personal manager, API and MCP |
| Agency · Lifetime | $2,497 one-time | 6,000 credits that never expire, 2 profiles |

- Proposals cost 2–11 credits depending on the AI model.
- **Upwork's own costs come on top:**
  - **Agency Plus, $19.99/mo, is required:** "Without this membership, you will not be able to add a Business Manager". [help.gigradar.io](https://help.gigradar.io/en/articles/9077018-i-don-t-have-an-agency-plus-membership-do-i-need-to-have-this-for-my-agency-and-why) (article dated 2024-03-15). The price is from [upwork.com/resources/agency-plus](https://www.upwork.com/resources/agency-plus) *(snippet)*.
  - **Connects:** about 6–16 per proposal at $0.15 each. [aiproposer.com](https://aiproposer.com/learn/upwork-connect-price-2026)
- **ESTIMATE, cost per proposal on Start:**
  - 125 credits ÷ 2.5 credits per proposal = 50 proposals.
  - $129 ÷ 50 = $2.58 of GigRadar fee per proposal.
  - Plus $0.90–2.40 of Connects ≈ **$3.5–5.0 per proposal**, plus $19.99/mo for Agency Plus.

**5. Onboarding friction (high)**

- **Upwork side:** create an Upwork agency → buy Agency Plus → invite GigRadar's Business Manager with the "agency manager" role. The help center has separate articles for finding the BM ID and for an inactive "Invite" button. [help.gigradar.io](https://help.gigradar.io/en/articles/6622579-how-to-connect-your-agency-to-gigradar-io)
- **Trial:** requires a card. [gigradar.io/request-trial](https://gigradar.io/request-trial)
- **Reviews about onboarding** ([Trustpilot, 1★](https://nl.trustpilot.com/review/gigradar.io?stars=1)):
  - "I was promised a next day onboarding call by the sales person" (Sep 2026)
  - "took 4 weeks to deliver!" (Oct 2026)

**6. Retention hooks**

- CRM and master inbox: the user's Upwork conversations and pipeline live inside GigRadar.
- A filter trained on the user's own decisions.
- Annual plans (−23%) and lifetime plans; "Pause anytime".
- A dedicated manager.
- Upwork Academy (60+ lessons) and a community and conferences.
- Sources: [gigradar.io/pricing](https://gigradar.io/pricing), [gigradar.io/community](https://gigradar.io/community)

**7. Unit economics**

- **Verified on TrustMRR:** MRR $71,432; 293 subscriptions; $6.05M all-time; 30% margin; 4,457 visitors in 30 days.
- **ESTIMATE, ARPU:** $71,432 ÷ 293 ≈ **$244 per Stripe subscription per month**.
- **ESTIMATE, total MRR:** if Stripe is at most 70% of revenue ("30%+ off Stripe"), total MRR is at least ≈ $102k.
- **Founder claim:** "$2.5M ARR" (undated, self-reported). [gigradar.io/blog/about](https://gigradar.io/blog/about) Stripe shows $1.54M over the last 12 months, about $2.2M if divided by 0.7, so the claim is not confirmed.
- **Health signals:** revenue roughly halved in Oct–Nov 2026, and the company was listed for sale on 2026-12-02.

**8. Real user complaints**

- **Trustpilot overall:** TrustScore 4.4 from 213 reviews; 90% are 5★ and 8% are 1★. [nl.trustpilot.com/review/gigradar.io](https://nl.trustpilot.com/review/gigradar.io?stars=1)
- **1★ quotes from the same page.** They were extracted automatically; check the wording on the page before reusing them.
  - **Billing:** "They continued to charge my card even after I thought I had cancelled." (Dec 2026)
  - **Results:** "Gig Radar didn't worked for me. I tried it 2 times." (Jul 2026)
  - **Ban risk:** review title "Your Upwork account is on risk if you use any Auto Bidding Tool like GigRadar" (Jul 2026)
  - **Spam outreach:** "Have been spamming my email even though I never opted into any from them." (Nov 2026)
  - **Older than 12 months:**
    - "Gigradar secured only one project during this whole time." (Oct 2025)
    - "there is no way to remove the card once added." (May 2025)
- **Upwork's stance on automation:**
  - An Upwork help article says bots include third-party services, and that "even if the tool says it was created for Upwork, it doesn't mean it's allowed, approved, or endorsed by us". Penalties range up to a permanent block. [support.upwork.com](https://support.upwork.com/hc/en-us/articles/43342677368467-Use-bots-and-other-automation-properly) *(snippet)*
  - GigRadar's own blog admits that tools which submit "without a human action for each send" count as bots. [gigradar.io/blog/upwork-auto-bidding-bot](https://gigradar.io/blog/upwork-auto-bidding-bot)
- G2 and Capterra pages: not found. Product Hunt page: 404. Reddit: not accessible.

**9. Unmet needs**

- **Solo freelancers are priced out.** It takes $129/mo plus $19.99 for Agency Plus plus Connects, and an agency profile.
- **Users want alerts without the risk of a platform ban.** Auto-submit is what draws ToS enforcement.
- **Onboarding friction:** no demo call, no handing over account access, no card-gated trial.
- **Trustworthy billing:** easy cancellation and removable cards.

---

### 4.2 Golubin bot ([golubinbot.ru](https://golubinbot.ru/), [@golubin_bot](https://t.me/golubin_bot))

**1. Target audience**

- Freelancers and small agencies in 50+ niches: SMM, targeting, websites, design, SEO, context ads, legal, accounting, marketplaces. [golubinbot.ru](https://golubinbot.ru/)

**2. Value proposition**

- «Больше не нужно искать заявки по чатам и сайтам, все они собраны в одном месте» ("No more hunting for requests across chats and sites; they're all in one place"). [golubinbot.ru](https://golubinbot.ru/)
- «Тебе остается только написать и договориться» ("All you have to do is write and close the deal"). [golubinbot.ru](https://golubinbot.ru/)
- «Golubin bot - клиенты в один клик» ("Golubin bot: clients in one click"). [t.me/golubin_channel](https://t.me/golubin_channel)

**3. Core functionality**

- **Sources:** Telegram only. The coverage claims contradict each other:
  - «десятки чатов, каналов и площадок» ("dozens of chats, channels and platforms"), [golubinbot.ru](https://golubinbot.ru/);
  - «более 300 000 Telegram-чатов» ("over 300,000 Telegram chats"), [golubinbot.ru/blog/o-servise-golubin-bot](https://golubinbot.ru/blog/o-servise-golubin-bot/).
- **Filtering:** the user picks a category («направление», "direction") and can add minus-words. The bot deduplicates and removes spam. Plans include «ручная постмодерация» ("manual post-moderation") and adding your own chats. Matching against a free-text description or with AI is not described. [golubinbot.ru/blog/stoimost-podpiski-golubin-bot](https://golubinbot.ru/blog/stoimost-podpiski-golubin-bot/)
- **Volume:** «до 100 сообщений в день» per category ("up to 100 messages a day"). [golubinbot.ru](https://golubinbot.ru/)
- **Latency:** «свежие заявки прилетают в Telegram за минуты после публикации» ("fresh requests reach Telegram within minutes of being posted"). [setka.ru](https://setka.ru/posts/0197215e-bb3a-40d3-8f38-7a57a947517b) (30 May 2025)
- **Delivery:** Telegram bot only. No web app or email alerts were found.
- **Extras:** analytics, Google Sheets export (12-month plan), pause, a referral program.

**4. Pricing** ([golubinbot.ru/blog/stoimost-podpiski-golubin-bot](https://golubinbot.ru/blog/stoimost-podpiski-golubin-bot/))

- **Each category is paid for separately:** «Каждая категория оплачивается отдельно» ("Each category is paid for separately").

| Term | Price | Per month |
|---|---|---|
| 1 month | 2,190 ₽ | 2,190 ₽ (≈ $26) |
| 3 months | 5,980 ₽ | 1,993 ₽ |
| 6 months | 11,190 ₽ | 1,865 ₽ |
| 12 months | 20,990 ₽ | 1,749 ₽ |

- **Trial:** 3 days per category with a promo code. [golubinbot.ru](https://golubinbot.ru/)

**5. Onboarding friction (low, but coarse)**

- Steps: open the bot → choose a category → answer «ДА» ("yes") to the promo-code prompt → enter the code → orders start arriving. That is about four taps. [golubinbot.ru](https://golubinbot.ru/)
- The trade-off is coarse matching. A 2024 reviewer couldn't set up landing pages built on Tilda's Zero Block («лендинги на зерокоде») under the websites category. [vc.ru](https://vc.ru/id3741316/1365575-sravnenie-botov-po-poiska-zakazov-dlya-frilanserov)

**6. Retention hooks**

- Long-term plans: up to about −20% per month on the annual plan.
- Pause, analytics and export.
- A referral program.
- A sales consultation with the founder on the 12-month plan.

**7. Unit economics and traction**

- **User claims contradict each other (all self-reported):**
  - "500+" freelancers and "over 60,000 entrepreneurs" on [golubinbot.ru](https://golubinbot.ru/);
  - "80.000+ пользователей ежедневно" ("80,000+ users daily") on [t.me/golubin_channel](https://t.me/golubin_channel).
- **Channel reality check:** 3,546 subscribers and an average post reach of **10 views**. [telemetr.me](https://telemetr.me/content/golubin_channel) That does not fit tens of thousands of daily users.
- Revenue: not found. Run by a sole proprietor (ИП) since about 2021.
- **ESTIMATE (illustrative only):** 500 users × 2,190 ₽ ≈ 1.1M ₽/month, if the "500+" claim is accurate.

**8. Real user complaints** (independent vc.ru reviews; no Otzovik or forum threads found; the official VK reviews thread could not be opened)

- «Цена зашкаливает» ("The price is off the charts"). The same review also notes spam and «левые сообщения» ("irrelevant messages"). [vc.ru, 2023](https://vc.ru/marketing/650818-obzor-botov-v-telegram-dlya-poiska-klientov-na-target-i-smm)
- «Отсутствие понятных и гибких настроек» ("No clear, flexible settings"). [vc.ru, 2024](https://vc.ru/id3741316/1365575-sravnenie-botov-po-poiska-zakazov-dlya-frilanserov)
- «Заказы идут как спам с телеграм чатов» ("Orders come through like spam from Telegram chats"). Same source.
- Golubin's own blog concedes: «высокая конкуренция в популярных нишах» ("high competition in popular niches"). [golubinbot.ru/blog](https://golubinbot.ru/blog/luchshie-telegram-boty-dlya-avtomaticheskogo-poiska-zakazov-v-2025-godu/)

**9. Unmet needs**

- Matching finer than a category: stack, sub-niche, budget.
- Less spam.
- One price for a multi-skill freelancer.
- Honesty about sources and audience.
- Delivery outside Telegram.

---

### 4.3 GetClient ([getclient.xyz](https://getclient.xyz/), [@GetClient_TG_bot](https://t.me/GetClient_TG_bot), channel [@GetClient](https://t.me/getclient))

**1. Target audience**

- Freelancers in about 16 niches (2023 count): targeting, SMM, context ads, design, websites, software development, SEO, Avito and others. [vc.ru](https://vc.ru/marketing/650818-obzor-botov-v-telegram-dlya-poiska-klientov-na-target-i-smm)

**2. Value proposition**

- «мониторит тысячи телеграм-чатов, сам находит заказы, фильтрует их и присылает в личные сообщения» ("monitors thousands of Telegram chats, finds orders itself, filters them and sends them to your DMs"). [getclient.xyz](https://getclient.xyz/) *(snippet)*
- Site title: «Бот для поиска фриланс заказов» ("a bot for finding freelance orders").

**3. Core functionality**

- Parses requests from Telegram freelance chats.
- **Filtering:** by category only. Each niche is a separate subscription, with per-niche bot variants. [t.me/s/GetClient_reviews](https://t.me/s/GetClient_reviews)
- The free channel re-posts a sample of leads with a «Связаться с автором» ("Contact the author") link. [t.me/s/GetClient](https://t.me/s/GetClient)
- Latency claims: not found.

**4. Pricing**

- 1,160 ₽/month for targeting + SMM (2023). The reviewer: «Как по мне - дороговато» ("Too pricey, if you ask me"). [vc.ru](https://vc.ru/marketing/650818-obzor-botov-v-telegram-dlya-poiska-klientov-na-target-i-smm)
- «от 790₽/мес.» ("from 790 ₽ a month") in a 2025 roundup written by competitor Golubin. [golubinbot.ru/blog](https://golubinbot.ru/blog/luchshie-telegram-boty-dlya-avtomaticheskogo-poiska-zakazov-v-2025-godu/)
- Current official price list: not found.
- Trial: 3 days.

**5. Onboarding friction (low)**

- Choose a category → 3-day trial.
- In 2023, the user had to message the admin manually after paying. [vc.ru](https://vc.ru/marketing/650818-obzor-botov-v-telegram-dlya-poiska-klientov-na-target-i-smm)

**6. Retention hooks**

- **Free channel as the top of the funnel** (47K subscribers). Every post ends «Больше вакансий тут 👉 @GetClient_TG_bot» ("More vacancies here").
- A users' chat.
- A reviews channel that gives a free day of use in exchange for a review. [t.me/s/GetClient_reviews](https://t.me/s/GetClient_reviews)

**7. Unit economics and traction**

- **Channel:** 47,318 subscribers, 10,896 posts, average reach about 150 views per post over the last 6 posts. [telemetr.me](https://telemetr.me/content/GetClient)
- **The channel also sells ads,** including ads for "income courses". [t.me/s/GetClient](https://t.me/s/GetClient)
- **Maturity:** users write «пользуюсь более 3-х лет» ("I've been using it for over 3 years") and «За эти два года я покупала доступ с нескольких аккаунтов» ("Over these two years I've bought access for several accounts"). [t.me/s/GetClient_reviews](https://t.me/s/GetClient_reviews)
- User counts, revenue and legal entity: not found.

**8. Real user complaints**

These come from GetClient's own reviews channel, so they are selection-biased; even there, users name the gaps.

- «нет нормальных фильтров под свой стек (React/Vue/PHP и т.д.)» ("no proper filters for your stack (React/Vue/PHP, etc.)"). [t.me/s/GetClient_reviews](https://t.me/s/GetClient_reviews)
- «большой процент отправленных сообщений просто висят, так как конкуренция не маленькая» ("a big share of the messages I send just hang there; the competition is serious"). Same source.
- «Иногда в ленте попадается мусор, поэтому приходится немного листать» ("Sometimes junk gets into the feed, so you have to scroll a bit"). Same source.
- «качество заявок бывает разным. Некоторые предложения имеют заниженные бюджеты или неопределенные требования» ("request quality varies; some offers have lowball budgets or vague requirements"). [t.me/s/GetClient_reviews?before=185](https://t.me/s/GetClient_reviews?before=185)
- The vc.ru reviewer's list of cons: price, a short trial, paying per category, a limited number of source chats. [vc.ru](https://vc.ru/marketing/650818-obzor-botov-v-telegram-dlya-poiska-klientov-na-target-i-smm)

**9. Unmet needs**

- Matching by stack and skill.
- A budget filter.
- Signals of a lead's freshness and of competition for it.
- Self-serve payment.
- One subscription for several skills.

---

## 5. Comparison matrix

| | GigRadar | Golubin bot | GetClient | **Peekora (approved concept)** |
|---|---|---|---|---|
| Market | Upwork, global, English | Telegram chats, CIS, Russian | Telegram chats, CIS, Russian | Telegram chats, CIS, Russian |
| Payer | Agencies | Freelancers and small agencies | Freelancers | Freelancers and small studios |
| Matching | Self-learning filter + anti-spam | Category + minus-words + manual moderation | Category | **Plain-language description → LLM check, with a reason for every match** |
| Delivery | Slack, Telegram, web app | Telegram bot | Telegram bot | **Web app (no Telegram needed) + email + Telegram bot / Mini App** |
| Price | $129–499/mo + Upwork fees | 2,190 ₽/mo **per category** | from 790 ₽/mo **per category** | **$10 (≈ 833 ₽)/mo for everything** |
| Onboarding | Agency + Agency Plus + BM invite, card for trial | about 4 taps | about 2 taps | Email or Telegram sign-in + one description |
| Feedback loop | Training the filter by sorting jobs | Minus-words | None found | 👍/👎 on every notification |
| Verified traction | $71k MRR (Stripe), falling | Contradictory claims; channel reach about 10 | 47K-subscriber channel | None yet |

---

## 6. Substitutes, status quo and emerging entrants

### 6.1 Keyword monitoring of Telegram chats (substitutes)

- **The market is saturated.** A vendor-written comparison lists **34 services** with prices as of 6 Oct 2026. [mpleads.ru](https://mpleads.ru/servisy-monitoringa-telegram-chatov/)
- **TGStat Alerts** ([@TGAlertsBot](https://t.me/TGAlertsBot)): the most mature of them.
  - Keywords only, with morphology, minus-words and source filters.
  - Coverage: TGStat's index of public chats and channels.
  - Claimed latency: "~7 секунд" ("about 7 seconds"), [tgstat.com/fa/alerts](https://tgstat.com/fa/alerts) *(snippet)*.
  - Price: **1,050 ₽/month per topic**, [tgstat.ru/alerts](https://tgstat.ru/alerts) *(snippet)*.
  - **22,369 monthly users** on the bot's t.me page.
  - Positioned for brands and PR, not for finding leads.
- **LeadScanner** ([leadscan.ru/alerts](https://leadscan.ru/alerts)):
  - "Фрилансер" ("Freelancer") plan at 990 ₽/mo for 5 chats and 50 keywords; the user supplies the chats. Chat packs cost 650–10,990 ₽.
  - Its 2021 beta reported **about 60% relevance, about 80% after tuning** (self-reported). [vc.ru](https://vc.ru/301551-kak-ya-ishu-lidy-v-telegram)
- **ФайндЛид** ([find-lead.ru](https://find-lead.ru/)): keywords, then an AI check of each candidate message. 3,000 ₽ per 30 days, with metered AI checks.
- **Noise is the category's known weakness:**
  - «заваливают вас уведомлениями по ключевым словам, не учитывая контекст сообщения» ("they flood you with keyword notifications without considering the message's context"), and «ваш мессенджер превращается в помойку» ("your messenger turns into a garbage dump"). [vc.ru, May 2026](https://vc.ru/links/2907529-luchshie-telegram-boty-dlya-poiska-zakazov-frilanseram) The author promotes a competitor (Лидопад), so the source is partisan.
  - One custom-built case: «Из 554 записей за неделю строгий отбор пропустил 39» ("of 554 posts in a week, strict filtering let 39 through"). [workspace.ru](https://workspace.ru/cases/bot-sledit-za-chetyrmya-lentami-zakazov-iz-554-zapisey-za-nedelyu-do-cheloveka-doshlo-39/)

### 6.2 Emerging entrants that target the same freelancers

| Product | What it claims | Price | Source |
|---|---|---|---|
| **freelance.tg** (@freelance_tgbot) | «агрегатор заказов из 100+ источников с ИИ» ("an order aggregator from 100+ sources, with AI"): exchanges plus Telegram, delivered via bot + Mini App + website. **Closest in shape to Peekora.** | Not found | [t.me/freelance_tgbot](https://t.me/freelance_tgbot) (the website failed TLS verification) |
| **AxonLeads** (@axonleadsbot) | 290+ Telegram chats + RSS, 59 niches, keywords + AI lead scoring | **Free** | [axonleads.ru](https://axonleads.ru/blog/freelance-bez-birzh-2026) |
| **Лидопад** (@LeadoPad_bot) | «Автоматический поиск заказов для фрилансеров в Telegram» ("Automatic search for freelance orders in Telegram"), 12 categories | 149 ₽ for the first month, then **449 ₽/mo** | [lidopad.online](https://lidopad.online/) |
| **Flexta** (@Flextabot) | «умные алгоритмы» ("smart algorithms") + manual moderation | 1,490 ₽/mo | [flexta.ru](https://flexta.ru/) |
| FFast_freelance_bot | A Gemini AI filter | Not found | [tgreef.com](https://tgreef.com/31180-ffast_freelance_bot.html) *(snippet)* |
| Open source | Telethon + LLM freelance bots | Free (DIY) | [github.com/Valorin777/freelance-bot](https://github.com/Valorin777/freelance-bot) |

### 6.3 Status quo: freelance exchanges

- **Habr Freelance closed on 28 Feb 2025.** [habr.com/p/886798](https://habr.com/p/886798/)
- **Kwork:**
  - 15,000+ projects a month.
  - Competitive categories average 54–92 responses per project.
  - Source: [vc.ru, Dec 2025](https://vc.ru/kwork/2673657-rynok-frilansa-2025-itogi-ot-kwork)
- **Paid responses elsewhere:**
  - FL.ru: free only on projects marked "for everyone"; other projects need paid packages.
  - Freelance.ru: 500 ₽ for 10 responses, up to 3,500 ₽ for Pro.
  - Source: [elama.ru](https://elama.ru/blog/40-frilans-birzh-polnyy-gid-po-poisku-zakazov-v-2026-godu/)
- Official Telegram alerts from the exchanges: not found.

### 6.4 General AI assistants

None of them can read Telegram group chats.

- **ChatGPT scheduled tasks:** at most hourly on paid plans; tasks can only search the web. [help.openai.com](https://help.openai.com/en/articles/10291617)
- **Grok Automations:** no hourly schedule. [grok.com/news/grok-automations](https://grok.com/news/grok-automations)
- **Google Alerts:** has no Telegram source. [support.google.com](https://support.google.com/alerts/answer/175925)

---

## 7. Market signals

- **No primary survey gives the share of CIS freelancers who get orders from Telegram.** A widely repeated "46%" figure has no traceable source.
- **What the available surveys say:**
  - National Freelancers' Guild (Nov 2025; respondents work mainly through exchanges): exchanges 68%, word of mouth 17%, self-promotion 15%. [source](https://xn----8sbgbfirbb0aezowfo9bxjnc.xn--p1ai/post/frilans-v-2025-vremya-professionalov-i-ustoychivyh-praktik--143)
  - A 2023 poll of 287 engineering designers: «в профильных чатах в Telegram ищут подработку около 14%» ("about 14% look for side work in professional Telegram chats"). [muratovbim.pro](https://muratovbim.pro/blog/opros-udalyonnoe-proektirovanie-i-frilans/)
  - **So the memo's source rule (decide from the first 5–8 interviews) is still the only way to confirm Telegram as the source.**
- **Willingness to pay is shown by behaviour, not surveys:**
  - users paying GetClient for 2–3 years;
  - per-category prices of 790–2,190 ₽;
  - exchange response packs of 500–3,500 ₽.
- **Telegram in Russia:**
  - Roskomnadzor confirmed throttling on 10 Feb 2026. [RBC](https://www.rbc.ru/technology_and_media/10/02/2026/698afe729a79470c08a17b91)
  - Proxy blocking intensified on 29 Nov 2026. [securitylab.ru](https://www.securitylab.ru/news/584861.php)
  - Mass outages on 8–9 Dec 2026. [techora.ru](https://techora.ru/news/v-rossii-proizoshel-massovyy-sboy-telegram-2026-12-09)
  - MAX reports more than 90M daily users (2 Oct 2026). [iphones.ru](https://www.iphones.ru/1390372)
  - Some lead tools (Чатолов) already monitor MAX and VK. [chatolov.com](https://chatolov.com/) *(snippet)*
- **Telegram rules for apps:**
  - The API Terms (§1.5) restrict using Telegram data for AI and allow Telegram to cut API access (§4). [core.telegram.org/api/terms](https://core.telegram.org/api/terms)
  - **Correction (2026-12-12): the ban is broader than training.** Telegram's content licensing terms say: "Telegram firmly prohibits the scraping, indexing, harvesting, aggregation or use of data obtained from its platform to train, fine-tune, validate or otherwise engage in the development, enhancement, benchmarking or **deployment** of artificial intelligence, machine learning models and similar technologies." The same terms also say: "Access to user-generated content for any purpose other than ordinary, legitimate, and intended use of the Telegram platform as its user is prohibited." [telegram.org/tos/content-licensing](https://telegram.org/tos/content-licensing)
  - Exceptions require "explicit, informed, affirmative and continued consent" from all relevant users, limited to the specific chat.
  - **Consequence:** the memo's core mechanism (reading many chats through MTProto, then running embeddings and an LLM check) conflicts with these terms. Competitors that parse chats (section 6) carry the same risk. This is a platform-terms risk, not a technical one. It is recorded here for the owner's decision and does not change the approved memo.
- **Payment provider rules:** Polar's Acceptable Use Policy (effective 1 Oct 2026) lists "lead generation", "Job boards" and "Services to circumvent the rules, paywalls or terms of other services" among prohibited categories, and "Marketing & outreach tools" among those that need closer review. [polar.sh/legal/acceptable-use-policy](https://polar.sh/legal/acceptable-use-policy) Whether Polar would accept Peekora is not confirmed.

---

## 8. Peekora's competitive positioning

**Positioning statement.** For Russian-speaking digital freelancers in the CIS who lose orders because they see them too late or drown in irrelevant ones, Peekora finds orders in Telegram chats that match **what you actually do, described in your own words**. It explains why each one matches and sends it instantly to the browser, email or Telegram, for one price of $10 a month for all your skills.

**Where Peekora differs, based on the evidence:**

| Competitor weakness (sourced above) | Peekora's answer (already in the approved concept) |
|---|---|
| Category-only matching; «нет нормальных фильтров под свой стек» ("no proper filters for your stack") | Matching against a plain-language description, including exclusions ("no 'work for a review'"). The parsed criteria are shown to the user for confirmation. |
| Spam and junk in the feed; keyword noise | An LLM check with a one-line "why it matches", plus 👍/👎 on every notification |
| Pricing per category (2,190 ₽ × N) | One price for all skills, about 833 ₽ |
| Telegram-bot-only delivery | Works in a normal browser with email; Telegram is optional |
| Contradictory traction claims, unclear sources | Room for transparency (see the idea list in section 10) |
| GigRadar: agency-only, $129+, ban risk from auto-submit | No auto-submit: the human replies. Solo-friendly price. |

**Where Peekora is not differentiated, and what has to be proven:**

- **"AI filtering" as a claim:** freelance.tg, AxonLeads (free) and ФайндЛид already say it. Peekora's edge has to be **measured precision**: the share of 👍 compared with the users' current bot.
- **Coverage:** incumbents claim from "thousands" to "300,000" chats. Peekora starts with 30–50 selected chats. The pitch is "fewer, better" and must hold up in the 👍 rate and in order volume per user.
- **Price:** Лидопад costs 449 ₽ and AxonLeads is free. Peekora is not the cheapest, so it has to win on precision and convenience, not price.
- **Speed:** competitors claim "minutes". The memo's target of under 2 minutes in Telegram matches them but does not beat them.

**Segment to win first:** multi-skill digital freelancers whose work does not fit one category. Examples are developers with a specific stack (React/Vue/PHP) and designers working in a specific niche. These are the users the category bots serve worst, judging by their complaints.

---

## 9. KILL/CONTINUE criteria check

The memo's criteria, by Thu 17 Dec 2026 23:59, are to continue only if **both** hold:

- at least 6 of 20 external users paid $10;
- at least 70% of rated notifications got 👍, with at least 50 rated.

| Criterion | What the evidence says | Verdict |
|---|---|---|
| **≥6 of 20 paid $10 (30%)** | Freelancers already pay 449–2,190 ₽ a month for this job, some for years. $10 ≈ 833 ₽ is at the low end of paid competitors and inside the $8–24 "alerts only" floor seen on Upwork. The bar is high for an ordinary trial-to-paid conversion, but the pilot users come from interviews, so the bar is a deliberately strict test. A free competitor (AxonLeads) and a 449 ₽ one (Лидопад) can pull price expectations down. Payment at $10 therefore also tests whether the differentiation is worth more than the cheaper options. | **Valid, keep as is.** |
| **≥70% 👍 on ≥50 rated** | The only public relevance figure for keyword monitoring is LeadScanner's self-reported 60%, rising to 80% after tuning (2021). Strict filtering in a custom case let through 7% of posts (39 of 554). Noise is the top complaint about incumbents. A 70% 👍 rate is above the keyword baseline and below "tuned", a meaningful bar for "better than what they use". 50 ratings from 20 users over 3–4 days is about 0.7 ratings per user per day; that is plausible but depends on order volume per niche. | **Valid, keep as is.** Risk: low order volume in some niches could leave fewer than 50 ratings, so track rated notifications daily from 14 Dec. |
| **Fallback: the other side of the market (clients pay)** | No data was found either way. All verified revenue (GigRadar, Bazzly, InstantAlert) comes from the side that receives the alerts. | **Unchanged.** No evidence supports or rejects it. |
| **Pivot trigger: the source rule** | No survey confirms Telegram's share as an order source. Exchanges dominate in the surveys of exchange users. | **Unchanged and still critical.** The interviews remain the deciding evidence. |

**Conclusion:** the research does not invalidate the criteria and does not require changing them. Two optional additions are proposed in section 10 for the owner's decision.

---

## 10. Proposed changes for the owner's approval

Nothing below has been applied to the approved memo or the concept.

**A. Factual corrections to the memo.** These are recommended because the facts changed or were wrong.

1. **GigRadar:** the memo says "$72.1k MRR". Now: $71.4k MRR, but monthly Stripe revenue fell about 49% from Sep to Oct 2026, and the company has been **listed for sale since 2 Dec 2026** at $500k (0.6x). The memo mentions only DirectRoles as being for sale.
2. **"Russian-language bots match keywords only. LLM versions exist only as hobby open-source projects."** This is outdated. AxonLeads, freelance.tg, FFast_freelance_bot and ФайндЛид advertise AI filtering. Description-based matching was still not found.
3. **Competitor table "Keyword-based Telegram monitoring bots (e.g. Searcher)".** "Searcher" was not found to exist. Replace it with Golubin bot and GetClient as the direct competitors and keep TGStat Alerts as a substitute.
4. **Bazzly:** the memo says $47.5k. Now $47.9k MRR, $60.3k over the last 30 days. Minor.

**B. Optional additions to the plan and criteria.** These change the approved plan, so the owner decides.

1. **Competitor benchmark in interviews and onboarding.** Ask "what do you use and pay for now (bots, exchange packages)?" This turns the 👍 rate and payment into "better than X" evidence.
2. **A qualitative condition for CONTINUE.** "At least half of the paying users say Peekora is more precise than what they used before." This makes the criterion stricter, so it needs approval.
3. **Watch the share of users in Russia.** If Telegram is fully blocked in Russia before 17 Dec, record it as an external factor in the KILL/CONTINUE report rather than as a product failure.

**C. Ideas found in the research.** These are not proposed for the 17 Dec wedge.

- A public list of the chats Peekora reads, as a transparency differentiator.
- A "how many others got this lead" competition signal.
- A budget filter as a separate field.
- MAX as a future source.

---

## 11. Limitations

- **Most CIS competitor data is self-reported** and often contradictory. No revenue figures exist for Golubin bot, GetClient or the other CIS bots.
- **Few independent user reviews exist for CIS bots.** The GetClient quotes come from its own reviews channel, which is selection-biased.
- **Blocked sources:** tgstat.ru, habr.com, upwork.com, Reddit and VK. Facts from these are marked *(snippet)* or omitted.
- **TrustMRR shows Stripe only.** GigRadar says over 30% of its payments are outside Stripe.
- **Trustpilot quotes were extracted automatically.** Verify the wording on the page before using them publicly.
