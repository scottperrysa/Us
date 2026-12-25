# Us board product plan

Dec 25, 2026 · @Someone

## What the prototype is for

The prototype exists to answer one question before any real build: do two people keep using this after the novelty wears off, around week three. It already covers the board, weekly sprints, effort points, the date-idea backlog, routines and a simple shared diary.

Use it for four weeks and note three things:

- **Which tab each of you opens first.** That is the real product. If it is Today and Routines, the Jira framing is decoration; if it is Board, it is the core.
- **Whether the points start arguments or end them.** Fairness stats are the riskiest feature. They can make invisible work visible, or turn the home into a scoreboard.
- **What you still message each other about.** Anything you keep arranging outside the app is a missing feature.

The prototype has no notifications and no calendar sync, so some drop-off is the prototype’s fault, not the idea’s.

## Product shape

The core loop is weekly: plan the week together on Sunday, work through it, review on the next Sunday. Routines run underneath so repeating chores never need a ticket, and the date backlog gives the week something to look forward to.

| Stage | What it adds | Why then |
| --- | --- | --- |
| Prototype (now) | Board, sprints, points, routines, date ideas, diary | Tests the habit |
| Version 1, for the two of you | Native iPhone app, push notifications, calendar sync, Sunday planning and review screens, Home Screen widget for today’s routine | Reminders and sync are what a web page cannot do |
| Version 2, first other couples | Sign-up and partner invite, onboarding, household settings, templates for common chores, data export and delete | Everything a stranger needs that you two did not |
| Later | Epics for big projects (moving house, a trip), shared shopping list, budgets, Android | Only once people ask |

Things to leave out on purpose: chat (couples already have a messaging app), streak penalties and anything that nags one partner on behalf of the other.

## Designing for different relationship styles

The way to serve different couples is to make the household’s rules settings, not assumptions baked into the code. Build these as configurable from version 1, even if you two only ever use one value.

| Setting | Range it has to cover |
| --- | --- |
| Who is in the household | Two partners, three or more partners, or partners plus housemates. Store members as a list, never as “partner A and partner B”. |
| What fair means | Equal split, a custom split (one works longer hours, one is the main carer), or no target at all |
| How visible the score is | Always on, weekly summary only, or hidden. Some couples want the data without the daily comparison. |
| Living arrangement | Living together, living apart, long distance. Long-distance couples need dates and schedules far more than chores. |
| Vocabulary | Tickets and sprints for people who enjoy the Jira joke; tasks and weeks for those who do not |
| Money | Date costs shown or hidden; split or treated as shared |
| Private space | Items only one person sees, such as a surprise date being planned |

The prototype already stores members as a list and works with more than two people. The fairness target, score visibility and private items are not built yet.

## Data model

Everything hangs off a household, so one account can later belong to more than one and every row can be locked to its members. The prototype uses the same shapes without the household layer.

| Table | Key fields | Notes |
| --- | --- | --- |
| household | name, settings (fairness target, vocabulary, score visibility) | One per couple or group |
| member | household, user, display name, colour, joined date | The join between users and households |
| ticket | number, title, points, assignee, status, sprint week, due date, done by, done on | Sprint week empty means backlog |
| routine | title, points, frequency, days, assignee rule (named person, take turns, either) | The rule, not the occurrences |
| routine\_log | routine, date, done by, points | One row per completion; streaks and whose turn are derived from this |
| idea | title, kind, cost, votes per member, planned date, done | Planned ideas appear in the diary |
| event | title, date, time, who, external calendar id | The id links a row to the phone’s calendar entry |

Two rules worth keeping from the prototype: points are credited when work is done, not when it is assigned, and the weekly split is always calculated from tickets and logs, never stored. That keeps history honest when someone edits an old ticket.

## Tech stack and calendar sync

The suggested stack is a React Native app built with Expo on a hosted Postgres backend such as Supabase. It is one codebase, works well with AI-assisted development in VS Code, and leaves Android open later without a rewrite. These are recommendations from general knowledge, not a fresh comparison; check current pricing and limits before committing.

| Layer | Suggestion | Reason |
| --- | --- | --- |
| App | Expo (React Native, TypeScript) | One codebase, over-the-air updates, good library coverage |
| Backend | Supabase: Postgres, sign-in, live updates | Row-level security locks every row to its household; relational data suits tickets and sprints |
| Sign-in | Sign in with Apple plus email link | Apple requires its own sign-in when other social logins are offered |
| Notifications | Expo push, plus local notifications for routines | Routine reminders can fire on the phone with no server |
| Widget | Small native iOS widget for today’s routine | The cheapest way to stay in front of people daily |

**Calendar sync, simplest route first.** Because you both use iPhones, the app can use the phone’s own calendar access (EventKit) and write events into a shared iCloud calendar that both of you subscribe to. The phone then handles syncing, including to any Google or work calendar already set up on it, and there is no server integration to build or get approved.

Connecting directly to Google Calendar or Outlook from a server is the route for a public release, and it is slower: Google reviews apps that request calendar access before strangers can use them. Start with on-device sync and add server sync only when a user without an iPhone needs it.

Sync rules to decide early: the app owns events it creates, edits made in the calendar app flow back by matching the stored calendar id, and events from other calendars are shown read-only as busy time.

## Route to release

Release in widening circles, and only move outward when the inner circle is still using it.

1. **Four weeks on the prototype.** Just the two of you. Decide which features earn a place in version 1.
2. **Version 1 through TestFlight.** A private build on both phones. Needs an Apple Developer account, which has an annual fee.
3. **Five to ten couples you know, still on TestFlight.** Pick people unlike you: long distance, different working patterns, a household of three. Watch where setup confuses them.
4. **App Store release.** Needs a privacy policy, account deletion inside the app, and App Store review.
5. **Pricing, only after people stay.** One subscription per household rather than per person is the natural shape. Free while you learn.

**Privacy is a design constraint from the first stranger onward.** The app holds an unusually intimate record: who does what at home, where a couple will be and when. Once you store other people’s data you are responsible for it under UK data protection law, so plan for the minimum: data stored in the UK or EU, export and delete on request, no analytics on content, and a clear answer to what happens to shared data when a couple separates. That last one is a product decision as much as a legal one.

## Risks and open decisions

The biggest risk is not technical: an app like this fails when only one partner uses it, and it turns into one person assigning work to the other. Every design choice should make the second person’s first week effortless.

| Risk | What to do about it |
| --- | --- |
| One-sided use | Either partner can add, start or finish anything; no admin role; Sunday planning is done together on one phone |
| Points cause resentment | Score visibility is a setting; language stays descriptive (“close to an even split”), never judgemental |
| Crowded market | Shared to-do and couples apps already exist. The distinct angle is the weekly sprint ritual plus fairness, so lead with that. |
| Scope creep | Hold version 1 to the stage table above; park everything else in your own backlog |

Open decisions:

- [ ] Does the Jira vocabulary stay for other couples, or become an optional theme?
- [ ] Should points be agreed together when a ticket is created, or set by whoever raises it?
- [ ] Are unfinished tickets carried into next week automatically, or reviewed one by one on Sunday?
- [ ] What is the app called? “Us” is a working title and hard to search for.
