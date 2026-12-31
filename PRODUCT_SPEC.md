# Tandemove — Product Requirements & Functional Specification

**Document:** Product Requirements Document (PRD) and Functional Specification  
**Version:** 1.5  
**Status:** Draft for product, design and engineering review  
**Product:** Tandemove  
**Tagline:** Better together. Stronger every day.  
**Product category:** Social fitness discovery and accountability  
**Repository:** `fazzrehman/Fitness-Mate`

---

## 1. Executive summary

Tandemove helps adults find compatible fitness partners and build consistent exercise habits together. Users discover people with aligned goals, activities, schedules and accountability preferences. They can connect for in-person workouts, online accountability or a combination of both.

The product is not a dating app, personal-training marketplace, medical product or general-purpose workout tracker. Its primary value is helping people form and sustain a mutually supportive fitness relationship.

**Core promise:** Find someone who expects you to show up—and help them do the same.

**MVP outcome:** A user can create a useful fitness profile, discover a compatible person, mutually connect, agree on a simple commitment and complete recurring check-ins.

## 2. Product context and problem

People often have fitness goals but struggle to maintain routines without reliable social support. Existing friends may have different goals or schedules, and fitness tracking products do not necessarily help users find a compatible person.

### Problem statement

People who want to exercise consistently often struggle to find a compatible person who shares their goals, availability and commitment level. They need a safe, low-friction way to discover a partner and establish a sustainable accountability relationship.

### Product hypothesis

If people can discover compatible fitness partners and agree on clear, mutual commitments, then some users will establish more consistent exercise routines than they would relying only on individual intentions.

This is a hypothesis to validate. The MVP must measure partnership activation and sustained behaviour rather than assume that matching alone improves adherence.

## 3. Goals and non-goals

### 3.1 MVP goals

1. Help users create a clear, useful fitness profile.
2. Recommend relevant potential partners using practical compatibility signals.
3. Enable safe, consent-based connection and communication.
4. Help mutually connected users agree on a simple partnership commitment.
5. Make recurring check-ins easy and supportive.
6. Learn which matching and accountability behaviours correlate with sustained partnerships.

### 3.2 Non-goals for MVP

- Dating, romantic matching or swipe-first engagement mechanics.
- Personal training, coaching or prescribed workout plans.
- Calorie, macro or nutrition tracking.
- Wearable integrations and automatic workout detection.
- Public social feeds, creator content or follower counts.
- Payments, subscriptions or paid coaching.
- Large public challenges, leaderboards or complex group programmes.
- AI-generated health recommendations.
- Exact live location sharing or automatic tracking of a user's whereabouts.

## 4. Target users and launch assumptions

### Primary initial segment

Adults aged 18 or older who want to improve exercise consistency and are open to a platonic fitness partnership. The initial private alpha will recruit a mixed-gender group of friends and trusted contacts across Toronto, Boston and New York City (NYC). The initial research segment may focus on adults approximately 25–45, but the product should not exclude other eligible adults without evidence.

### Initial private alpha markets

The first invite-only alpha will recruit a mixed-gender group of friends and trusted contacts in:
- Toronto, Canada.
- Boston, Massachusetts, USA.
- New York City, New York, USA.

The three-city approach uses the founder's existing networks to recruit early testers and validate the core experience without a broad paid acquisition effort. The initial cohort is a product-learning sample, not a representative market sample.

**Initial discovery rules:**
- In-person recommendations should be limited to the same city and a reasonable local area.
- Online-only recommendations may span all three alpha cities.
- Online matching should account for time-zone overlap, language and availability.
- Users' explicit partner preferences and consent determine eligibility. A mixed-gender tester cohort does not mean every user is automatically open to matching with every gender.
- Track supply and matching outcomes separately by city and partnership mode so weak local density is visible.

### Key user needs

- Find someone with similar goals and realistic schedule overlap.
- Know why a potential partner is a good fit.
- Choose online, in-person or flexible partnership.
- Feel safe before sharing personal information or meeting.
- Agree on expectations without creating pressure or guilt.
- Recover constructively after missed sessions.

### Core personas

**Restarting exerciser:** Has started and stopped routines and wants a reliable partner to build consistency.

**Busy professional:** Needs schedule compatibility, flexibility and easy rescheduling.

**Newcomer:** Has moved to a new city or joined a new gym and wants to build a fitness network safely.

**Remote accountability seeker:** Wants a partner for shared goals and check-ins without needing to train at the same location.

## 5. Product principles

1. **Compatibility before volume:** A small set of relevant recommendations is better than an endless feed.
2. **Commitment over matching:** A mutual connection is only the beginning; sustained partnership is the outcome.
3. **Consent and control:** Users control who can discover, contact and communicate with them.
4. **Support, not shame:** Missed sessions should prompt supportive replanning, never humiliation or punishment.
5. **Safety by design:** Privacy, reporting, blocking and clear platonic positioning are core requirements.
6. **Low-friction accountability:** Check-ins should take seconds, not become another demanding fitness tracker.
7. **Honest product claims:** Compatibility scores are recommendations, not scientific predictions.

## 6. MVP experience and navigation

### Primary navigation

- **Discover:** Browse and filter recommended fitness partners.
- **Partners:** View mutual connections and active partnerships.
- **Messages:** Communicate with accepted connections.
- **Accountability:** View commitments and submit check-ins.
- **Profile:** Manage fitness preferences, visibility and account settings.

### End-to-end journey

1. User signs up and confirms their email or phone.
2. User completes onboarding and creates a fitness profile.
3. Tandemove presents compatible people.
4. User views a profile and sends a connection request.
5. The other user accepts or declines.
6. A mutual connection is created when the request is accepted.
7. Both users message and agree whether to start a partnership.
8. One user proposes a commitment; the other accepts or requests changes.
9. Both users complete check-ins against the agreed plan.
10. Partners can adjust, pause or end the partnership.

## 7. Functional requirements

Priority definitions:
- **P0:** Required for MVP launch.
- **P1:** Important; include if feasible after P0.
- **P2:** Post-MVP enhancement.

### 7.1 Account creation and authentication

**FR-001 — Registration (P0)**  
Users must be able to create an account using an email address or supported phone-based authentication.

**FR-002 — Age eligibility (P0)**  
Users must confirm they are at least 18 years old through an explicit age-attestation step. Do not collect date of birth for the MVP. Photo verification confirms that the profile photo matches a live person; it must not be treated as proof of age unless a future verification provider explicitly supplies a validated age-assurance capability. Underage accounts must not be permitted.

**FR-003 — Verification (P0)**  
Users must verify the selected email or phone channel before sending connection requests, accepting requests or messaging. Unverified users may browse discovery profiles in read-only mode after completing the minimum account and age-eligibility steps.

**FR-004 — Session management (P0)**  
Users must be able to sign out. Authentication sessions must be handled securely.

**FR-005 — Account deletion (P0)**  
Users must be able to request account deletion and understand what data will be deleted or retained for legitimate safety or legal reasons.

**Acceptance criteria**
- A new user cannot access partner discovery until required registration and profile steps are complete.
- Invalid or unverified credentials produce clear, actionable error messages.
- A deleted or deactivated account is no longer discoverable.

### 7.2 Onboarding and fitness profile

**FR-006 — Profile setup (P0)**  
Users must provide the minimum information required to generate useful recommendations.

Required profile fields:
- Display name.
- Optional age range for display and matching, if the user chooses to provide it. Do not collect or display date of birth.
- A genuine, recent photo of the user (mandatory; avatars, stock images and images of other people are not permitted).
- Completed photo-based identity verification (mandatory before connecting or messaging).
- City or broad area.
- Fitness goal(s).
- Preferred activity or training type.
- Available days and time windows.
- Partnership mode: in-person, online or either.
- Preferred accountability style.
- Optional partner preference settings, including inclusive gender preferences where selected by the user.

Optional fields:
- Gym or preferred public workout venue.
- Experience level.
- Preferred session duration.
- Languages.
- Short introduction.

**FR-006A — Photo verification and interaction eligibility (P0)**  
Users must complete a photo-based verification process that checks a live selfie against their submitted profile photo. Successful users receive a visible verified badge. Verification status must be recorded and enforced server-side.

**FR-007 — Profile editing (P0)**  
Users can edit their profile and preferences at any time.

**FR-008 — Profile visibility (P0)**  
Users can pause discovery or hide their profile without deleting their account.

**FR-009 — Data minimisation (P0)**  
Collect only information needed for discovery, safety and the service. Do not expose exact home addresses or precise real-time location.

**Acceptance criteria**
- A user can save a partial profile and see which required fields remain.
- The user must explicitly attest to being 18 or older; date of birth is not requested or stored for the MVP.
- Users can browse eligible discovery profiles before photo verification, but cannot send or accept connection requests, become an active connection, or send messages until photo verification is successful.
- Only photo-verified users can be shown as connectable profiles in discovery.
- Verification failure or pending status provides a clear retry or support path and does not expose the verification selfie publicly.
- The verified badge indicates completion of the platform's photo check; it must not be presented as a guarantee of a user's character, safety or background.
- Changes to matching preferences are reflected in subsequent recommendations.
- A paused or hidden profile is excluded from new discovery results.

### 7.3 Partner discovery and filters

**FR-010 — Recommended profiles (P0)**  
The Discover screen presents a curated list of eligible profiles that meet the user's stated preferences.

**FR-011 — Profile detail (P0)**  
Users can view a person's goals, activity preferences, broad location, schedule, accountability style, introduction and compatibility explanation before connecting.

**FR-012 — Discovery filters (P0)**  
Users can filter by:
- In-person, online or either.
- Activity or training preference.
- Fitness goal.
- Availability.
- Broad location or selected gym for in-person discovery.

**FR-013 — Exclusion rules (P0)**  
Discovery must exclude:
- The current user.
- Blocked users and users who blocked the current user.
- Users who have paused or hidden their profile.
- Users who do not meet the viewer's explicit partner preferences.
- Existing active mutual connections, unless shown in a separate re-connection flow.

**FR-014 — Empty state (P0)**  
If no suitable people are available, explain why and suggest broadening filters or checking again later. Do not fabricate profiles.

**Acceptance criteria**
- Filters update results and can be cleared.
- A user never appears in their own discovery list.
- Blocked users are not recommended to one another.
- Each recommendation includes at least one understandable reason for fit.

### 7.4 Matching and compatibility

**FR-015 — Compatibility calculation (P0)**  
The system ranks candidates using user-supplied preferences. Initial proposed weights for in-person matching:

| Dimension | Initial weight |
|---|---:|
| Schedule overlap | 25% |
| Fitness goal alignment | 20% |
| Accountability style | 20% |
| Activity preference | 15% |
| Location or gym proximity | 15% |
| Experience level | 5% |
| **Total** | **100%** |

For online-only matching, proximity should be removed or reduced and the remaining weights normalised.

**FR-016 — Explainable fit (P0)**  
Show concise reasons such as:
- Both want to build strength.
- Both are available on weekday evenings.
- Both prefer structured check-ins.
- Both selected online accountability.

**FR-017 — Score transparency (P0)**  
If a numerical compatibility score is displayed, label it as an estimated match score. Do not imply scientific certainty or guaranteed success.

**FR-018 — Preference enforcement (P0)**  
Explicit user preferences must be treated as eligibility constraints, not merely ranking signals.

**Acceptance criteria**
- Candidates who fail hard eligibility preferences are excluded.
- Missing optional data does not automatically make a candidate incompatible.
- The same input data and matching configuration produce reproducible ranking results.
- The product can explain the strongest compatibility factors.

### 7.5 Connection requests and mutual matching

**FR-019 — Send request (P0)**  
A user can send a connection request to an eligible profile only after completing required email/phone and photo verification. The recipient must also be photo-verified.

**FR-020 — Request state (P0)**  
Requests support pending, accepted, declined, withdrawn and expired states.

**FR-021 — Mutual connection (P0)**  
A mutual connection is created only when the recipient accepts a pending request.

**FR-022 — Duplicate prevention (P0)**  
Users cannot create duplicate active requests for the same pair and direction.

**FR-023 — Request controls (P0)**  
Recipients can accept or decline only after completing required email/phone and photo verification. Senders can withdraw pending requests.

**Acceptance criteria**
- Messaging is unavailable before a mutual connection is established.
- Both users can see the connection state.
- Declining a request does not reveal private information to the sender.
- A blocked user cannot send further requests.

### 7.6 Messaging

**FR-024 — One-to-one messaging (P0)**  
Mutually connected users can exchange text messages only while both accounts meet the required email/phone and photo-verification status. Unverified users cannot initiate or continue messaging.

**FR-025 — Message status (P1)**  
Support sent and delivered states. Read receipts are not required for MVP.

**FR-026 — Conversation controls (P0)**  
Users can block and report another user from the conversation.

**FR-027 — Safety guidance (P0)**  
Provide a reminder not to share sensitive personal information and to meet in public places for first in-person workouts.

**Acceptance criteria**
- Only mutual connections whose members both meet verification requirements can message.
- Server-side checks prevent unverified accounts from sending or accepting requests or sending messages, including through direct API calls.
- A blocked user cannot send messages to the blocker.
- Users can report a message or conversation with a reason.
- Message errors and network failures are communicated clearly.

### 7.7 Partnership commitment / pact

**FR-028 — Propose commitment (P0)**  
Either member of a mutual connection can propose a partnership commitment.

A commitment contains:
- Partnership name or goal.
- Activity type.
- Target frequency (for example, three sessions per week).
- Planned days or flexible weekly target.
- Online or in-person mode.
- Mutually agreed check-in cadence: after each workout or once per week.
- Start date.
- Optional notes.

**FR-029 — Mutual acceptance (P0)**  
A commitment becomes active only after the other person accepts it.

**FR-030 — Change commitment (P0)**  
Either partner can propose a change. The updated commitment takes effect only after both accept.

**FR-031 — Pause or end (P0)**  
Either partner can pause or end a commitment. The other partner is informed without blame-oriented language.

**FR-032 — Multiple partnerships (P0)**  
A user may have up to two active one-to-one fitness partnerships at a time. A partnership counts toward this limit once its commitment is mutually accepted and active. Pending connection requests and mutual connections without an active commitment do not count. A paused partnership continues to count toward the two-partner limit until it is ended.

**Rationale:** Two partnerships allow users to pursue different activities or accountability needs while keeping the initial experience focused and manageable. Validate this limit during the alpha.

**Acceptance criteria**
- A commitment cannot become active with only one person's approval.
- Both users see the same active commitment and its current version.
- A proposed change does not overwrite the active commitment before mutual acceptance.
- Ending a commitment does not automatically delete the underlying user accounts or message history.

### 7.8 Check-ins and accountability

**FR-033 — Partner check-in preference questionnaire (P0)**  
When two users move from a mutual connection toward creating a partnership commitment, present a short questionnaire asking how they would like to check in:
- **After each workout:** Each partner submits a brief check-in after a planned workout or activity.
- **Weekly check-in:** Each partner submits one progress update during the agreed week.

One partner proposes the cadence and the other must accept it as part of the commitment. The cadence is partnership-specific, not a global user setting. If the partners disagree, they can discuss and select another option before activating the commitment. Either partner can propose a cadence change later; it takes effect only after mutual acceptance.

**FR-034 — Check-in submission (P0)**  
A user can submit a check-in against an active commitment, following the mutually agreed cadence.

Check-in options:
- Completed planned activity.
- Partially completed / modified activity.
- Missed session.
- Need to reschedule.
- Weekly progress note (optional).

**FR-035 — Partner visibility (P0)**  
Both partners can see check-ins associated with their shared commitment.

**FR-036 — Weekly summary (P1)**  
Show planned versus reported activity for the current week.

**FR-037 — Supportive recovery (P0)**  
When a session is missed, offer rescheduling or a supportive message. Do not shame, publicly rank or penalise the user.

**FR-038 — Check-in editing (P1)**  
Allow a user to correct an accidental check-in, retaining an appropriate audit history.

**Acceptance criteria**
- Only a member of the partnership can submit or view its check-ins.
- A partnership cannot become active until both users accept the same check-in cadence.
- The check-in questionnaire is shown during partnership commitment setup, after mutual connection.
- Users can choose different cadences for their separate partnerships.
- A check-in records who submitted it and when.
- The UI distinguishes self-reported activity from automatically verified activity.
- Users can revise a plan without losing the historical record of previous check-ins.

### 7.9 Trust, safety and moderation

**FR-039 — Report user (P0)**  
Users can report profiles, messages or inappropriate behaviour with a reason and optional description.

**FR-040 — Block user (P0)**  
Users can block another user from profiles and conversations.

**FR-041 — Safety information (P0)**  
Provide safety guidance for meeting someone in person, including meeting in public and avoiding unnecessary disclosure of personal details.

**FR-042 — Profile moderation (P0)**  
Provide a basic operational process to review reports, hide content and suspend accounts.

**FR-043 — Platonic positioning (P0)**  
Clearly communicate that Tandemove is for platonic fitness partnerships. Dating solicitation and harassment are not acceptable.

**Acceptance criteria**
- Reporting is available without requiring the reporter to confront the other user.
- Blocking immediately prevents further contact and discovery between the accounts.
- Moderation actions are auditable and access-controlled.
- Safety policies are visible during onboarding and from account settings.

### 7.10 Notifications

**FR-044 — Essential notifications (P0)**  
Support in-app notifications for:
- New connection request.
- Request accepted.
- New message.
- Commitment proposed or updated.
- Partner check-in submitted.

**FR-045 — Notification preferences (P1)**  
Users can control non-essential notification categories and quiet hours.

**FR-046 — Push and email delivery (P1)**  
Push and email notifications may be added after the core in-app notification flow is validated.

**Acceptance criteria**
- Notifications do not expose sensitive content on a lock screen by default.
- Users can navigate from a notification to the relevant request, conversation or commitment.
- Notification delivery failure does not lose the underlying event.

## 8. Core business rules

1. A user must be 18 or older.
2. A user must complete required profile fields before discovery.
3. Discovery uses broad location only; exact home location is never displayed.
4. A connection requires recipient acceptance.
5. Messaging requires a mutual connection.
6. An active commitment requires acceptance from both partners.
7. Changes to an active commitment require mutual acceptance.
8. Blocking overrides all discovery and communication eligibility.
9. A user may pause discovery without deleting their account.
10. Check-ins are self-reported unless a future integration explicitly verifies activity.
11. Users can leave a partnership without needing the other person's permission.
12. Tandemove does not provide medical advice or guarantee fitness outcomes.

## 9. Key screens and screen-level requirements

| Screen | Required content and actions |
|---|---|
| Welcome / registration | Product purpose, platonic positioning, sign-up and age confirmation |
| Onboarding | Goals, activities, schedule, connection mode, accountability style and partner preferences |
| Discover | Recommended profiles, filters, compatibility reasons and connect action |
| Profile detail | Bio, goals, schedule, activity, broad location, compatibility and report action |
| Requests | Incoming and outgoing requests with clear states and accept/decline/withdraw actions |
| Partners | Mutual connections, active commitment status and partner actions |
| Conversation | Message history, composer, block and report |
| Commitment setup | Goal, cadence, days, mode, start date and partner approval |
| Accountability | Active commitment, check-in actions, weekly progress and rescheduling |
| My profile / settings | Edit preferences, pause discovery, notification controls, privacy and account deletion |

## 10. Product metrics and analytics

### 10.1 North Star Metric

**90-Day Sustained Partnership Rate**

Definition: Of all partnerships activated in a cohort, the percentage that remain active and have evidence of reciprocal participation during days 61–90.

Proposed qualifying rule: both partners submit at least one check-in in at least three of the four weeks in the final 30-day window, and the partnership has not been ended. Validate this definition during the pilot and avoid treating app check-ins as proof of actual exercise.

### 10.2 Funnel metrics

- Registration completion rate.
- Profile completion rate.
- Discovery-to-profile-view rate.
- Profile-view-to-request rate.
- Request acceptance rate.
- Mutual connection-to-first-message rate.
- Mutual connection-to-commitment activation rate.
- Commitment-to-first-check-in rate.

### 10.3 Retention and quality metrics

- 7-, 30-, 60- and 90-day active partnership rates.
- Reciprocal weekly check-in rate.
- Median time from mutual connection to commitment.
- Partnership pause and termination rates.
- User-reported match quality and safety.
- Report and block rates, with qualitative review.

### 10.4 Guardrail metrics

- Harassment and abuse reports per active user.
- Time to review high-severity reports.
- Block rate after first message.
- Profile abandonment during onboarding.
- Notification opt-out rate.
- Discovery supply coverage by city, schedule and activity.

### 10.5 Suggested event taxonomy

| Event | Key properties |
|---|---|
| `signup_completed` | auth_method, country |
| `profile_completed` | completion_time, selected_modes |
| `discovery_viewed` | filters, result_count |
| `profile_viewed` | candidate_id, compatibility_band |
| `connection_requested` | recipient_id, mode |
| `connection_accepted` | request_age_hours |
| `message_sent` | conversation_id |
| `commitment_proposed` | activity, frequency, mode |
| `commitment_accepted` | time_to_accept |
| `checkin_submitted` | checkin_type, commitment_id |
| `partnership_paused` | reason_category |
| `partnership_ended` | reason_category |
| `user_report_submitted` | report_category |
| `user_blocked` | surface |

Use pseudonymous internal identifiers where possible. Do not place message text, precise location or sensitive profile data in analytics events.

## 11. Non-functional requirements

### Security and privacy
- Encrypt data in transit and at rest.
- Use secure authentication and access control.
- Enforce server-side authorisation for profiles, messages, commitments and check-ins.
- Prevent users from accessing another partnership's private data.
- Apply data minimisation and documented retention rules.
- Provide account deletion and privacy controls.
- Keep secrets and credentials out of source control.

### Performance and reliability
- Target p95 API response time below 500 ms for common read operations under expected MVP load, excluding third-party delivery latency.
- Discovery results should load progressively and support pagination.
- Failed network requests should provide retry options without duplicating requests or check-ins.
- Store important state changes durably; do not rely on client-only state for production workflows.

### Accessibility and usability
- Support responsive mobile-first layouts.
- Meet WCAG 2.2 AA as a target for core user journeys.
- Support screen readers, keyboard navigation, sufficient contrast and clear focus states.
- Use plain, non-judgemental language.
- Avoid relying on colour alone to communicate status.

### Observability
- Capture application errors and service health.
- Track notification delivery outcomes.
- Log moderation actions with appropriate access controls.
- Do not log message content or sensitive personal data unnecessarily.

## 12. MVP release boundaries

### Release 1 — Private alpha

- Invite-only cohort recruited in Toronto, Boston and New York City.
- Mixed-gender tester recruitment, with matching controlled by each user's explicit preferences and consent.
- Registration and age eligibility.
- Basic profile onboarding and editing.
- Discovery and filters.
- Compatibility explanations.
- Connection requests and mutual acceptance.
- One-to-one messaging.
- Basic commitment creation and mutual acceptance.
- Check-ins.
- Block and report.
- Basic internal moderation workflow.
- Product analytics for the core funnel.

### Release 1.1 — Pilot improvements

- Better recommendation ranking informed by pilot data.
- Weekly summaries and reminders.
- Notification preferences.
- Improved profile verification and moderation operations.
- More than one active partnership, if user research supports it.

### Later releases

- Small accountability groups.
- Gym and activity community partnerships.
- Wearable integrations.
- Richer activity history.
- Challenges and shared milestones.
- Premium features, only after value and willingness to pay are validated.

## 13. MVP acceptance and launch criteria

The MVP is ready for a controlled pilot when:

1. A new eligible user can register and complete onboarding.
2. A user can discover relevant profiles and understand why they are recommended.
3. A user can send a request and the recipient can accept or decline.
4. Messaging is available only after mutual acceptance.
5. Both users can agree on a commitment and see the same active plan.
6. Both users can submit and view check-ins.
7. Users can pause discovery, block and report other users.
8. Core account, messaging and partnership data are protected by server-side access controls.
9. Analytics capture the agreed funnel events without sensitive payloads.
10. A moderator can review a report and take an appropriate action.
11. Critical user journeys pass functional, accessibility and security testing.
12. Privacy policy, terms, community guidelines and safety guidance are available before public launch.

Do not use arbitrary engagement targets as proof of product-market fit. Establish baseline conversion and retention during a small pilot, then set evidence-based targets.

## 14. Product decisions and remaining open questions

### 14.1 Decisions made for the initial alpha

1. **Launch geography:** Toronto, Boston and New York City.
2. **Alpha cohort:** A mixed-gender, invite-only group recruited through the founder's existing friend networks.
3. **Online discovery:** Online-only partnerships can connect users across the three alpha cities; in-person discovery remains local to the user's city and reasonable area.
4. **Partner preferences:** Matching must respect each user's explicit partner preferences and consent. Mixed-gender recruitment does not imply universal cross-gender matching eligibility.

These are initial alpha decisions and can be revisited using pilot evidence.

### 14.2 Remaining open questions

1. **Active partnerships:** Should the first release allow one active partnership or a maximum of two?
2. **Profile identity:** Are real profile photos required, or are approved avatars sufficient for the alpha?
3. **Gym and venue selection:** Should users enter gym names manually, or should we integrate a venue directory? How should parks and outdoor activities be represented?
4. **Verification:** Is email or phone verification sufficient for the private alpha, or is optional enhanced verification needed?
5. **Check-in cadence details:** The alpha supports post-workout or weekly check-ins selected mutually during commitment setup. Validate whether additional cadence options are needed after pilot feedback.
6. **Messaging and moderation:** Which content safeguards are required, who reviews reports, and what response-time targets can the alpha team realistically meet?
7. **Privacy and retention:** What are the data retention, deletion and user-data access rules for Canada and the United States?
8. **Alpha cohort balance:** How many active testers can we recruit in each city, and is there sufficient variety in schedules, activities and partner preferences to make discovery useful?
9. **Gender preference UX:** What inclusive options and visibility controls should be offered, and how should we handle users whose preferences create very small candidate pools?

Do not treat the initial friend cohort as evidence of broad market demand. Validate match quality, safety and reciprocal partnership behaviour before expanding.

## 15. Risks and mitigations

| Risk | Mitigation |
|---|---|
| Insufficient local user density | Launch in a narrow geography or support online matching |
| Low request acceptance | Improve profile quality and explain compatibility |
| Match without follow-through | Make commitment activation and first check-in the key activation milestones |
| Harassment or unwanted contact | Mutual consent, blocking, reporting and moderation |
| Users feel judged after missed sessions | Supportive copy, flexible rescheduling and no public failure scores |
| False confidence in compatibility score | Explain the factors and label the score as an estimate |
| Too much onboarding friction | Progressive profile completion and only essential required fields |
| App engagement mistaken for real exercise | Clearly label self-reported activity and validate outcomes separately |

## 16. Dependencies

- Authentication and identity provider.
- Backend API and database.
- Matching and ranking service.
- Messaging infrastructure.
- Notification service.
- Analytics platform.
- Image storage and moderation.
- Internal moderation console or operational tooling.
- Legal review of privacy, terms, safety and local requirements.

## 17. Recommended delivery sequence

1. Validate user needs and safety expectations through interviews.
2. Finalise onboarding fields and matching eligibility rules.
3. Design and test the core user journeys.
4. Implement account, profile and discovery foundations.
5. Implement connection requests and messaging.
6. Implement mutual commitment and check-ins.
7. Add moderation, analytics and operational tooling.
8. Run an invite-only pilot.
9. Evaluate activation, reciprocal participation, safety and early retention.
10. Iterate before expanding geography or feature scope.

## 18. Definition of success for the first pilot

The first pilot should answer five questions:

1. Can users complete a profile without excessive friction?
2. Do recommendations feel relevant and trustworthy?
3. Can users form mutual connections and move into a real conversation?
4. Do partners agree on and follow through with a commitment?
5. Do users feel safe, supported and motivated to continue?

The pilot should combine behavioural data with interviews. A high number of profiles or connection requests alone is not evidence that Tandemove has solved the problem.

---

**Document status:** Version 1.5 draft. The initial alpha markets, a maximum of two active partnerships, mandatory real profile photos and photo verification before connection or messaging, mutually agreed post-workout or weekly check-in cadence, and no date-of-birth collection are agreed product decisions. Remaining product, legal, safety and technical decisions are still subject to review.
