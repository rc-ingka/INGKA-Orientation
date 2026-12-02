# Competitive Analysis & Journey Map (Module 2)

## Responses
- **Role, who are you solving for? (the specific user segment or profile):** A driver working through 40 or more stops a day, often in areas with weak signal, who receives Dana's reassignments.
- **Goal, what is this user ultimately trying to achieve?:** Follow an accurate, up-to-date route and log each delivery quickly, without stopping to call the office.
- **Friction, the main barrier (moment of misery) stopping them from succeeding:** A route change arrives late and without any alert, so he drives the wrong way before he sees it (BUG-2044, UXR-02). Logging "Mark delivered" takes 3 taps across 3 screens, often with a package in one hand (BUG-2055, UXR-01). So he texts dispatch instead, which keeps the WhatsApp loop that the hook wants to remove.
- **External tools, the outside platforms or tools the user is forced to use:** Phone calls, WhatsApp groups, paper manifests, phone camera +whatsapp
- **The process, the 3 to 5 manual steps the user takes to get the job done:** Before leaving the depot, he sets up backups. He screenshots the route and grabs a paper manifest, because the app shows a blank route with no signal (BUG-2050, UXR-06, UXR-12).
He follows WhatsApp, not the app, for route changes. Dana's reassignment comes as a WhatsApp message or call, because the app update arrives 8–15 minutes late with no alert (BUG-2044, UXR-02).
He calls the office to confirm. If he missed the message or the app disagrees with the chat, he stops or calls to ask "Is stop 23 still mine?" He does this after he has already driven the wrong way.
He texts "done" instead of marking it delivered. At each of his 40+ stops, he sends "#23 done ✅" to Dana instead of doing the 3 taps across 3 screens, often with a package in one hand (BUG-2055, UXR-01). If the in-app photo upload fails, he sends the proof-of-delivery photo over WhatsApp too (BUG-2061).
Dana re-keys it later. His WhatsApp updates go onto her whiteboard or sheet, and she enters them into RouteLogic after the rush, if she has time. Until then, his stops show as "in progress" on the board (BUG-2072).
- **Core frustration, the exact moment the process feels most “broken”:** It happens in steps 2–3. Dana has already reassigned his stop in RouteLogic, but the app still shows the old route for 8–15 minutes and gives no alert (BUG-2044, UXR-02). He finds out from a WhatsApp message he can't safely read while driving. By then he has already gone the wrong way, so he has to pull over and call the office to check which version is right.

This is the most broken point because the app he's supposed to rely on is the one source that's out of date, and the only way to fix it is another call or text. Then at every stop, the 3-tap "Mark delivered" (BUG-2055, UXR-01) pushes him back to WhatsApp. That keeps the off-platform loop going and leaves Dana's board stale (BUG-2072).
- **The evidence, a specific quote or behavior from the research that proves this:** Behavior (UXR-02, BUG-2044, rated Critical): Route reassignments take 8–15 minutes to reach drivers, and there is no push notification. Drivers "drive the wrong way before they see the update."
Behavior (UXR-01, BUG-2055, rated High): "Mark delivered" takes 3 taps across 3 screens, often with a package in one hand. It is the top frontline complaint, and drivers text their dispatcher instead.
Quote (UXR-12): Five of seven focus-group drivers keep a paper manifest "just in case the app dies." This shows drivers expect the app to fail, so the workaround is their real system.
Supporting behavior (UXR-03, BUG-2031): The app crashes on routes with more than about 40 stops, which is his daily load. One driver reported about 20 minutes lost per incident, recovered by calling the office.
- **Your journey map, a shareable link, or the map file you committed (e.g. journey-map.html):** future-state-journey.html
