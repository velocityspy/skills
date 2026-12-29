# VelocitySpy skills

Ask your AI what to sell, wherever you sell (a Shopify store, your own site, cash on delivery, TikTok Shop), and get an answer from measured data instead of a guess.

On its own, an AI cannot see what is moving on TikTok today. We asked Claude for a product to sell ten times: it gave six different products, and said ten times out of ten that it could not see live TikTok Shop data. Connected to VelocitySpy, it gave the same product four times out of four (23 December 2026, [the test](https://velocityspy.com/connect-ai/)).

VelocitySpy tracks TikTok product videos and TikTok Shop listings. It measures how many views each video gains per hour, how many creators post a product, which shops sell it, at what price, and how many units a day. You do not need a TikTok Shop: TikTok is where the demand is measured, and you sell the product where you want.

## What is inside

- **find-winning-products**: a skill that tells your AI how to judge a product. Is it one lucky video or a real wave? Is it still rising? What could go wrong?
- **The VelocitySpy connector**: gives your AI the numbers, and the same method through a tool, so it works in every AI app. Read only.

You need a VelocitySpy account. [The free one](https://app.velocityspy.com/signup) is enough to start, no card.

## Install

**Claude, on the web or in the app.** On a computer, press [Add to Claude](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=VelocitySpy&connectorUrl=https%3A%2F%2Fapi.velocityspy.com%2Fai): Claude opens with the name and address filled in. Confirm, sign in to VelocitySpy and press Allow. Nothing to download, and the connector brings the method with it. By hand: [the steps](https://velocityspy.com/connect-ai/).

**Claude Code.** Two commands bring both:

    /plugin marketplace add velocityspy/skills
    /plugin install velocityspy@velocityspy

Then type `/mcp`, choose velocityspy and sign in.

**Cursor, Codex and other agents.**

    npx skills add velocityspy/skills

Then add the connector: [the steps](https://app.velocityspy.com/connect-ai).

**ChatGPT.** Custom connectors are open to Business, Enterprise and Edu: [the steps](https://app.velocityspy.com/connect-ai).

## Then ask

- Find me 3 winning products for TikTok Shop under $30. Which one would you test first?
- What is taking off in pet supplies today?
- Is the herb scissors product still growing, or already over?

## What each plan reads

| | Free | Starter | Pro |
|---|---|---|---|
| Fastest products | top 30 | all | all |
| Product pages | 3 a day | all | all |
| Search | no | yes | yes |
| Shops, prices | first product of the day | yes | yes |
| Units sold, sales per day | first product of the day | no | yes |
| Questions a day | 50 | 200 | 400 |

Pro can be tried free for 7 days: a card is asked, nothing is charged for 7 days, and you can cancel at any time.

When your plan does not show something that matters for the answer, the skill asks your AI to say so once, with the free way to check it by hand, and with the free trial when your account can still start it.

## What it does not do

- It is not real time. Videos are read again and again, and every figure has its date.
- It has no supplier prices and no margins. Check those yourself.
- It does not promise that a product will win. It shows what is moving now.

## Your data

The connector only reads. It receives the question your AI sends to the tool (for example "lamp, under $30"), never your conversation. [Privacy](https://velocityspy.com/privacy-policy/)

Made by [VelocitySpy](https://velocityspy.com). MIT License.
