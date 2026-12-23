# Build iPhone App With AI: What the Tools Really Cost, What You Get, and How You Actually Publish

Somewhere between the $99 Apple developer fee and the first TestFlight build, most articles about AI app builders run out of specifics. They tell you it's possible — describe an app, watch it get written, ship it — and then stop short of the questions that decide whether you'll still be happy in month three: which tool writes code you can actually own and extend, what the credits really buy, and what Apple still requires from you personally.

This is the whole path, with prices checked against official pricing pages in December 2026, including the parts other reviews skip: credit mechanics, renewal behavior, and the honest reasons you might pick a competitor instead.

## What has actually changed

Describe your app in plain language, and the current generation of builders handles three things that used to require a Mac and months of learning: writing the code, compiling and signing it in the cloud, and uploading it to App Store Connect. You never install Xcode. Testing happens in a browser-based iPhone simulator or on your own phone.

What you can't skip is Apple's side. An Apple Developer Program membership at $99 a year is required for TestFlight and the App Store no matter which tool builds your app. And Apple still reviews every submission itself — the tool uploads, Apple decides. The tool you pick changes how the app gets written and how painful the last mile is. It doesn't change Apple's bar.

## The fork in the road most articles hide

Two different kinds of code come out of these tools, and this choice matters more than any pricing difference.

Swift and SwiftUI is Apple's own stack. Rork, AppNative, OpenV2, and Modaal all build this way. It gives the deepest access to things like home screen widgets, Live Activities, the Dynamic Island, and Apple Watch apps, and it produces an Xcode project a dedicated iOS developer would feel at home in. The trade-off: it's iPhone code. Android means building a second app.

React Native with Expo is Newly's stack. It compiles to a native iOS app — not a website in a shell, which is the category Apple rejects under Guideline 4.2. Apps built this way get the camera, GPS, push notifications, Face ID, Apple Pay, and HealthKit. The same codebase also produces the Android app, and if the AI ever stalls on something, any React Native developer in the world can pick the code up and continue. That's a real safety net most people don't think about until they need it.

Neither approach is better in the abstract. The question is what you're optimizing for, and I'll come back to it in the comparison section with concrete scenarios.

## Newly: the short version

Newly is an AI agent that builds native iOS and Android apps from a chat. You describe what you want, the agent writes React Native and Expo code, checks its own work in a simulator, and when you're ready, sends an iPhone build to TestFlight straight from the conversation. Publishing to the App Store runs through Expo Launch, which handles the build and submission for you.

The code lives in a private repository Newly hosts. You can download it as a ZIP, pull a branch with the Newly CLI, or sync it two ways with a GitHub repository you own. Teams collaborate in real time. Every tier also includes app landing pages with custom domains and human chat support — a support detail worth more than it sounds when an agent has misunderstood you at 11pm.

There's a built-in backend for accounts and data, and hosting it doesn't consume any credits.

## Plans and pricing

Newly has no free plan. A new account starts with 0 credits, and you need a positive balance before the agent will build anything. Every tier includes the same features — the agent, iOS and Android builds, publishing to TestFlight, the App Store, and Google Play, landing pages, domains, and support. The only thing that changes is the monthly credit allowance. The billing docs list the full ladder:

| Plan | Price per month | Credits per month | Where to buy |
| --- | --- | --- | --- |
| Newly Apex | $25 | 100 | [ Start on the $25 plan](https://newly.app/?ref=li1t) |
| Newly Apex | $50 | 200 | [ Get 200 credits](https://newly.app/?ref=li1t) |
| — | $100 | 400 | [ Buy 400 credits](https://newly.app/?ref=li1t) |
| — | $200 | 800 | [ Buy 800 credits](https://newly.app/?ref=li1t) |
| — | $400 | 1,600 | [ Buy 1,600 credits](https://newly.app/?ref=li1t) |
| — | $800 | 3,200 | [ Buy 3,200 credits](https://newly.app/?ref=li1t) |
| — | $1,600 | 6,400 | [ Buy 6,400 credits](https://newly.app/?ref=li1t) |

Every plan delivers 4 credits per dollar — 25¢ per credit on monthly billing. Annual billing takes 20% off; the entry tier works out to $240 a year, or 20¢ a credit. Credits don't roll over. Whatever you don't use expires at the end of each month, and the next month's batch arrives on schedule.

If you run dry mid-project, one-time top-ups run from $5.80 (which buys $5 of credit, about 16% above plan rates) up to $2,900, and they last 12 months instead of one. Newly spends plan credits first, then top-ups. Only the organization owner can buy credits or change the plan — admins and members get no billing controls at all.

## How credits actually get spent — the math nobody does

Credits are spent per message to the agent, with no fixed rate. A quick question costs a fraction of a credit. The first build of a new app can cost dozens. So the honest way to read "100 credits a month" is not "100 apps" — it's more like one or two apps in active development, plus the iteration rounds that follow. What keeps this manageable is that previews, native builds, TestFlight uploads, and backend hosting are all free of credits. The expensive part is the agent's writing and fixing, not the compiling.

Three more things worth knowing before you commit:

An independent hands-on review from October 2026 reports that Newly offers selectable agent models with different credit multipliers, so what a session costs can depend on which model is running. Stay on the default until you understand what the multipliers mean for your balance.

Several secondary official pages still displayed an older allowance of 50 credits for $25, and the FAQ describes credit usage differently than the terms do. The current main pricing page and FAQ both say 100 credits — the reviewer confirmed that figure with Newly in writing — but if you land on a page showing different numbers, treat the main pricing page as authoritative.

A directory of AI coding tools notes that credit limits can constrain long iteration cycles. If you're the type who wants forty rounds of tiny tweaks, budget for it rather than discovering it on the last week of the month.

## Getting to the App Store

Once the app works, the sequence is short. Enroll in the Apple Developer Program — $99 a year, and organizations need a D-U-N-S number first, so start early. Connect that account to Newly, send the iPhone build to TestFlight from the chat, and install it on your own phone. When it's ready, Expo Launch prepares the build and submits it to Apple; you finish the store listing in App Store Connect. Android is a separate submission to Google Play with its own Play Console developer account.

Apple reviews the app, not the tool that made it, and approval is Apple's call. Two guidelines trip up first-time builders most often. Guideline 2.1, App Completeness — crashes, placeholder content, missing information — accounts for over 40% of unresolved issues according to Apple's own App Review page. And if your app offers third-party login, Guideline 4.8 requires you to also offer Sign in with Apple.

One thing independent reviewers agree on: store submission, device testing, and security review remain your job. The agent gets you to the door; you still walk through it.

## What reviewers actually found, including the ugly

The October 2026 Toolessence review, which disclosed complimentary access from Newly, verified the agent building working apps but couldn't confirm that a scheduled reminder notification actually fired, never ran the Android build on a device, and didn't test store submission or long-term credit burn. Marc Andrews scored Newly 3.7/5 — he liked the conventional React Native and Expo code, the agent checking its own work in a simulator, and the diff and version history, but reported an APK build that took far longer than advertised and an agent that invented inflated star ratings in his test app.

Read together, the pattern is: fast at building screens and flows, weaker at the last mile. That suggests a specific way to spend your first month. Start on the $25 tier. Build one real app. Put it on your phone through TestFlight and test the critical path — the reminder that has to fire, the purchase that has to complete — before you spend serious credits. If it holds up, that's when annual billing and bigger tiers make sense.

## When a competitor is the better answer

If you specifically want Swift and SwiftUI source code, Newly is the wrong pick, and pretending otherwise would cost you a subscription. Here's the honest map:

Rork writes native Swift with SwiftUI, runs your app on a cloud iOS simulator in the browser, and needs no Mac. Paid plans start at $20 a month for 100 credits, and you can export the Xcode project to GitHub with two-way sync. It also has an AI reviewer that checks your build against Apple's App Store guidelines before submission.

AppNative also writes SwiftUI, includes a backend in every app, and hands new accounts 50 free credits to design and preview before you pay anything. Paid plans start at $24.99 a month.

OpenV2 writes Swift too, with a genuinely useful free tier — 5 AI credits a day plus 15 simulator minutes — and a Pro plan at $25 with 100 credits. Its distinguishing feature is a six-specialist AI team mode instead of a single agent.

Modaal is the odd one out: a Mac app for Apple Silicon that uses the coding agent you already pay for, whether that's Claude Code, Codex, or Cursor. It produces a real Xcode project on your own machine, has a free plan with one active project and unlimited prompts, and costs €9 a month billed annually. If you own a Mac and already subscribe to a coding agent, it's hard to beat.

So, in plain terms: want to try before paying — AppNative, OpenV2, or Modaal. Want Swift code or an Xcode project — Rork, AppNative, OpenV2, or Modaal. On a Mac with an agent already — Modaal. Want both app stores from one project, publishing handled inside the chat, a backend that sets itself up, and a hiring-friendly codebase — that's Newly's territory.

## Starting with Newly, step by step

1. [👉 Create your account and start on the $25 Apex plan](https://newly.app/?ref=li1t). Remember the account starts at 0 credits, so the plan comes first.
2. Describe the app well. Say who it's for in one sentence, name the three to five core screens, describe the data it stores, and pick one native moment — a widget, a notification, something that makes it feel like an iPhone app. A vague prompt burns credits on rework.
3. Iterate in chat. The agent checks its work in a simulator, and the diff and version history let you see exactly what changed between rounds.
4. Connect your Apple Developer account and send the build to TestFlight. Test on a real phone before anything else.
5. Submit to the App Store through Expo Launch, then decide whether the Android version is worth a Play Console account.

## Before the renewal bill arrives

Plan credits expire at the end of every month — nothing rolls into month two, so a quiet month is a paid-for month you didn't use. You can cancel anytime from the billing screen, and if you want credits that outlive a month, top-ups last 12 months. Annual billing saves 20%, but only commit if you'll build steadily; a monthly plan you can pause is the safer first step.

The realistic picture: Newly is a good deal if you're shipping one or two apps steadily, want iOS and Android from the same codebase, and value being able to hand the code to any React Native developer later. It's a bad deal if you wanted Swift, wanted a free trial first, or plan to burn through forty rounds of tweaks on a 100-credit allowance. Now you know which one you are before the second bill shows up.
