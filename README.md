# How I shipped Lot & Wire with Grok

I'm not a professional coder. I had an idea for a tool people could use while building a new house, and I wanted it to be a real product — a live website someone could open tonight, not a prototype on my laptop.

I directed [Grok Build](https://grok.com) cloud agents to write the code. A Grok Bot assistant helped me review the work, keep a release process, and avoid shipping mistakes. I stayed in control the whole way: work landed on a test branch first, every change got automated checks and a preview, and I approved every merge. Version 2.0 of [Lot & Wire](https://lotandwire.com) went live on December 5, 2026.

This repository is the public build story. The product source stays private. There is no application code here.

## What Lot & Wire is

[Lot & Wire](https://lotandwire.com) is a free, in-browser planner for people building a new house. You place the house on the lot, then plan the low-voltage work before the walls go up:

- the house on the lot, with pool, septic, and sun path
- Wi-Fi coverage
- cameras and doorbell
- network drops
- speakers and a home theater
- empty conduit
- the network rack and an AV receiver
- outlets and electrical changes
- notes for the builder

When you're done, you export one sectioned PDF for your builder. Your plans stay in the browser. There is no account, and uploaded floor plans and saved projects are not sent to a Lot & Wire server.

The [user guide](https://lotandwire.com/guide) walks through every step. A short, silent [demo video](https://lotandwire.com/assets/lotandwire-demo.mp4) (with on-screen captions) shows the sample house, from the lot to the builder report, in about two minutes.

## Screenshots

These are from the live site and the public user guide. They show the fictional sample house, not a real address.

**Place the house on the lot.** The builder's site plan is optional. With one, it is lined up on a satellite map. Without one, the house is placed on the county lot from the floor plan.

![The sample house placed on a satellite lot map, with pool, spa, septic, and sunrise and sunset](images/lot-on-satellite.jpg)

**Plan Wi-Fi coverage.** Access points sit on the floor plan, and a live coverage map helps you decide where they go.

![The Wi-Fi step, with access points on the floor plan and a coverage estimate](images/wifi-coverage.jpg)

**Hand your builder one report.** Every section is optional, so you can send only what is needed for that stage of the build.

![The export dialog, with optional report sections for the builder](images/export-report.jpg)

![Pages from the Report for Builder, including a Wi-Fi plan and a device schedule](images/builder-report.jpg)

**It works on a phone.** Version 2.0 uses the width of the phone. Turn it sideways for more room. On a narrow screen the lot map stays visible and the site controls sit under it.

![The lot map on a narrow phone screen, with site controls under the map](images/phone-lot.jpg)

## How I built it

I am not a software engineer. I brought the idea, the product decisions, and the final say. The agents wrote the code under my direction.

The day-to-day loop looks like this:

1. I decide what should change.
2. Grok Build cloud agents work on a branch and open a pull request into a `test` branch — never straight into production.
3. Continuous integration runs a link check and WebKit browser smoke tests, and each pull request gets a Cloudflare preview so I can try the change before it goes anywhere near the live site.
4. The Grok Bot reviews the pull request.
5. I approve every merge into `test`.
6. When a release is ready, a pull request goes from `test` to `main`. I merge that release myself.
7. Publishing [lotandwire.com](https://lotandwire.com) is a separate, manual step to Cloudflare Workers. Merging into `main` does not change the live site by itself.

```mermaid
flowchart TD
  A[I decide what to build] --> B[Grok Build cloud agents write the code on a branch]
  B --> C[Agents open a pull request into the test branch]
  C --> D[CI: link check, WebKit smoke tests, and a Cloudflare preview]
  D --> E[Grok Bot reviews the change]
  E --> F[I approve the merge into test]
  F --> G[A release pull request goes from test to main]
  G --> H[I merge the release]
  H --> I[I publish to Cloudflare Workers by hand]
```

That process is how a non-coder can ship carefully. I can see a preview, read a review, and say yes or no, without having to write the implementation myself.

## What's in version 2.0

Version 2.0 was released on December 5, 2026. It is the same planner, with clearer names and a few safeguards. Full notes are on the site: [What's new in version 2.0](https://lotandwire.com/release-notes/).

- Step names are now **Wi-Fi** (it used to say AP) and **Empty conduit** (it used to say Smurf tube).
- The network rack and the AV receiver are separate devices. Speakers choose where they run: the network rack, or an AV receiver. Empty conduit can run to the rack, the attic, or an AV receiver.
- Large floor plans are kept in the browser. If that save fails, the status says **Not saved** and asks you to download a project file.
- A new floor does not copy the previous floor's scale.
- The Save menu links to the user guide. The tip link says **Buy me a coffee**. Tips are voluntary and don't unlock anything.
- The planner uses the phone's width. Turn it sideways and the page lays out again. On a narrow screen the lot map stays visible and the site controls sit under it.
- The builder's site plan stays optional. If something required is missing when you create a project, the missing field is named and outlined.
- PDF floor plans and site plans open with a newer PDF reader, so a PDF cannot run scripts in the browser.
- The lot map is its own page, loaded with the planner.
- The user guide, screenshots, guide PDF, homeowner release notes, and the silent demo video were rebuilt for 2.0.

## Try it

- Live site: [lotandwire.com](https://lotandwire.com)
- Demo video: [lotandwire.com/assets/lotandwire-demo.mp4](https://lotandwire.com/assets/lotandwire-demo.mp4)
- User guide: [lotandwire.com/guide](https://lotandwire.com/guide)
- What's new in 2.0: [lotandwire.com/release-notes](https://lotandwire.com/release-notes/)

## About this repository

This is a public showcase of the product and the way it was built. It does not include the Lot & Wire source code.

© 2026 Lot & Wire. All rights reserved.
