# _(not filled in)_, Simplified PRD (RouteLogic)

**Author:** Me · **Status:** Draft · **Target:** High-Fidelity Prototype · **Persona:** A driver working through 40 or more stops a day, often in areas with weak signal, who receives Dana's reassignments.

## 1. The Big Picture
- **Vision:** When dispatch changes Marco's route, he knows within 30 seconds, sees the new next stop at a glance, and confirms with one tap. He doesn't need to call or WhatsApp anyone.
- **Press release:** RouteLogic drivers stop driving the wrong way. Today, when a dispatcher like Dana reassigns a stop, the driver's app takes 8–15 minutes to update and gives no alert (BUG-2044, UXR-02). Marco works through 40+ stops a day, often on weak signal. He usually finds out from a WhatsApp message he can't safely read while driving. By then he's already heading the wrong way. With Driver Alert Notifications, the alert goes out the moment Dana saves the change. It arrives with its own sound and a single readable line ("Stop #23 removed · Next: #24 Elm St"). Tapping it opens the route already updated, with the changed stop highlighted.
- **Success metric:** % of dispatcher route changes acknowledged in the app within 2 minutes
- **Guardrail:** Weekly active drivers (our "user base stable" metric)

## 2. The Details
### User stories
- US1: Notice the change in time
- As Marco, a driver on a 40+ stop route, I want an alert I can't miss the moment dispatch changes my stops, so that I don't drive the wrong way.
- The alert is shown within 30 seconds of the dispatcher saving the change (at least 90% of the time; in the prototype, the simulated delay is 30 seconds or less).
- The alert has its own sound and vibration pattern, separate from other app notifications.
- The alert text is 8 words or fewer and gives the change plus the new next stop.
- US2: See the correct route straight away
- As Marco, I want tapping the alert to open the updated route, so that I never act on an outdated version.
- One tap on the alert opens the route view with the change already applied. The old version is never shown first.
- The changed stop is highlighted, with a label: Added, Removed or Moved.
- The "Next stop" card shows the new next stop.
- US3: Confirm without texting
- As Dana, the dispatcher, I want to see that Marco has received the change, so that I don't have to WhatsApp or call to check.
- The driver can tap "Got it" from the notification or from the route view (1 tap, no typing).
- The dispatcher's list shows "Seen ✓ + timestamp" within 5 seconds of the tap (simulated in the prototype).
- If the change hasn't been acknowledged, the dispatcher sees "Delivered" or "Pending", never a false "Seen".
### Screens to build
- Screen 1: Entry point (lock screen or active-drive screen with the alert)
- A phone frame showing the driving screen in the background (map placeholder and current next stop).
- A high-priority alert banner: an amber "Route changed" label, one line of copy, and a timestamp ("now").
- A "Got it" button on the banner. Tapping the banner itself opens Screen 2.
- A sound and vibration cue (a visual pulse in the prototype).
- Prototype control panel (outside the phone frame):
- a "Simulate dispatch change" dropdown: Add / Remove / Reassign / Reorder
- a "Signal" toggle: Good / Weak / Offline
- a "Driving" toggle: On / Off
- Screen 2: Feature core (updated route view)
- A header with "Route updated · v{n}" and the sync status ("Up to date" / "Catching up…").
- The stop list (40 stops, scrollable). The changed stop is highlighted, with an Added, Removed or Moved label. Removed stops are shown crossed out for 60 seconds, then hidden.
- A "Next stop" card at the top: stop number, address and distance.
- A "What changed" chip that expands into a summary: "Stop #23 removed by Dana · 11:42".
- A large "Got it" button pinned to the bottom, easy to reach with one thumb (at least 56 px tall).
- Screen 3: Success / confirmation
- The driver sees a green check, "Dana has been notified" and the acknowledgment time.
- A "Back to route" button. The screen closes itself after 3 seconds when Driving is on.
- A split-view preview of the dispatcher side: the change row with a status badge that moves from Sent → Delivered → Seen ✓ 11:42:31.
### Functional requirements
- ID	Rule	Source
- FR1	Every dispatcher change to the stop list (add, remove, reassign, reorder) creates exactly 1 alert per change, sent when the change is saved, not on the sync cycle.	M1
- FR2	The alert is shown within 30 seconds of the save, at least 90% of the time. The prototype simulates 2–30 seconds depending on the Signal setting.	M1
- FR3	Alert copy is 8 words or fewer, in the form [Change] · Next: #[n] [street], with its own sound and vibration.	M2
- FR4	Tapping the alert opens Screen 2 with the change already applied. A stale route is never shown, including for a moment on load.	M3
- FR5	On Weak or Offline signal, the alert is retried (prototype: every 10 seconds). Once the phone confirms receipt, it is never shown again.	M4
- FR6	On reconnecting, the app fetches all missed changes and applies them in the order they were made before showing the route.	M4
- FR7	"Got it" takes 1 tap from the alert or from Screen 2 and updates the dispatcher badge to Seen ✓ within 5 seconds.	M5
- FR8	Each change logs changed_at, delivered_at and acked_at. This is needed to calculate the primary metric.	Release gate
### Smart behaviors (Situation → Outcome)
- Situation	Outcome
- If Driving = On and an alert arrives	Then show the banner and play the sound only. Don't open the full route automatically. "Got it" stays available on the banner.
- If Signal = Offline when the change is made	Then the dispatcher badge shows "Pending" and the alert is queued. On reconnect, the latest version is fetched and one alert is shown.
- If 3 or more changes arrive within 60 seconds (Should; include in the prototype if time allows)	Then combine them into one alert ("3 stops changed · Next: #24 Elm St") and highlight all of them on Screen 2.
- If the change removes the stop he's currently driving to	Then use the highest-priority copy ("Stop #23 cancelled · Go to #24") and update the Next stop card first.
- If a newer change replaces one that hasn't been acknowledged yet	Then drop the older alert and acknowledge the latest version only. The dispatcher sees the older change marked as replaced.
- If "Got it" is tapped while offline	Then show "Seen" on the phone straight away, queue the acknowledgment, and send it on reconnect. The dispatcher badge stays "Delivered" until it arrives.
- If the alert isn't acknowledged within 5 minutes (Should)	Then highlight the row in amber on the dispatcher side: "Not seen · Call?"
### Technical constraints
- No external APIs: no real push service, SMS gateway, maps or geolocation. Alerts, signal and driving are simulated in the browser.
- No login or authentication. Use a hard-coded driver (Marco, route of 40 stops) and dispatcher (Dana).
- State is useState only. No Redux, Context store, localStorage or backend. Simulate timing with setTimeout.
- No real sound files are required. A visual pulse plus an optional Web Audio beep is enough.
- Mobile frame only (390×844). No responsive desktop driver view.

## 3. The Logistics
### Features out
- One-tap "Mark delivered" (BUG-2055). This is the other half of the moment of misery and needs its own Now-lane ticket. It is not part of B6.
- Two-way chat between driver and dispatcher. "Got it" is the only response option.
- Offline route caching (BUG-2050), photo upload retry (BUG-2061), and fixing the dashboard status lag (BUG-2072). The "Seen ✓" badge is the only part of that lag we touch.
- Notifications for admin, compliance, finance, marketing or customers.
- AI-based ETAs (B7), voice readout, and CarPlay / Android Auto (Could, V2).
### Edge cases & safety guard
- The change hits a stop that's already delivered. Ignore it on the driver's side and show the dispatcher "Stop already completed".
- The dispatcher reverses the change within 60 seconds. Cancel the alert if it hasn't been delivered yet. If it has, send "Change reverted · Next: #23" so the driver isn't left with a false instruction.
- The app was closed or the phone was offline for over 30 minutes and missed several changes. On open, show "Catching up…" before any stop list, then a single summary of the missed changes.
- Empty route after a change. Show "No stops left · Contact dispatch", with no blank screen.
- Duplicate delivery after a retry. Remove duplicates by change_id, so the driver never sees the same alert twice.
- Safety and hallucination guard: alert and "What changed" copy is built only from fields in the change data (stop number, street, change type, dispatcher name). If any field is missing, use the fallback "Route updated · Tap to view". The app never guesses an address, ETA, reason or instruction. When Driving = On, the alert has no text input, no scrolling and nothing that needs more than one tap.
### Decision log
- #	Decision	Rejected alternative	Why
- D1	B6 includes reroute alerts and acknowledgment only. One-tap "Mark delivered" is a separate ticket.	Bundle both halves of the moment of misery into B6	With 2 engineers and a 4-week pilot, bundling them puts both at risk. Keeping them separate also lets us tell which fix moved the WhatsApp volume.
- D2	"Got it" is the only response option. There is no free-text reply.	Driver can reply "Can't, I'm at #30"	Replies turn this into a chat product, push typing while driving (a safety risk) and copy WhatsApp instead of replacing it. Exceptions still go by phone call for now.
### Evals
- Eval	Target	How we test it
- Copy accuracy and hallucination check	100% of alert and "What changed" text matches the change data, with 0 made-up addresses, ETAs or reasons	Run 50 scripted changes (all 4 types, missing-field cases, reversals) and compare the rendered text to the data
- Time from alert to acknowledgment	Median ≤ 5 seconds, 1 tap, from the alert appearing to "Seen ✓" on Dana's side	5 test users in the Driving = On scenario, with sessions timed
- Safety checks	100% of alerts with Driving = On: banner only, no automatic full-screen, 8 words or fewer. 0 stale routes shown after tapping (FR4)	Automated state checks across all combinations of Signal × Driving × change type

## MoSCoW scope
- **Must:** Send the push when the dispatcher saves the change, not on the sync cycle. Cover any change dispatch makes to his stop list: add, remove, reassign or reorder. Target: alert lands within 30 seconds in 90% of cases (today it takes 8–15 minutes).; Make the alert safe to notice while driving. Use a high-priority alert with its own sound and vibration. The copy must be readable at a glance, for example "Stop #23 removed · Next: #24 Elm St".; Tapping the alert opens the updated route. The app must refresh before showing it and highlight the changed stop.; Make sure alerts get through on weak signal. The server keeps retrying until the phone confirms receipt. When the app opens or reconnects, it fetches any changes he missed.
- **Should:** SMS fallback if the phone hasn't confirmed receipt within about 60 seconds.; Combine rapid changes: 3 or more edits within 60 seconds become one alert, so he isn't flooded.; Flag unacknowledged changes for dispatch: if a change isn't acknowledged within N minutes, Dana sees it highlighted. She then makes one call instead of checking everyone.; Alerts for smaller changes: time window, access notes and customer instructions.
- **Could:** Voice readout of the alert, and CarPlay / Android Auto display.; A reason from dispatch shown in the alert ("traffic", "customer request").; A map preview inside the notification.; Driver settings for sounds and quiet hours, plus support for more languages.
- **Won't (now):** Add a one-tap "Got it" button on the notification, and show "Seen ✓" to the dispatcher.; One-tap "Mark delivered" (BUG-2055). This is the second half of the moment of misery, but it's a different feature. It needs its own ticket in the Now lane in parallel. If it's left out completely, the WhatsApp "#23 done ✅" texts continue.; Two-way chat between driver and dispatcher. This would grow into a full messaging product.; Offline route caching (BUG-2050), photo upload retry (BUG-2061) and the dashboard status lag (BUG-2072). The "Seen ✓" in M5 is the only part of that lag we touch.; Notifications for admin, compliance, finance or marketing, and anything aimed at customers.; AI-based ETAs (B7).

---
**Builder hook:** Build a working prototype based on this PRD. Use the User Story as the core flow, Functional Requirements as build constraints, and prioritize speed and clarity over visual complexity.
