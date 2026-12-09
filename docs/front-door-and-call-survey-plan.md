# Front door and after-call survey: build plan

Two features that take the useful part of a contact center and leave the rest out:

- **Front door.** A "Talk to us" box a church, care home or business puts on its own website (or shares as a link or QR code). A visitor chats or starts a video call with whoever is free on the team. Nobody free? They book a time or leave a message.
- **After-call survey.** One quick question on the goodbye page: "How was this call?" Hosts see the answers on the recap and in a report.

Not in scope: phone numbers, phone menus, outbound dialers, social inboxes, agent scorecards and staffing forecasts. Those make a contact center, and Patvero is not trying to be one.

The survey is built (see Part B). The front door comes next and reuses it.

---

## Part B: after-call survey (built 2026-12-09)

Built on branch `claude/call-survey` in both repos, not yet merged. The full guide is `liveKit-be/docs/call-surveys.md`.

### What people see

- **On the goodbye page:** "How was this call?" with five numbered choices from 1 (Poor) to 5 (Great), the workspace's own question if there is one, an optional comment box and a Send button. "Not now" hides it for that call. One answer per person per call; sending again replaces it.
- **Workspaces can add one question,** such as "Did we answer your question?", answered yes/no or in writing.
- **In a meeting's Details in Analytics,** for the host: the average score, how many answered, yes/no totals and each answer.
- **In Analytics, "What people said":** the average and the spread of scores, each week, each host, each booking type, and the scores of 1 or 2 to follow up.

### Who gets asked

Two workspace choices, one for booked meetings and one for other meetings. A booking type can override the booked-meeting choice.

| Setting | Meaning |
|---|---|
| Off | Nobody is asked. Default for meetings that were not booked. |
| Guests only | People from outside the workspace. Default for booked meetings. |
| Everyone | Members too, never the host. |

There is also an **"Anonymous answers"** switch. The host then sees scores and comments but not who wrote them, and no name or account is stored.

### Rules

- Only people who were in the call can answer: they need a `meeting_participants` row for that session that was not removed. The host is never asked.
- Guests answer with the guest session token they already hold, so no account is needed. Members can answer for 24 hours after the call ends.
- Comments are capped at 1,000 characters and are visible to the host, co-hosts and workspace owners and admins only.
- Answers are removed with the meeting. Try-out meetings never ask.

### How it was built (differences from the first plan)

- **Settings use the existing JSON settings, not a new table:** `workspaces.settings.callSurvey` for the workspace and `meetingDefaults.survey` on a booking type. There is no per-meeting override yet.
- **One new table,** `call_survey_responses`, migration `0131_call_survey_responses`. The migration also adds `meetings.surveys` to Pro, Business and Welcome plans and their subscriptions.
- **Routes live under `/api/v1/call-surveys`:** `GET` and `PUT sessions/:sessionId`, `GET sessions/:sessionId/results` and `GET report?days=`.
- **Results show in Analytics** (the meeting Details panel and a "What people said" section), not on the recap page.
- **Settings** are in Workspace → Settings → After-call survey and in a booking type's Policies.

### Before release

Run migration `0131` in production before the backend deploy.

---

## Part A: front door

### What visitors see

1. **A "Talk to us" button** in the corner of the organisation's website. It opens a small panel showing the greeting and who usually answers, with photos.
2. **Up to three short questions,** optional, such as "What do you need help with?". These are built with the existing booking routing forms, so the answers pick the right team.
3. **Three ways forward:**
   - **Video call now:** the visitor joins as a guest and waits with "Ringing the team…"; they don't need a camera until someone answers.
   - **Chat:** typed messages in the panel.
   - **Book a time:** shown when nobody is free or the office is closed. It opens the organisation's booking page.
4. **When nobody answers within 2 minutes:** "Everyone is busy. Leave a message and we'll email you back," or book a time.
5. **After a call or chat:** the survey from Part B.

**A plain link and a QR code** do the same thing for people who can't add code to their site, such as `patvero.com/talk/grace-church`. Churches can print it on the bulletin or at the welcome desk, and care homes can put it in the family pack.

### What the team sees

- **A new "Front door" page in the app** with Waiting, Active and Closed tabs. Each visit shows the name, the questions they answered, the page they came from and how long they've waited.
- **Ringing,** reusing the call ringing already built for workspace calls (in-app and push, 45 seconds). It goes to the people on that desk who are online and marked Available in Office. A busy or away member is skipped.
- **Answer:** opens the video call or the chat. The visitor is let straight in, because answering is the admit step.
- **Pass to a colleague,** and add a private note.
- **Close:** with an optional outcome (Helped, Booked, Follow up). Visits marked Follow up appear in Next steps.
- **Missed visits** and left messages land in the Waiting tab and send an email to the desk.

### Setup (Manage → Front door)

- **Desk name and greeting,** and the people on the desk (or a team from host routing profiles).
- **Opening hours and time zone.** Outside hours, visitors see Book a time and Leave a message only.
- **Channels:** video, chat or both.
- **Questions:** pick a routing form, or none.
- **Websites allowed to show the button.** The script refuses to load on other sites.
- **Copy-paste code,** the link and a QR code download.
- **A live preview.**

### How it's built

**Backend, new `front-door` module.** Four tables:
- `front_door_desks`: workspace, owner, name, slug, public key, greeting, allowed origins, hours (JSON), time zone, channels, routing form id, survey on/off, state.
- `front_door_desk_members`: desk, user, order.
- `front_door_visits`: desk, visitor name, email (optional), answers (JSON), source URL, state (`waiting`, `ringing`, `active`, `missed`, `message`, `closed`), assigned user, meeting id, session id, outcome, notes, started / answered / closed times, visitor token hash.
- `front_door_messages`: visit, sender (`visitor`, `staff`, `system`), user id, body, created time.

Public endpoints, throttled per IP and per desk:
- `GET /api/v1/public/front-door/:key`: greeting, faces, open now, channels and questions.
- `POST /api/v1/public/front-door/:key/visits`: starts a visit and returns a short-lived visitor token. It uses the same honeypot field as the contact form.
- `GET /visits/:id`, `POST /visits/:id/messages`, `POST /visits/:id/video`, `POST /visits/:id/leave-message`, all using the visitor token.
- Live updates go over the existing socket gateway pattern (`call-socket.gateway`), with polling every 3 seconds as a fallback.

Staff endpoints:
- List, answer, transfer, close and note visits.
- Desk settings.

**Video** reuses `meetingsService.createInstant` and `createInvitation`, the way workspace calls do. The meeting is owned by the desk owner, invite-only with recording off, and the visitor gets a guest invitation. It counts against the owner's plan limits for length and size.

**Ringing** goes through the outbox (`front-door.visit.waiting`) to available desk members through `notification-dispatch` (in-app and push). The ringing window and expiry job are copied from `workspace-calls`.

**Abuse protection:**
- Origin allowlist and per-IP throttle.
- A daily visit cap per desk (default 500) and a 2,000-character message limit.
- No file uploads in the first version.
- One-click "Block this visitor", by visitor token and IP hash for 30 days.

**Privacy:**
- The panel says who will see the messages.
- Visits are kept 90 days by default, adjustable in the desk settings.
- Everything is shown in Records and deleted with the workspace.

**Frontend:**
- `public/embed/front-door.js`, about 3 KB. It adds the button and an iframe pointing at `patvero.com/fd/:key`. Everything runs on Patvero's own pages, so the host site's styles and cookies can't break it.
- `/talk/:slug` for the plain link.
- The team inbox page, the setup page, and the ringing toast reused from calls.

**Plans:**
- Feature code `frontdoor.desk`.
- Pro: 1 desk.
- Business: up to 10 desks, opening hours and routing questions.
- Church and Care: switched on by admins, like their other features.

### Phases

| Phase | What ships | Size |
|---|---|---|
| A1 | Link and QR page, video and chat, ringing, team inbox, missed visits and messages | 1.5 to 2 weeks |
| A2 | Website button (embed script), opening hours, routing questions, book-a-time fallback, survey | 1 week |
| A3 | Pass to a colleague, notes and outcomes, Follow-up visits in Next steps, desk report (waiting time, missed, satisfaction) | 1 week |

---

## Decisions needed

1. **Plans.** The suggestion is that the survey is on Pro and up, and Front door is Pro with 1 desk and Business with 10. Free gets neither, because both need a hosting plan.
2. **Survey default for booked meetings.** The suggestion is "Guests only". The alternative is Off until a host turns it on.
3. **Name.** The suggestion is "Front door" in the app and "Talk to us" on the button visitors see.
4. **Leave-a-message email.** The suggestion is to send it to the desk members. The alternative is one shared address.

## Docs to update when built

- Backend: a `docs/` page for each module, and the README sections.
- Frontend:
  - in-app docs, with a new "Front door" section and a survey section under Meetings;
  - README "Public pages" for `/talk/:slug`;
  - What's new entries;
  - the churches, care and teams audience pages, which can then mention the front door.
