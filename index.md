# Forge — Privacy Policy

**Version:** 1.3<br>
**Effective date:** 4 December 2026<br>
**Contact:** foreg.app.support26@gmail.com<br>
**Other languages:** [Русская версия](ru.html)

Forge ("Forge", "we", "us") is an Android app for logging strength workouts. This policy explains what
data Forge handles, why, who receives it, how long it is kept, and what choices you have.

## 1. Summary

- Your workouts, history, exercises, templates and settings stay **on your device**. We do not receive them.
- An account is **optional**. It is needed for the Pro payments; the AI features do **not** require one.
- The AI features (analysis and plan generation) are **optional** and work after a separate consent. In the free
  Android build they are available **without signing in** — with a local monthly limit on the device (3 successful
  generations per calendar month, shared between analyses and plans). When you run one, summary figures of your
  workouts are sent to our server and on to the AI provider, Anthropic. Your name, email and user ID are not sent
  to Anthropic.
- We **do not sell** your data, we **do not show ads**, and we **do not use analytics or tracking SDKs**.
- If you have a Forge account, see section 9 for instructions on how to delete it.
- A training profile (sex, birth date, experience, goal) is **optional**, is stored **on your device** and, if you
  fill it in, is used only to tailor the AI analysis.

## 2. Data that stays on your device

Forge works offline. The following is stored only in the app's private storage on your device:

- workouts, sets, exercises (including exercises you create), templates, history and progress figures;
- your weight-unit setting and interface language;
- your optional training profile (see below);
- saved AI analyses (up to the 100 most recent; older ones are deleted automatically);
- your answers to the AI Plan survey and the last generated plan until you save or discard it (see section 4).

We do not have access to this data. It is removed when you uninstall the app or clear its data.

**Your training profile (optional).** In the AI section the app can ask for a few details: sex, date of birth,
training experience and main goal. Every field is optional and you can skip, change or clear them at any time.
The profile is stored only on your device. It is used for one purpose: to tailor the AI analysis (section 4). We
do not sell it, we do not use it for advertising and we do not keep it on our server. The date of birth stays on
your device; only your age in years is sent, and only with an AI request.

**Android backup and transfer.** Forge's database is excluded from Android cloud backup (Google Drive).
When you move to a new phone with Android's direct device-to-device transfer (Android 12 and later),
the data may be copied to the new device. Your sign-in session is never backed up or transferred.
You can also create an export file in the app; where it is saved and who can read it is up to you.

## 3. Account (optional)

An account is **not required**: the workout diary, the AI analysis and the plan generation all work without
registration and without a Google sign-in. If you choose to sign in (in app versions that offer it, for example
for the Pro payments), you use **Sign in with Google**. We receive from Google:

- your email address and an internal account identifier;
- basic profile details that Google includes in the sign-in result (for example, your name and a link to your
  profile picture). Forge does not display your name or picture.

We use this to create and secure your account, to recognise you on later sign-ins and to apply AI usage
limits. Your sign-in session is kept on your device and is excluded from backup.

## 4. AI features: analysis and plan generation (optional)

The AI features need an internet connection and your **separate consent** (shown in the app
before the first request). You can withdraw consent at any time on the AI screen.

**Without an account (free Android build).** The AI features work without signing in: your consent is stored
on your device, and the monthly limit — **3 successful generations per calendar month per device, shared between
analyses and plan generations** — is counted locally and is not part of the data export. On the server, such
requests are logged in a de-identified daily journal (no user or device identifiers) to protect the service
budget. Clearing the app's data or reinstalling resets the local limit.

**What is sent when you request an analysis**

- summary figures for the period you choose (4, 8 or 12 weeks): number of workouts, frequency, total volume,
  volume by muscle-group category, top exercises by volume, personal records and progress signals;
- exercise names, including exercises you have named yourself;
- if you have filled in your training profile: your sex, your age (calculated on your device from the date of
  birth), your training experience and your goal; only the fields you filled in are sent;
- for the detailed analysis only: individual sets from the last 4 weeks (weight, repetitions and whether a set
  is a warm-up), together with the week of the period and the day of the week.

**AI Plan generation.** When you use the AI Plan Generation feature, the following data is sent to Anthropic
(through our server): your survey responses (days per week, workout duration, where you train and the split
type you choose), your goal and experience, and summary metrics of your workout history for the last 8 weeks
(how often you did each exercise, the days of the week you trained and which muscle groups you covered; no
weights, no individual sets and no exact timestamps). If you have filled in your training profile, your sex and
your age (calculated on your device from the date of birth) are sent as well; only the fields you filled in are
sent. Your goal and experience are taken from the survey if you changed them there, otherwise from your profile.
The names of the exercises available for the plan, including your own exercises that appear in your last 8 weeks
of history, are also sent. If you have no workout history, the plan is built without it.

The plan generation needs the consent version that covers it (version 2 of the consent); if you gave the earlier
consent, the app asks you to update it before you generate a plan, and the analysis keeps working. Your survey
answers are saved only on your device; they are not sent anywhere except with a plan request, are not added to
your profile or export file, and stay on the device when you sign out or delete your account. The last generated
plan is kept on your device until you save it as templates or discard it, and is also removed when you sign out
or delete your account. Templates are created only after you confirm the plan. AI-generated plans are
informational and are not medical advice.

**What is not sent:** your name, your email address, your user ID, your date of birth, exact timestamps of sets, or any data
outside the chosen period. Please do not put personal information into names of custom exercises: those names
are sent as part of the analysis.

**How the request travels.** Your app sends the request to our server (a function hosted at Supabase).
Two scenarios:

- **Without an account (free Android build).** Your consent for the AI features is checked and stored **on
  your device**; you can withdraw it on the AI screen. The server does not verify a sign-in and does not
  link the request to an account — there is none. Before forwarding the request to **Anthropic** (the Claude model), the server makes a de-identified
  entry in a daily journal: the date, the request type, the model name — **no user or device identifiers**.
  The journal protects the service budget; the content of requests never goes into it.
- **With an account** (published builds, paid access). The server verifies your sign-in and consent (the
  consent record is stored on the server) and links the request to your account in order to apply usage
  limits.

In both cases the request goes to **Anthropic**, which generates the analysis. The result comes back through
our server to your app.

**What we store about it.** We do **not** store the content of your requests or of the answers on our server.
We store only technical metadata about a request, in order to apply usage limits and keep the service
working: the time of the request, its type (short analysis, detailed analysis or plan generation), the model
name, token counts, and the result status or error code. For a signed-in request this metadata is linked to
your account; for a guest request it is de-identified (see above). Also — for an account only — we store
your consent record: the consent version and text you accepted, the time you accepted it and, if applicable,
the time you withdrew it; in the free Android build the consent is stored on your device. The analysis
itself is saved only on your device.

**Anthropic.** Anthropic processes the data it receives under its own terms and privacy policy
(<https://www.anthropic.com/legal/privacy>). We do not control how Anthropic handles data on its side.
AI analyses are informational and are not medical advice.

## 5. Who receives data

| Recipient | Role | Data |
|---|---|---|
| Google | Sign-in provider | Sign-in with your Google account (governed by Google's own privacy policy) |
| Supabase | Hosting provider of our account database and server functions (our processor) | Account data, consent record, request metadata, and the content of AI requests while they pass through the server function |
| Anthropic | AI provider | The AI request data described in section 4 |

We do not sell personal data, we do not share it for advertising, and we do not use it for profiling.
We may disclose data if required by law.

## 6. International processing

Our server infrastructure is hosted in Singapore, and Anthropic may process data in the United States and
other countries. Where the law requires safeguards for such transfers (for example for users in the European
Economic Area or the United Kingdom), we rely on the safeguards offered by our providers, such as standard
contractual clauses.

## 7. Legal bases (GDPR and similar laws)

| Purpose | Legal basis |
|---|---|
| Creating and operating your account | Performance of the service you request (Art. 6(1)(b)) |
| Sending your data to the AI provider for an analysis or a plan | Your consent (Art. 6(1)(a)), which you can withdraw at any time |
| Recording your consent, applying usage limits, preventing abuse and keeping the service secure | Our legitimate interests (Art. 6(1)(f)) and, for the consent record, our legal obligation to demonstrate consent |

Withdrawing consent does not affect the lawfulness of processing carried out before the withdrawal.

## 8. How long we keep data

| Data | Where | Retention |
|---|---|---|
| Workouts, history, exercises, templates, settings | Your device | Until you delete them or uninstall the app |
| Training profile (sex, date of birth, experience, goal) | Your device | Until you change or clear it, delete the app data or uninstall the app |
| Saved AI analyses | Your device | The 100 most recent; older ones are deleted automatically; you can delete any analysis yourself |
| AI Plan survey answers | Your device | Until you change them, delete the app data or uninstall the app; they stay when you sign out or delete your account |
| Last generated AI plan (not yet saved) | Your device | Until you save or discard it, sign out or delete your account |
| Account data (email, identifier, profile details from Google) | Our server | Until you delete your account |
| Consent record (for signed-in requests) | Our server | Until you delete your account. Withdrawing consent marks the record as withdrawn (with the time); it does not delete the record. In the free Android build the consent is stored on the device and goes away with the app data |
| AI request metadata (time, type, model, token counts, status; includes plan-generation requests) | Our server | Signed-in requests: until you delete your account. Guest requests (no account): a de-identified daily journal without identifiers; older entries are removed at the owner's discretion |
| Local monthly AI limit counter (free Android build) | Your device (a file excluded from backup and device transfer) | Until the app data is cleared or the app is reinstalled |
| Content of AI requests and answers | Not stored by us | Not applicable (Anthropic's own retention is governed by its terms) |

## 9. Your rights and choices

Depending on where you live, you may have the right to access, correct, delete, restrict or object to the
processing of your personal data, to receive it in a portable form, to withdraw consent, and to lodge a complaint
with a data-protection authority. In practice:

- **Your workout data** is on your device. You can view, edit, delete and export it in the app.
- **Withdraw AI consent:** AI screen → "Revoke consent". New AI requests stop immediately; analyses saved on your
  device and the usage counters on the server remain until you delete them or your account.
- **Delete your account (accounts only):** Settings → Account → "Delete account". Your account record, consent record and AI
  request metadata are deleted from our server immediately. Data on your device is not affected.
- **Delete your account without the app, or ask about the data we hold:** write to
  foreg.app.support26@gmail.com from the email address of the Google account. We will verify that the request
  comes from the account owner and respond within 30 days.
- **Delete a saved analysis:** AI screen → analysis history.

## 10. Security

Data sent between the app and our server is encrypted in transit (HTTPS/TLS). Access to account data is
restricted by access-control rules so that an account can reach only its own records, and the keys that give
full access to our database are kept on the server and never in the app. No method of transmission or storage
is completely secure, and we cannot guarantee absolute security.

## 11. Children

Forge is not directed to children. Do not use the account and AI features if you are under 16. The date-of-birth
field in the profile does not accept dates that make a person younger than 16. If you believe a child has provided us
personal data, contact us and we will delete it.

## 12. Changes to this policy

We may update this policy. The version and effective date at the top show the latest revision. If a change
affects what you consented to for the AI analysis (for example, a different provider or different data), the
app asks for your consent again before the next AI request.

## 13. Contact

foreg.app.support26@gmail.com

## 14. Version history

| Version | Date | Changes |
|---|---|---|
| 1.3 | 4 December 2026 | Described the guest mode of the free Android build: AI analysis and plan generation work without an account; consent is stored on the device and withdrawn there; the monthly limit of 3 successful generations is local, per device, shared between analyses and plans; server-side guest requests are logged in a de-identified daily journal without identifiers; account sections scoped to versions and accounts where sign-in applies |
| 1.2 | 17 October 2026 | Described AI Plan generation: the survey answers (days per week, duration, location, split type), goal, experience, sex, age and an 8-week summary of workout history are sent to Anthropic; on-device storage of survey answers and the last generated plan; consent version 2 for plan generation |
| 1.1 | 10 October 2026 | Added the optional training profile (sex, date of birth, experience, goal): stored on the device, age and the other fields sent with AI requests; the minimum age is now 16 everywhere (previously 13, or 16 in the EEA) |
| 1.0 | 8 October 2026 | First version |
