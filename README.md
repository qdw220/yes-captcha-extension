# YesCaptcha Extension: Auto-Solve reCaptcha & hCaptcha Directly in Your Browser

There's a specific kind of frustration that only people who spend a lot of time on the internet really understand. You're halfway through signing up for something, your clipboard is full, your tabs are piling up — and then a little grid of blurry traffic lights appears on screen. *Click all the squares containing a crosswalk.* You click. It refreshes. You click again. It refreshes *again.* At some point you start wondering if the crosswalk in question even exists.

That's the captcha tax. Everyone pays it. Most people just quietly seethe and move on.

But if you're running any kind of automation workflow, doing research that involves a lot of account registrations, or just someone who's genuinely tired of clicking on fire hydrants — there's actually a smarter way to handle this.

---

## From Irritation to Revelation

It happened to a friend of mine doing some competitive research. She was setting up a batch of test accounts across about fifteen platforms in an afternoon, and she kept getting stopped by reCaptcha walls. By the third platform she'd started narrating her clicks out loud to no one. *"This one. And this one. Is that one? I think that's a part of a bus."*

She eventually typed "auto solve recaptcha chrome extension" into Google, fell down the rabbit hole for twenty minutes, and came back with a simple solution: a browser extension that handles the whole thing for her. She hasn't clicked a captcha grid since.

The extension was the **YesCaptcha assistant** — a Chrome and Firefox add-on that connects to the YesCaptcha solving service and automatically handles reCaptcha V2, reCaptcha V3, hCaptcha, Cloudflare Turnstile, and several other types. You install it, paste in a ClientKey, and it runs silently in the background whenever it detects a captcha on the page.

---

## What's Actually Going On Under the Hood

The YesCaptcha extension is the no-code front end to a broader captcha-solving API. For developers, the full API is available via protocol submission for deeper automation pipelines. But for everyone else — anyone who doesn't want to touch Python or Node.js — the browser extension is how you get the same result with basically zero setup.

Here's the flow:

1. You register an account on YesCaptcha and get a ClientKey
2. You paste that key into the extension settings
3. The extension detects captchas on any page you visit and automatically sends them to YesCaptcha's recognition servers
4. The solution comes back and the captcha is completed for you — usually without you ever seeing the challenge

It runs on a points system. Points are consumed per captcha solved, and different captcha types cost different amounts. New accounts get a small free allocation to start, and you top up from there based on your usage.

👉 [Register for a free account and get your ClientKey](https://yescaptcha.com/i/0WXxe1)

---

## The Captcha Types It Handles

This is where it gets practical. Not all captcha solvers support the same range of challenge types, and the YesCaptcha extension covers a solid spread:

- **reCaptcha V2** — the classic image grid ("select all traffic lights")
- **reCaptcha V2 Enterprise** — the business-tier version used by larger platforms
- **reCaptcha V3** — the invisible scoring system that runs in the background
- **reCaptcha V3 Enterprise** — the enterprise variant of the above
- **hCaptcha** — increasingly common on crypto and web3 platforms
- **Cloudflare Turnstile** — the checkbox or invisible challenge from Cloudflare
- **Cloudflare 5-Second Shield** — the full challenge screen that auto-resolves after a delay
- **FuncCaptcha** — the rotating image challenges (note: protocol interface is currently offline; image classification still works)
- **Image-to-Text** — simple text captchas in image form
- **AWS Captcha** — supported as of version 1.2.0

For most everyday use cases — logging into sites, automated form submissions, research workflows — this list covers what you'll run into. There are some specialized platforms and certain Chinese-market captcha variants that aren't supported, but the documentation has an up-to-date list of those exceptions.

---

## The Installation: Actually Five Minutes

The Chrome version is the main one. You install it from the Chrome Web Store by searching "YesCaptcha assistant" — or by searching for the extension ID `jiofmdifioeejeilfkpegipdjiopiekl` if you want to find it directly.

A Firefox version is also available on the Mozilla Add-ons store (version 0.3.2, updated January 2026), though user volume and reviews are more limited there compared to Chrome.

For Android users, the workaround is Kiwi Browser, which supports Chrome extensions on mobile. The YesCaptcha team has documentation specifically for this setup.

There's also support for fingerprint browsers like BitBrowser — useful if you're running multi-account workflows where each browser profile needs its own configuration.

After installation, the one-time setup is:

1. Open the extension settings (click the icon in your toolbar)
2. Paste your ClientKey into the field provided
3. Optionally configure which captcha types to activate and whether it auto-submits after solving
4. Done

Most people don't need to touch the advanced settings. The defaults handle the common cases well.

👉 [Create your YesCaptcha account here to get your ClientKey](https://yescaptcha.com/i/0WXxe1)

---

## Pricing: Points, Not Subscriptions

YesCaptcha doesn't charge a monthly fee. You buy points, and points get consumed as captchas are solved. The base exchange rate is **1,000 points per 1 Chinese yuan** — and there are discount tiers for larger top-ups.

The extension itself is free. The cost is purely in the solving credits you use.

### Task Type Pricing Comparison

| Task Type | Captcha Type | Points per Solve |
|---|---|---|
| ImageToTextTaskMuggle | Simple image text | 2 pts |
| FunCaptchaClassification | FunCaptcha image recognition | 3 pts |
| ReCaptchaV2Classification | reCaptcha V2 image grid | 6 pts |
| HCaptchaClassification | hCaptcha image recognition | 8 pts |
| NoCaptchaTaskProxyless | reCaptcha V2 (returns token) | 15 pts |
| ImageToTextTaskM1 | Complex image text | 15 pts |
| RecaptchaV2TaskProxyless | reCaptcha V2 (alternate) | 20 pts |
| RecaptchaV2EnterpriseTaskProxyless | reCaptcha V2 Enterprise | 20 pts |
| RecaptchaV3TaskProxyless | reCaptcha V3 | 20 pts |
| RecaptchaV3TaskProxylessK1 | reCaptcha V3 (customized) | 20 pts |
| RecaptchaV3TaskProxylessM1 | reCaptcha V3 (enhanced) | 25 pts |
| RecaptchaV3EnterpriseTaskProxylessK1 | reCaptcha V3 Enterprise (customized) | 25 pts |
| TurnstileTaskProxyless | Cloudflare Turnstile | 25 pts |
| CloudFlareTaskS2 | Cloudflare 5s Shield | 25 pts |
| TurnstileTaskProxylessM1 | Cloudflare Turnstile (enhanced) | 30 pts |
| HCaptchaTaskProxyless | hCaptcha (returns token) | 30 pts |
| FuncaptchaTaskProxyless | FunCaptcha protocol | *Offline* |

To put that in perspective: at 15 points per reCaptcha V2 solve, you'd get roughly 66 solves per yuan of credit. For casual use — say, a few dozen captchas a week — your credits last a very long time.

👉 [Sign up and top up your account to get started](https://yescaptcha.com/i/0WXxe1)

---

## VIP Tiers: The More You Top Up, the Better the Deal

YesCaptcha has a cumulative VIP system. The more you've topped up in total over your account's lifetime, the higher your VIP tier — and each tier comes with a bonus credit percentage added to every subsequent top-up.

| VIP Level | Cumulative Top-Up Required | Bonus on Each Top-Up |
|---|---|---|
| VIP 1 | ¥10 |  [+2% bonus](https://yescaptcha.com/i/0WXxe1) |
| VIP 2 | ¥100 |  [+5% bonus](https://yescaptcha.com/i/0WXxe1) |
| VIP 3 | ¥500 |  [+8% bonus](https://yescaptcha.com/i/0WXxe1) |
| VIP 4 | ¥1,000 |  [+10% bonus](https://yescaptcha.com/i/0WXxe1) |
| VIP 5 | ¥2,000 |  [+15% bonus](https://yescaptcha.com/i/0WXxe1) |
| VIP 6 | ¥3,000 |  [+20% bonus](https://yescaptcha.com/i/0WXxe1) |
| VIP 7 | ¥6,000 |  [+25% bonus](https://yescaptcha.com/i/0WXxe1) |
| VIP 8 | ¥12,000 |  [+30% bonus](https://yescaptcha.com/i/0WXxe1) |

The tier is cumulative — so if you top up ¥1,000 in one shot on your first recharge, you jump straight to VIP 4 and get 10% bonus credits on that very transaction. There's no need to ladder up slowly.

New users who register through a referral link also get access to a starting VIP tier based on the referrer's level — a small but useful head start.

---

## What It Handles Well, and Where It Has Limits

The extension is genuinely good at reCaptcha V2 protocol solving — this is where YesCaptcha has the most volume and the most optimized performance. The extension sends the site key and URL, the server returns the g-recaptcha-response token, and the extension injects it automatically. For most standard platforms, this just works.

hCaptcha handling is solid too, though it has more edge cases. Some hCaptcha implementations use drag verification, canvas clicks, or non-standard challenge variants that have required multiple patch releases to handle correctly — the update log shows a lot of iterative work here.

Cloudflare Turnstile and the 5-second shield are supported, with some reported inconsistency on trickier Cloudflare configurations. The documentation notes this openly, and users dealing with specific Cloudflare-protected sites may want to test before committing to heavy usage.

The FuncCaptcha protocol interface is currently marked as offline. The image classification task for FuncCaptcha still works — useful for environments where you're handling the recognition separately from the submission.

GeeTest, certain platform-specific captchas (some noted around OKX), and a handful of other specialized types are not currently supported.

---

## The Story Ending

My friend still uses the extension. She hasn't had to stare at a traffic light grid in months. She did say the initial points ran out faster than expected on hCaptcha-heavy sites, but once she'd topped up her account she stopped thinking about it at all.

That's probably the best thing you can say about a tool like this: you stop thinking about it. The captcha problem just quietly goes away.

For anyone running automation workflows, doing multi-account research, or just someone who encounters captchas more often than feels reasonable — the YesCaptcha extension is a low-effort, pay-for-what-you-use solution that removes a genuine daily friction point. No subscription lock-in, no complex setup, and the extension itself doesn't cost anything.

👉 [Register now and get your first free points](https://yescaptcha.com/i/0WXxe1)

---

*Customer support is available 9:00 AM – 9:00 PM UTC+8 via WeChat, QQ, WhatsApp, LINE, and Telegram (@yescaptcha_official). Email: yescaptcha@gmail.com*
