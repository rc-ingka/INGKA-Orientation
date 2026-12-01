# Strategic Discovery Map

> **Module 1 · Lab 1.** Repo file `01-product-thinking/strategic-map.md` — part of your submission.
> Do the lab in the **Module 1 · Exercise 1 Guide** (linked from the Module 1 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It's the discovery groundwork behind your `problem-hook.md`.

## Mind map

**Prompt applied (adapted from the lab template):**

> You are a senior product manager at a B2B logistics SaaS company (RouteLogic) preparing for a discovery sprint. Create a structured brainstorm mindmap for **RouteLogic Velocity**, an initiative to restore operational simplicity for frontline dispatchers and fleet coordinators at regional delivery companies, who rely on RouteLogic daily but are buried under enterprise features built for a small fraction of customers. Organize branches around: (1) core user jobs-to-be-done, (2) key friction points in existing behavior, (3) feature ideas ranked by effort vs. impact, (4) monetization paths with tradeoffs, (5) retention risks and how to address them. Flag any area where there's a real strategic tension to debate.

Nodes marked **⚡ TENSION** are open strategic debates (detailed in the table below the map).

```mermaid
mindmap
  root((RouteLogic Velocity<br/>Discovery Sprint))
    1 - Core jobs-to-be-done
      Dispatcher
        Know where every driver and stop is right now
        Reassign a late or new stop to the right driver fast
        Be certain the driver saw the change
        Spot problems before the customer calls
      Driver
        Get an accurate route that works offline
        Mark delivered and capture proof in one tap
        Learn about route changes instantly
      Enterprise admin and C-suite
        Stay compliant across regions
        Report financial and operational performance
        Standardize processes across depots
      ⚡ TENSION - buyer jobs vs user jobs
    2 - Friction points today
      Navigation
        Core dispatch flow buried under compliance and finance menus
        Menus inside menus - new staff cannot learn it in a day
        Start Route 2 to 3 levels deep
      Trust
        Reassignments reach drivers 8 to 15 min late
        Dispatcher board 20 to 60 min stale
        Mid-route crashes on routes over 40 stops
      Field reality
        Blank route without signal
        Proof-of-delivery uploads fail silently
        Mark delivered takes 3 taps across 3 screens
      Workarounds
        WhatsApp groups and phone calls
        Whiteboards and spreadsheets
        Paper manifests and screenshots
        Re-keying into RouteLogic after the fact
    3 - Feature ideas by effort vs impact
      Quick wins - low effort, high impact
        Role-based default landing for dispatchers
        Push notification on route change
        1-tap Mark delivered
        Board freshness indicator
      Big bets - high effort, high impact
        Velocity dispatch workspace with 3-click reassign
        Driver acknowledgement loop with SMS fallback
        Near real-time status sync
        Offline stop-list caching and upload retry queue
      Fill-ins - low effort, low impact
        Re-openable onboarding tutorial
        Saved board filters
      Money pits - high effort, low impact
        Fully customizable dashboards per role
        AI auto-dispatch
        Executive sustainability reporting
      ⚡ TENSION - fix reliability first or ship the new workspace first
    4 - Monetization paths
      Keep one suite, Velocity included for all
        Pro - protects retention and the at-risk account
        Con - no new revenue, cost absorbed
      Tiered packaging - Core vs Enterprise
        Pro - clear value ladder, lower entry price beats lean competitors
        Con - risk of downgrades and enterprise backlash
      Per-seat split - cheaper frontline seats, premium admin seats
        Pro - more frontline seats sold per account
        Con - procurement complexity, revenue cannibalization
      Paid add-ons for advanced modules
        Pro - pay only for what you use
        Con - feels like nickel-and-diming existing customers
      ⚡ TENSION - simplify as a retention play or as a new pricing model
    5 - Retention risks and mitigations
      Dispatchers stay on WhatsApp out of habit
        Depot champions, acknowledgement loop that beats a phone call
      Admins cannot find moved features
        What moved redirect map, admin CSAT guardrail
      Largest account churns before Velocity is ready
        Pilot with them first, exec sponsor, co-design sessions
      Simplification seen as losing power
        Move, never delete - Classic view toggle during rollout
      Reliability bugs undo the new trust
        Fix critical crash and sync bugs alongside launch
      ⚡ TENSION - default-on for everyone vs opt-in
```

### Strategic tensions to debate

| ⚡ Tension | Side A | Side B | My current lean |
|---|---|---|---|
| **Buyer jobs vs. user jobs** | The C-suite buys and renews, so protect their reporting and compliance depth | Dispatchers decide whether the product is actually used, and low usage drives churn | Optimize the everyday flow for dispatchers; keep buyer features intact but move them out of the frontline path |
| **Reliability first vs. new workspace first** | A new UI on top of 8–15 min stale sync won't change behavior | Bug fixes alone are invisible and won't change the story with the at-risk account | Ship them together: the Velocity workspace plus the sync/acknowledgement fix as one "Now" bet |
| **Retention play vs. new pricing** | Include Velocity for everyone to save the at-risk account and stop usage decline | Use simplification to launch a cheaper Core tier and compete with leaner rivals | Retention first; revisit tiering after the pilot shows what users value |
| **Default-on vs. opt-in** | Default-on drives adoption and avoids two products forever | Opt-in reduces change backlash, especially from admins and long-tenured users | Opt-in for the pilot and beta, default-on at GA with a time-limited Classic toggle |

## Responses

- **Feature with no strategic answer (why is this a 12-week priority?):** An "AI-powered executive sustainability / carbon-emissions report". It sounds forward-looking, but it serves the C-suite buyer who already loves the product, does nothing for the dispatchers whose usage is collapsing, and does not help keep the at-risk enterprise account. Nobody can explain why it has to ship in the next 12 weeks, so it isn't a priority.
- **Feature that looks "correct" but has zero strategic weight:** "Customizable dashboard widgets for every role". It looks like the obvious answer to complexity, but it adds another configuration layer, puts the work of simplifying onto the user, and makes the product heavier. Velocity is about removing choices from the core flow, not adding settings.
- **V3 vs your Step 1 baseline — what changed, and was it your PM knowledge that forced usefulness?:** The Step 1 baseline was a generic "improve UX and add features" list with no persona and no business link. By V3 the map was anchored on one persona (the real-time dispatcher), one job (assign or reroute a stop during a live disruption), one business risk (the largest account trialing a leaner competitor), and an explicit "move, don't delete" rule for enterprise features. Yes, PM judgment made the difference: the AI only got sharper once I forced it to separate buyer from user, name a 12-week outcome, and justify each feature against that outcome instead of adding more.
