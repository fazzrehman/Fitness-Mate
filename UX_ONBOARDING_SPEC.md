# Tandemove — Onboarding UX Specification

**Document:** UX and screen-level onboarding specification  
**Version:** 1.0  
**Status:** Draft for design and engineering review  
**Product:** Tandemove  
**Related source:** `PRODUCT_SPEC.md` v1.5  
**Initial alpha:** Toronto, Boston and New York City; invite-only, mixed-gender cohort

---

## 1. Purpose and experience principles

This document defines the first-time user onboarding experience for Tandemove. The goal is to collect enough information to produce relevant fitness-partner recommendations without making onboarding feel like a long registration form.

**Experience promise:** Tell us what you want from fitness and the kind of partner who will help you show up. We'll use that information to help you find a compatible person.

### Design principles

1. **Seven focused steps:** Keep the core profile journey to seven steps, with a visible progress indicator.
2. **Progressive disclosure:** Ask only for information needed at this stage. Defer partnership-specific questions until two users mutually connect.
3. **Low friction:** Prefer clear choices, multi-select chips and short inputs over long free-text forms.
4. **User control:** Explain optional fields and allow profile preferences to be edited later.
5. **Trust and safety:** Require an explicit 18+ attestation and a real profile photo. Require photo verification before a user can connect or message.
6. **Honest verification:** A selfie-to-photo check confirms a profile-photo match; it does not, by itself, prove age, background or that a person is safe.
7. **Inclusive matching:** Partner gender preferences are optional. Do not assume a mixed-gender alpha cohort means everyone is open to matching with everyone.
8. **Accessible by default:** Support screen readers, keyboard navigation, clear focus states, adequate contrast and text labels that do not rely on colour alone.

## 2. Decisions incorporated

The following are confirmed product decisions:

- **Age eligibility:** 18+ only.
- **Date of birth:** Not collected in the MVP.
- **Age confirmation:** Explicit self-attestation that the user is at least 18.
- **Partner gender preferences:** Optional; users can leave the preference unset.
- **Profile photo:** A real, recent photo is required and uploaded during onboarding.
- **Photo verification:** Required before sending or accepting connection requests and before messaging. It is not required to browse in read-only mode.
- **Flow:** Retain the proposed seven-step onboarding sequence.
- **Initial cities:** Toronto, Boston and NYC.
- **Alpha cohort:** Mixed-gender, invite-only friends and trusted contacts.
- **Check-in cadence:** Not asked during onboarding. It is agreed by both partners during commitment setup after a mutual connection.
- **Active partnerships:** Maximum of two active one-to-one partnerships per user.

## 3. Entry, account and eligibility flow

Account creation and the eligibility gate happen before the seven profile steps.

### 3.1 Welcome and account creation

**Purpose:** Explain Tandemove and allow the user to create an account.

**Content:**
- Product name and tagline: “Better together. Stronger every day.”
- Supporting copy: “Find your people. Share your goals. Keep showing up.”
- Brief explanation that Tandemove is for platonic fitness partnerships.
- Email or supported phone registration.
- Terms, privacy and community-guideline links.

**Primary action:** Create account / Continue.

### 3.2 Age eligibility attestation

Ask the user to confirm: **“I confirm that I am 18 years of age or older.”**

- Required checkbox or equivalent explicit confirmation.
- Do not ask for date of birth.
- If the user does not confirm, stop account onboarding and do not enable discovery.
- Record the attestation and timestamp as an eligibility event, not a date of birth.
- Do not imply that photo verification proves age.

### 3.3 Email or phone verification

Verify the selected email address or phone number. This account-channel verification is distinct from photo verification.

After account and age steps, the user can proceed through onboarding and may browse eligible discovery profiles in read-only mode once the required profile information is available. They cannot send or accept connection requests or message until photo verification succeeds.

---

## 4. Seven-step onboarding flow

Show a progress indicator such as “Step 2 of 7”. Provide Back and Continue actions. Save progress automatically after each successful step. Clearly mark optional questions.

### Step 1 — About you

**Purpose:** Create a basic profile and establish the user's pilot city.

**Questions and fields:**

| Field | Input | Required | Rules |
|---|---|---:|---|
| Display name | Short text | Yes | 2–40 characters; trim leading/trailing spaces |
| City | Single-select | Yes | Toronto, Boston or New York City for alpha |
| Languages | Multi-select | No | Use a maintained language list; allow multiple |
| Short introduction | Text area | No | Up to 300 characters; prompt: “Tell people a little about yourself” |

**Do not collect:** Date of birth, exact home address or precise live location.

**UX notes:**
- City should be clearly labelled as the user's general area, not an exact location.
- If a user is not in one of the three pilot cities, show a friendly alpha availability message rather than silently assigning a city.
- The introduction can be skipped and completed later.

**Validation and errors:**
- Display name is required.
- City is required for alpha discovery.
- Show inline, actionable errors; preserve all other entered data.

### Step 2 — Your fitness goals

**Primary question:** “What are you hoping to achieve?”

Allow selection of up to two primary goals:

- Build strength or muscle.
- Lose weight / improve body composition.
- Improve endurance.
- Improve flexibility and mobility.
- Build a consistent routine.
- Improve general fitness.
- Train for a specific event or challenge (optional follow-up text).

**Follow-up question:** “How would you describe your current fitness experience?”

- Beginner.
- Intermediate.
- Advanced.
- Getting back into fitness.

**Rules:**
- At least one goal is required.
- Maximum two primary goals.
- Experience level is recommended but may be skipped.
- Avoid language that shames users or assumes weight loss is the default goal.

### Step 3 — Your activities

**Primary question:** “What activities do you enjoy or want to try?”

Allow multiple selections:

- Gym / weight training.
- Running.
- Walking.
- Cycling.
- Swimming.
- Yoga.
- Pilates.
- Hiking.
- CrossFit / functional training.
- HIIT.
- Team or racquet sports.
- Other.

If “Other” is selected, show a short text field.

**Follow-up question:** “What are you mainly looking for in a fitness partner?”

- Someone to work out with.
- Someone to help me stay accountable.
- Mutual motivation and encouragement.
- Someone to explore different activities with.

Allow multiple answers if useful; require at least one.

### Step 4 — Your availability

**Question 1:** “Which days are you usually available?”

Multi-select Monday through Sunday.

**Question 2:** “What time of day works best?”

- Early morning (5 AM–9 AM).
- Morning (9 AM–12 PM).
- Afternoon (12 PM–5 PM).
- Evening (5 PM–9 PM).
- Late evening (after 9 PM).
- Flexible.

**Question 3:** “How often would you ideally like to exercise?”

- 1–2 days per week.
- 3–4 days per week.
- 5–6 days per week.
- Daily.
- Flexible / not sure yet.

**Rules:**
- Require at least one day and one time preference; “Flexible” counts as a valid selection.
- Store the user's time zone with their city for online matching.
- Treat availability as a preference signal, not a guarantee that the user is free.

### Step 5 — Your ideal fitness partner

**Question 1:** “How would you prefer to work out together?”

- In person.
- Online accountability.
- Either works.

Required; single-select.

**Question 2:** “Do you have a partner gender preference?”

Optional. If the user chooses to answer, offer inclusive, clearly worded options that allow them to express the genders they are open to matching with, including no preference. Do not require a selection. Do not infer a preference from the user's own gender. The final option labels and data model require inclusive UX and legal review before implementation.

**Question 3:** “What kind of accountability works best for you?”

- Regular check-ins.
- Encouragement and motivation.
- A partner who challenges me.
- Flexible and understanding support.
- A mix of these.

Allow multiple selections; at least one is recommended but may be skipped.

**Question 4:** “What matters most in a fitness partner?”

Select up to three:
- Similar fitness goals.
- Similar experience level.
- Overlapping schedule.
- Shared activities.
- Consistency and commitment.
- Positive and supportive attitude.
- Similar location (for in-person).

**Privacy note:** Explain why partner preferences are collected and that they are used to determine discovery eligibility. Users can edit them later.

### Step 6 — Your profile introduction and preview

**Purpose:** Help users present themselves clearly before uploading and verifying their photo.

**Prompt:** “Tell a potential fitness partner what you're working towards and what kind of partnership you're hoping to build.”

- Short introduction, up to 300 characters.
- Show a preview of the profile fields that will be visible to other users.
- Let users edit their display name, city, goals, activities and availability.
- Do not display private verification data or exact location.

If the user already wrote an introduction in Step 1, carry it forward rather than asking them to enter it again. Step 6 should focus on review and refinement, not duplicate data entry.

### Step 7 — Profile photo and verification

**Purpose:** Require a genuine profile image and explain the verification gate.

**Profile photo upload:**
- Upload a genuine, recent photo of the user.
- The user's face should be clearly visible.
- Do not accept avatars, stock images, celebrities or photos of another person.
- Provide crop, retake, replace and remove/re-upload controls as appropriate.
- Run image safety/moderation checks.
- Explain how the photo will appear to other members.

**Photo verification:**
- Explain that verification checks a live selfie against the uploaded profile photo.
- Verification is required before sending or accepting connection requests and before messaging.
- Verification selfie and any biometric-derived data must not be shown publicly.
- Show clear pending, verified, failed and retry states.
- Use a reputable third-party provider after privacy, security, retention and jurisdictional review. Do not build biometric matching from scratch for the alpha without specialist review.

**Completion behaviour:**
- A valid profile photo is required to complete the profile.
- The user may proceed to read-only discovery while photo verification is pending, if the provider supports asynchronous verification.
- Only verified users can send or accept requests and message.
- The verified badge means the platform's photo check passed; it is not a guarantee of character, background or safety.

---

## 5. Post-onboarding experience

After completing the seven profile steps, route the user to Discover.

### User states

| State | Browse | Send request | Accept request | Message |
|---|---:|---:|---:|---:|
| Account not verified by email/phone | No | No | No | No |
| Profile incomplete | No | No | No | No |
| Profile photo uploaded; photo verification pending | Yes, read-only | No | No | No |
| Photo verification failed | Yes, read-only | No | No | No |
| Photo verified | Yes | Yes | Yes | Yes, after mutual connection |

A user may browse only eligible profiles. Do not show unverified profiles as connectable candidates. Clearly label the current user's own verification state and provide a direct path to complete or retry verification.

### Discovery profile card should show

- Display name.
- City or broad area.
- Profile photo.
- Verified badge, when applicable.
- Primary fitness goals.
- Preferred activities.
- Availability summary.
- Partnership mode.
- Short compatibility explanation.

Do not expose exact location, verification selfie, date of birth or private verification-provider data.

---

## 6. Matching data captured by onboarding

| Matching dimension | Source fields | Initial use |
|---|---|---|
| Schedule compatibility | Days, time windows, frequency | Ranking |
| Goal alignment | Up to two goals | Ranking |
| Accountability style | Selected support preferences | Ranking |
| Activity preference | Selected activities | Ranking |
| Location / mode | City, in-person/online/either | Eligibility and ranking |
| Experience level | Self-selected level | Ranking |
| Partner preferences | Optional gender preference | Eligibility constraint where specified |

The initial proposed matching weights remain in `PRODUCT_SPEC.md` and should be treated as hypotheses to validate during alpha. Do not use optional missing values as automatic incompatibility.

---

## 7. Navigation, progress and interaction requirements

- Display “Step X of 7” and a progress bar.
- Provide Back and Continue actions on each step.
- Preserve previously entered values when navigating backward.
- Autosave after each successful step and recover progress after app closure or network interruption.
- Allow skipping optional questions.
- Use clear required/optional labels.
- Prevent duplicate submissions on repeated taps.
- Provide loading, success, empty and error states.
- Ensure controls are keyboard accessible and screen-reader labelled.
- Do not use colour alone for selection, validation or verification status.
- On small screens, keep the primary action visible without obscuring content.

### Suggested completion events

- `onboarding_started`
- `age_attestation_completed`
- `account_channel_verified`
- `onboarding_step_completed` (step number, no free-text answers)
- `profile_photo_uploaded`
- `photo_verification_started`
- `photo_verification_completed`
- `photo_verification_failed`
- `onboarding_completed`
- `discovery_first_viewed`

Do not send date of birth, profile introduction, selfie images, biometric templates, message content or precise location to analytics.

---

## 8. Error and edge cases

1. **User does not attest to 18+:** Stop onboarding and do not enable discovery.
2. **User is outside the alpha cities:** Explain current availability and offer a waitlist only if the team is prepared to operate one.
3. **Photo upload fails:** Preserve the rest of the profile and allow retry.
4. **Photo is rejected by moderation:** Explain the reason at a useful level and allow another upload.
5. **Verification provider is unavailable:** Keep the status pending; allow read-only browsing if policy permits; do not enable connection or messaging.
6. **Verification fails:** Explain next steps and provide a retry/support path; avoid exposing sensitive provider details.
7. **User changes profile photo after verification:** Re-evaluate whether re-verification is required. Do not silently retain a verified badge if the verified image no longer matches.
8. **User changes partner preferences:** Apply updated eligibility rules to future discovery results.
9. **User closes the app mid-onboarding:** Restore saved progress without losing completed steps.
10. **Network interruption:** Show retry affordances and prevent duplicate profile or verification submissions.

---

## 9. MVP acceptance criteria

The onboarding experience is ready for alpha when:

1. A user can create an account and explicitly attest to being 18+ without entering a date of birth.
2. The user can complete the seven profile steps with clear progress and back navigation.
3. The user can select one or two fitness goals and multiple activities.
4. The user can specify availability, partnership mode and optional partner gender preferences.
5. The user must upload a real profile photo.
6. The user can browse in read-only mode while photo verification is pending or failed, subject to account and profile eligibility.
7. The user cannot send or accept connection requests or message until photo verification succeeds.
8. Verification status is enforced server-side, not only by hiding client-side buttons.
9. Users can edit profile information and matching preferences after onboarding.
10. No date of birth, exact home address or verification selfie is displayed publicly.
11. Optional questions can be skipped and progress is saved.
12. Analytics capture onboarding funnel events without collecting sensitive answers or media.

---

## 10. Open UX and implementation decisions

These items need design, provider or legal validation before implementation is final:

1. Final inclusive labels and data model for partner gender preferences.
2. Photo verification provider, liveness approach, fallback and appeal process.
3. Whether verification is synchronous or asynchronous during the alpha.
4. Photo moderation provider and human-review workflow.
5. Whether users outside the three alpha cities can join a waitlist.
6. Whether age-range display is useful; it is not required for MVP and must not be inferred from photo verification.
7. Final copy and placement for privacy, community guidelines and photo-use consent.

**Document status:** Version 1.0 draft. This UX specification reflects the confirmed onboarding decisions and remains subject to design, accessibility, privacy, safety and implementation review.
