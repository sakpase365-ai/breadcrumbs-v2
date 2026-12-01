# AGENTS.md — Breadcrumbs

> **This file is the single source of truth for Cursor, Codex and Claude Code.** It is generated from the current build: the "Breadcrumbs — Walkthrough Prototype" canvas in Claude (handoff dated December 1, 2026). Visual references for every screen are in `docs/prototype/`.
>
> **Supersedes** the June 2026 "v2 Compressed Single-Flow" brief (parent-only MVP, navy/gold tokens, letter delivery), archived at `docs/archive/AGENTS.v2-2026-06.md`. Do not build from the archive.

**Product:** Breadcrumbs (repo `sakpase365-ai/breadcrumbs-v2`; the older `sakpase365-ai/legacy-wisdom-stream` repo is not this build)
**Maintained by:** MANNA Holdings LLC
**Local project root:** this folder (`~/Developments/breadcrumbs-v2`). The Xcode project at `~/Developments Projects/Xcode/Breadcrumbs` is not part of this build unless explicitly asked.

---

## 00 — Working agreement for AI coding tools

- **Read this whole file before writing code.** First task in any new session: inspect the existing schema (`supabase_*.sql`) and `src/app` routes, and report how they map to §03 and §04 before changing anything. §13 records what the code does today; §01–§11 describe the target.
- **Extend, never rewrite.** Reconcile the proposed route and table names below with what exists; add columns and policies to existing tables rather than duplicating them.
- **Precedence:** §01 Locked constraints win over the screen map (§03) where they disagree (for example, §01 says no bottom tab bar). When this file conflicts with a request, stop and ask.
- **Every PR includes:** migration (tables + RLS + policies together), Edge Function changes, UI, and tests.
- **Required tests:** RLS tests for every new table (owner, ancestor, descendant, non-member, minor); `family-agent` tests proving it never returns text that is not in `transcript_segments` / `entry_segments` and returns insufficient evidence with zero valid segments.
- **Never introduce:** AI first-person speech as a Giver, voice synthesis, client-side Claude calls, service-role keys in client code, hardcoded user IDs, fixtures imported by app code, new colours, italics, chat bubbles.
- **Cursor and Codex on the same repo:** one branch per tool per task; never edit the same migration in parallel; merge only after review.
- **Keep this file current.** Any decision made in Claude is written back here first; the tools build only from this file.

---

## 01 — Locked constraints

- Extend the existing repo. Supabase owns database, auth and storage.
- Every Claude API call runs in a Supabase Edge Function. Browser holds the anon key only; service role key stays in function secrets.
- RLS on every table; new policies ship in the same migration as the table.
- Givers write only their own content. Receivers read only linked Giver corpora. Giver and Receiver are relationships, not account types: the same person can receive from a parent and give to their children.
- Content flows down the line only: Dad → Son → Grandson → onward. Each generation can ask any ancestor above it; nothing flows back up. The only upward signal is a prompt suggestion, which carries no content.
- The family is a tree that can grow in both directions. A grandparent can join after the rest of the family, by invite from their child. Their entries flow down to every descendant at once: the son can ask Grandpa or Grandma, and the grandson can too. Each person has up to two parents, so a line can hold several ancestors at every generation.
- Every AI response carries source references. No hardcoded identities or user IDs.
- Safety first, the same for every reader (no assumption about age, no wording around a parent). Two levels, detected server-side before retrieval, never answered with a quote. Crisis or self-harm: 988 Suicide & Crisis Lifeline, 911 if in immediate danger, and "Reach out to someone you trust right now." Urgent but not a crisis (feeling unsafe, being pressured, needing help now): one plain line, "This sounds like something to talk through with someone you trust right now." Copy reviewed by a qualified professional before launch.
- Just ask: no person selector. A name the family uses (from `known_as` and relationship) narrows the search to that person; otherwise everyone the viewer can ask is searched, nearest generation first, and the reply says whose words were found.
- Honest partial matches with one third-person line; quotes appear whole after the status line (never streamed); every quote shows who, their age when recorded, and the date.
- Unanswered questions become optional prompts at the top of that person's Leave screen ("Your son wondered"), ahead of the prompt library (faith, money, work, marriage, loss, parenting, forgiveness, untold stories).
- Not a way to reach people: Breadcrumbs is only for reading and asking about what the family recorded. No calling or messaging of any kind, no Call or Message buttons, no dialer links, and no phone numbers kept beyond sign-in and invite delivery. The only signal to a living Giver is the prompt loop.
- Whole thoughts only, never summaries: every excerpt shown anywhere is a complete thought in the person's own words, cut at sentence or pause boundaries. Nothing summarises or rewrites what they said.
- "Did you know" on the Agent home: one rotating verbatim passage from anyone the viewer can ask (unseen and newest first, age-filtered, Givers can exclude entries), with play and Open entry; optional weekly notification chosen by the viewer.
- Standard text sizes; the system text-size setting (Dynamic Type) is supported on every screen.
- The agent never speaks as the Giver. Answers lead with the Giver's verbatim recorded or written words, in their first person, with a play button for audio; the agent's own text stays third person and minimal.
- Launch languages: English, Spanish and French, for recording, questions, translation and the interface. The data model stays language-agnostic so more can be added without a migration. The original words are always the source. A Receiver who reads another language sees a translation beside the original, labelled as a translation, never in place of it.
- Traditional sign-in, kept simple: open the app with **Face ID or a 6-digit security code the person creates**. On a new phone or reinstall: text code to their number, then their security code (two-step). Forgotten code → reset by email code. Lost number → email code + security code. No passwords, no device approvals, nothing involving other Family members.
- One continuous account per person, from child to adult. Capabilities unlock by life stage: child 10–12 and teen 13–17 ask only; recording breadcrumbs begins at 18. The person and their history never move to a new account.
- Profile data (age, birthplace) may give context to an answer but is never a source: `family-agent` does not pass profile fields to Claude as answerable material.
- App shell modelled on ChatGPT and Claude mobile: round menu button left, grouped New + More right, and a home screen like ChatGPT's first screen (updated November 30): one centered headline, the composer card directly under it, a small tray (Ask: Did you know · Family; Leave: Your breadcrumbs · Family) and one suggestion line. No bottom tab bar: people who can both ask and leave get an Ask \| Leave toggle in the top bar; Family and history live in the left menu. What people see follows what they can do, never a role label: an eldest Giver opens to Leave, anyone under 18 opens to Ask. 
- Feeding the Family Agent (December 1): onboarding asks one optional question, "What's one thing your family should always remember about life?" Each answer becomes a value, asked about in four steps one question at a time (Meaning, Story, Source, For them). Leave suggests one question at a time: a family member's question first, then a milestone, then the next open step. Your values and Import what you've already written live on Leave. Scripture is stored apart from the person's words. Full detail in §10 below.
- Scripture translation (December 1), set by where the person is using the app: **United States → King James Version (KJV)**; **outside the United States → World English Bible (WEB)**; **location unknown → WEB**. Applies to built-in Scripture lookup and every verse the Family Agent pulls in. Every verse is labelled with its translation, e.g. "Psalm 23:1 (KJV)". Scripture a family member quoted inside their own breadcrumb stays exactly as they saved it.
- Voice is a full-screen orb (Ember radial gradient that breathes with the voice), a timer, the prompt, the live transcript, then + (photo), Pause and a labelled Done that goes to Review. Nothing is discarded from this screen. Recording is saved on the phone in short pieces as it goes and uploads resume, so a closed app or a phone call never loses a story.
- Preserve the Expo / React Native + EAS Build path for iOS.

## 02 — What stays in the prototype

- The Giver / Receiver role switch and the walkthrough step list. In production there is no switch: what a user sees depends on whose corpus they are in (their own, or a linked parent's), resolved from auth and `family_links`.
- The fixture corpus (“When the shop closed”), the 4× recording timer, simulated indexing and playback.
- Keep fixtures in a prototype-only folder (e.g. `/prototype` or Storybook) that app code never imports; gate any preview route on `NODE_ENV !== 'production'`.

## 03 — Screen and state map

### 0 — Invite your family (Founder, one screen)

- **Route / components:** `app/(onboarding)/invite/page.tsx` RelationshipChips, NameField, PhoneField, InviteButton, InvitedList, FamilyCode
- **Data + server:** Each Invite inserts a `family_members` row and calls `send-invite` (text by default; message: "You have been added to join \[family name\] on Breadcrumbs as \[role\]. Tap to join: \[link\]"); family code created automatically on first sign-up
- **States to build:** Pick who they are (Dad, Mom, Grandparent, partner, Son, Daughter, someone else) → first name → mobile number → **Invite**, which sends immediately (no extra step). Son/Daughter can be marked Under 18: no invite, phone set up later from the Family tab. Undo per row. "Skip for now" and Continue go to the app.

### 0b — Accept invite (Invitee, Join + 3 steps)

- **Route / components:** `app/(onboarding)/join/[token]/page.tsx` InviteSummary, CodeEmailTerms, SecurityCodeKeypad, Welcome
- **Data + server:** `accept-invite` verifies the single-use token; Supabase Auth verifies the text code sent to the invited number; account created and attached to the listed member
- **States to build:** Invite summary: "You have been added to join \[family name\] as \[role\]." (role as the inviter set it, e.g. Marcus's Dad), plus "Invited by" → Join → text code + email + 18+ terms → create security code → re-enter with Face ID switch → welcome with one easy first question. "This isn't me" alerts the inviter. Profile details (photo, birthplace) move to Settings and the first week.

### 1 — Leave a breadcrumb (Leave tab)

- **Route / components:** `app/(app)/leave/page.tsx` EmptyState (mark + "Leave a breadcrumb"), PromptRows, PillComposer (+, text, dictate, Ember voice / send), AttachSheet (photo, video)
- **Data + server:** Reads up to three optional prompts: Receiver suggestions first ("Your son wondered"), then the prompt library
- **States to build:** Empty, prompt chosen ("Answering: …" above the pill, removable), typing (voice button becomes send), text saved, photo / video picked

### 1b — Voice (Full screen)

- **Route / components:** VoiceScreen: Orb, Timer, LiveTranscript, Pause, Done. Web: MediaRecorder. iOS: expo-audio. Shared with Ask out loud
- **Data + server:** Local blob only; nothing uploads until Save
- **States to build:** Recording, paused, max length auto-stop, mic permission denied, Done → Review

### 1c — Review (The only screen after recording)

- **Route / components:** Same route. EntryTitleField (suggested from the transcript), LocalPlayer, TranscriptPreview
- **Data + server:** Title edit on local draft; "Responding to …" line when linked to an answer
- **States to build:** Playback, re-record, save → back to Leave with "Saved. Your family can ask about this in a minute.", upload retry

### 2 — A saved breadcrumb (From the menu)

- **Route / components:** `app/(app)/entries/[id]/page.tsx` EntryHeader, Player, TagList, Transcript
- **Data + server:** Processing (transcribe → tag → index) runs in the background via `process-entry` and Realtime; no processing screen is shown
- **States to build:** Play, tags, transcript; ⋯ keep out of "Did you know", fix transcript; failed processing shown as a quiet retry

### 3 — Ask home (Ask tab)

- **Route / components:** `app/(app)/ask/page.tsx` EmptyState (mark + "What would you like to know?"), DidYouKnow, SuggestionRows (three, one per person first), PillComposer
- **Data + server:** Ancestors from `family_links`; starters only from what each person recorded
- **States to build:** Empty, typing, dictating (13+), Ask out loud (13+, opens the Voice screen), no one to ask yet

### 3a — Who to ask (Replaced by just ask)

- **Route / components:** No picker. The question itself names the person ("Dad, …"); `known_as` aliases resolve it
- **Data + server:** Ancestors resolved by walking `family_links` upward; labels relative to the viewer
- **States to build:** Named person, no name (nearest generation first), name not found (searches everyone the viewer can ask)

### 3b — Answer thread

- **Route / components:** `app/(app)/ask/[threadId]/page.tsx` Thread, Turn, AnswerBlock, SourceLine, RelatedQuestions, pinned Composer
- **Data + server:** One `family-agent` call per turn with prior turns as context; rows in `agent_threads` + `agent_queries`
- **States to build:** Question right-aligned; status line only while searching or when nothing is found; whole quote; **one source line** ("▶ Dad · 'When the shop closed' · recorded at 74 · 0:14–0:34", ≥ 48 pt) that opens the source and plays from the cited moment; related questions

### 3c — Answer turn

- **Route / components:** AnswerBlock, SourceLine
- **Data + server:** Response `status: "answered"` with ≥1 citation
- **States to build:** Answered; source line tap; multiple citations listed as further source lines; related questions hidden once asked

### 4 — Source

- **Route / components:** `app/(receiver)/sources/[entryId]/page.tsx?t=14` SourcePlayer, TranscriptView
- **Data + server:** Signed URL for the original recording; `transcript_segments` with start / end seconds
- **States to build:** Paused at cited start, playing, seek by line, cited span highlighted, back to thread, media unavailable

### 5 — No source

- **Route / components:** Turn variant inside the thread
- **Data + server:** Response `status: "insufficient_evidence"`, empty citations; optional insert into `prompt_suggestions`
- **States to build:** Plain statement; suggest-as-prompt sent; add-your-own offered

### 6 — Add your own breadcrumb (Adults)

- **Route / components:** Opens the **Leave** tab with "Responding to Dad's 'When the shop closed'" above the composer; same Recorder → Review → Save
- **Data + server:** Insert into `entries` with `giver_id = auth.uid()` and `responds_to_entry_id`; same `process-entry` pipeline
- **States to build:** Linked, unlinked (remove the link), voice or text; "Your breadcrumb is saved and linked to this answer" in the thread. No separate screen

### 7 — Family (Family tab)

- **Route / components:** `app/(app)/family/page.tsx` FamilyHeader, GenerationGroup, MemberRow, InviteCard (same component as onboarding), FamilyCode
- **Data + server:** `family_members` grouped by generation relative to the viewer; entry counts
- **States to build:** Joined, invited, listed, not connected (child without a phone), minor (no invite card); invite inline: who → name → number → Invite; family code with Copy

### App shell (Everyone)

- **Route / components:** TopBar (MenuButton or BackButton, New + More), TabBar, MenuDrawer (tabs, history for the current tab: conversations on Ask, your breadcrumbs on Leave; your name at the bottom opens Settings), MorePopover (actions for this screen only, hidden when there are none)
- **Data + server:** Tabs from life stage + links: `can_record`, has ancestors, has descendants
- **States to build:** Tab bar only on the three home screens; back button on every deeper screen

### Settings (From the menu)

- **Route / components:** `app/(app)/settings/page.tsx` ProfileCard, SignInSection (security code, Face ID, phone, email, sign out, sign out on all devices), ThemeControl (Match phone / Light / Dark), NotificationToggles, BreadcrumbStewardship, AccountRows
- **Data + server:** `profiles`, `user_devices`, steward table; deletion starts a 30-day hold with a keep-for-family choice
- **States to build:** Adult, eldest Giver (no "Did you know" toggle), minor (devices and deletion read-only, enforced server-side); Delete account flow (choose keep or delete breadcrumbs → confirm → scheduled, with cancel); also opened from your own row on the Family tab. Appearance defaults to Match phone

### Three dots (Per screen)

- **Route / components:** MoreMenu with 0–3 actions
- **Data + server:** Conversation: suggest last question as prompt, delete. Leave: discard what you started. Review: discard recording. Saved entry: keep out of "Did you know", fix transcript. Family (adults): invite someone. None on Ask home, Source, Settings
- **States to build:** Hidden when empty; destructive items in a warm red; confirmation message after each action

### Light / dark (Everyone)

- **Route / components:** App-wide theme provider. Never derived from role
- **Data + server:** Persist on `profiles.theme`
- **States to build:** Light, dark, system (default). The prototype opens in dark to match the references

## 04 — Data model and RLS (one migration)

Enable RLS and create policies in the same migration as each table. Where a table already exists in the repo, add columns or policies to it instead.

| Table                        | Key columns                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     | Policy                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
|------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `profiles`                   | id = `auth.uid()`, full_name, known_as, pronoun, birth_year, birth_month (minors only, parent-entered, used to time stage changes), birthplace, photo_path, dob (optional, encrypted), dob_visible (default false), life_stage (`child` \| `teen` \| `adult`), guardian_visibility (`full` \| `topics` \| `none`), theme. No role column                                                                                                                                                                                                                                                                                                                                                                        | Update own row only. Family members select name, known_as, pronoun, birth_year, birthplace and photo through a view; `dob` is returned only to its owner, or to the Family when `dob_visible` is true. Children's rows store birth year only and are managed by a parent.                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `families`                   | id, name, created_by                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            | Members select their Family. Created by any user; the creator becomes its first admin.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| `family_members`             | family_id, user_id (null until the person joins), display_name, listed_pronoun, listed_birth_year, listed_birthplace (what the admin entered; superseded by the person's own profile once they join), circle (`direct` \| `extended`), generation (relative to the Family root), relation (`father` \| `mother` \| `parent` \| `guardian` \| `wife` \| `husband` \| `partner` \| `son` \| `daughter` \| `stepchild` \| extended labels; a guardian is direct line, one generation up, same as a parent; up to three people who raised you), other_parent_member_id (set later from the Family page; defaults to the spouse only after the admin confirms), invited_by, status (`listed` → `invited` → `joined`) | Members select fellow members. The Family admin lists people by name during setup (status `listed`, no account yet). Sending an invite creates a `family_invites` row; accepting it attaches the invitee's `user_id` to their listed slot and confirms their relation. Removing a member cuts off their access and their entries' access in that Family.                                                                                                                                                                                                                                                                                                                                                              |
| `family_invites`             | id, member_id, channel (`sms` \| `email`), contact (encrypted; used only to deliver the invite and code), token_hash, sent_at, delivered_at, expires_at (7 days), accepted_at, otp_attempts, revoked_at                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | Admin creates, resends and revokes for their own Family; contact never shown to other members. Accept only through `accept-invite`: single-use token, one-time code sent only to the invited contact (Supabase Auth phone or email OTP), attempts limited, repeated failures lock the invite and notify the inviter. Raw token never stored. Children are never sent invites; a parent connects their phone from the Family page.                                                                                                                                                                                                                                                                                     |
| `family_links`               | giver_id → receiver_id (parent → child), relation label, status, invited_by                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     | Select where the user is either party. Created through an invite either party can start, accepted by the other. A child can have two parent links. A link added above an existing member (a grandparent joining later) extends reads to all of that member's descendants with no further step. Cycles rejected by a check trigger.                                                                                                                                                                                                                                                                                                                                                                                    |
| `entries`                    | id, giver_id, title, format, storage_path, duration_s, recorded_at, status, responds_to_entry_id (nullable)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     | Insert / update / delete where `giver_id = auth.uid()` and the author's `life_stage = 'adult'` (no breadcrumbs before 18; the app hides every add entry point for minors). Select where owner, or `can_read_corpus(giver_id)`: a SECURITY DEFINER function that returns true when the Giver is (a) a direct ancestor, found by walking active `family_links` upward with a recursive CTE (depth cap), or (b) an active **extended family** member (aunt, uncle, cousin and so on) of a Family the viewer also belongs to, with a higher generation than the viewer. Never true for anyone below the viewer, so nothing reads back up. `responds_to_entry_id` may only reference an entry the writer can already read. |
| `transcript_segments`        | entry_id, idx, start_s, end_s, text, language (BCP 47, detected and confirmable by the Giver)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | Select through the parent entry rule. No client write policy; written by `process-entry`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `segment_translations`       | segment_id, target_language (`en` \| `es` \| `fr` at launch), text, method (`machine` \| `family`), reviewed_by, created_at                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     | Readable by anyone who can read the segment. Machine translations are created by an Edge Function on demand; a family member fluent in both languages can correct one, recorded as `family`. Never used as a quote's source text.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| `entry_tags`, `entry_chunks` | entry_id, tag · entry_id, segment range, search vector                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          | Same as segments.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| `agent_threads`              | id, receiver_id, giver_id, created_at                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | Receiver selects / creates own rows; `can_read_corpus(giver_id)` must be true, so any ancestor up the line, never a descendant.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| `agent_queries`              | id, thread_id, receiver_id, giver_id, question, status, answer                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | Receiver selects own rows. Inserts only from `family-agent`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| `agent_citations`            | query_id, entry_id, segment_ids, start_s, end_s                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 | Select through the parent query. Inserts only from `family-agent`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| `prompt_suggestions`         | giver_id, receiver_id, text, status                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             | Receiver inserts for a linked Giver; Giver selects / updates own.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| Storage `recordings`         | Private bucket; path `{giver_id}/{entry_id}.m4a`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | Insert where first folder = `auth.uid()::text`. Select for owner, or where `can_read_corpus` is true for the folder's Giver. Originals are never overwritten.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |

## 05 — Edge Functions and the agent contract

### `process-entry`

- Called by the client after upload with the user JWT; verifies the caller owns the entry before switching to the service role.
- Transcription needs a speech-to-text provider: the Claude API does not transcribe audio. Store timed segments.
- Tagging runs through Claude. Retrieval index: Postgres full-text search to start, or a separate embeddings provider (Claude has no embeddings endpoint).
- Updates `entries.status` at each stage for the Realtime indexing view.

### `family-agent`

- Confirms the link with the caller's JWT (RLS does the check), then retrieves top segments from the thread's Giver only. The asker's own breadcrumbs, and any other corpus, never enter retrieval for that thread.
- Answers are the Giver's own words: Claude selects the passages that answer the question and returns them by segment ID, verbatim, in the Giver's first person. Claude may add at most one short third-person line of context (for example, "His recordings don't talk about money directly. This is the closest he came:"). Claude never writes sentences in the Giver's voice, never paraphrases them, and never adds a greeting such as "Son,".
- Server guard: the quote shown to the Receiver is assembled on the server from `transcript_segments` text, never from model output, so it cannot drift from what was recorded. Drop any segment ID not in the retrieved set; zero valid segments → insufficient evidence with fixed copy. Audio quotes carry a play range into the original recording.
- Questions can be asked in any language; retrieval matches across languages. The quote is always shown in the original language, with a labelled translation into the Receiver's language when they differ.
- Logs query + citations to `agent_queries` / `agent_citations`.

### Response shape

    { "status": "answered" | "insufficient_evidence",
      "context": null,   // or one short third-person line
      "quote": { "segment_ids": ["…"], "text": "When the shop closed, I felt like…", "start_s": 14, "end_s": 34 },
      "citations": [ { "n": 1, "entry_id": "…", "title": "When the shop closed",
                       "recorded_at": "2026-11-24", "start_s": 14, "end_s": 34,
                       "segment_ids": ["…"] } ] }
    // insufficient_evidence: answer = "{Pronoun} recordings don't cover that question yet.", citations = []

## 06 — Build direction: iOS and Google Play

- **Recommended:** one Expo (React Native) app for iOS and Android; Next.js only for the marketing site and admin. Confirm after inspecting the repo; migrate screen by screen.
- iOS builds with Xcode 26 / iOS 26 SDK; Android targets API 36. In-app account deletion, privacy labels and Data safety form.
- Recording keeps going when the screen locks (iOS background audio, Android microphone foreground service).
- Store reviewers get a test phone number with a fixed code and a demo family.
- Enroll both stores as an organization (D-U-N-S); avoids Google Play's 12-tester, 14-day rule for new personal accounts.
- EAS Build, Submit and Update; TestFlight and Play internal testing for the family beta.  Settled November 29: one Expo app for iOS and Android; Next.js only for the marketing site and admin.

## 07 — Design tokens

- Interface localized in English, Spanish and French at launch (Inter covers all three). Right-to-left layouts and non-Latin scripts come with later languages.
- Inter only; italics disabled globally. Light and dark are a user preference available to Givers and Receivers alike; role is never signalled by theme.
- Obsidian `#0D0D0D` · Linen `#F7F5F2` · Ember `#C4714A`.
- Ember fills carry Obsidian text (white or Linen on Ember fails contrast). Muted text: `#625F5A` on Linen, `#A29E98` on Obsidian.
- Citation chips ≥ 28 px tall inline, with a full-width 72 px source row beneath every answer.
- Type: headlines 30 px / 400, quotes 18 px / 400 at 1.6 line height, names and buttons 500, labels 13 px / 400 sentence case in muted. No uppercase eyebrows, no weights above 500.
- Surfaces: chip `#1A1A1A` dark / `#FFFFFF` light for round buttons, the pill composer, tab bar and fields; raised chip `#2A2928` / `#EFECE7` for the active tab and inner pill buttons. Dividers are 1 px hairlines.
- One filled Ember control per screen: the voice / send button, or the screen's primary action. Fields are filled and rounded (14–18 px radius), never underlined.

## 08 — Open decisions

- Speech-to-text provider and retrieval approach (full-text vs embeddings).
- Pronoun source for third-person answers (profile field vs Receiver label).
- Maximum recording length and upload size.
- Repo inspection to confirm route groups and existing tables before the migration is written.
- Resolved: breadcrumbs flow downstream only; Dad does not see his son's responses.
- Resolved: a grandchild chooses whom to ask, a parent or a grandparent. One thread per ancestor; every citation names whose entry it is.
- Resolved: grandparents can join after the rest of the family and contribute; every descendant can ask them.
- Resolved: an adult with their own family is both Giver and Receiver in one account (Ask, Record, Family). Linking to their parents is active once a parent confirms the relationship; from then on every breadcrumb from that parent and anyone above reaches the adult and their linked children automatically. Each adult couple administers their own household.
- Deferred to the Family page (after setup): stepchildren, a child's other parent, and whether a stepchild can ask their step-parent. Setup stays at three questions.
- Consent when an ancestor joins: their whole existing corpus becomes readable by every descendant. Decide whether they get a review step (or per-entry visibility) before the link goes live.
- Resolved: a Receiver asks one person at a time, any individual above them in the family, for advice, guidance or stories. The answer comes only from that person's own entries.
- Resolved: two circles. **Direct line**: parents, grandparents and up, linked parent to child. **Extended family**: aunts, uncles, cousins and so on, who take part only when invited into the Family. Extended members' entries flow down to the younger generations of that Family.
- Whether members of the same generation (siblings, cousins) can ask each other once both are in the Family.
- How the line holds when a generation has no account (a grandparent whose recordings were uploaded by a child).

## 09 — Roles, deletion, preservation, security

The corpus is meant to outlive every person in it, the company included. These rules protect it for generations without taking control away from the people who recorded it.

| Role                                          | Can                                                                                                                                                                                      | Cannot                                                                                                  |
|-----------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|
| **Member (adult, 18+)**                       | Record, edit, archive and delete their own breadcrumbs; ask anyone above them                                                                                                            | Edit or delete anyone else's breadcrumbs                                                                |
| **Parent or guardian of a minor**             | Manage the minor's profile, visibility level and devices; turn on child access                                                                                                           | Read anything the minor could not; record on the minor's behalf                                         |
| **Family admin** (at least two recommended)   | Invite and remove members, confirm relationships, sign out a minor's phone (household admin of that minor only), name stewards, start a Family export                                    | Read beyond their own access; edit or delete any breadcrumb, including their own children's or parents' |
| **Steward** (named by each member in advance) | Take over a member's account settings when that member can no longer manage them; carry out the member's written wishes (keep, hide from specific people, release to future generations) | Edit or delete content, except where the member left that instruction                                   |

### Deletion

- Only the author can delete a breadcrumb. No admin, parent or steward can.
- Delete is soft for 30 days (recoverable), then permanent; the author confirms twice.
- **Deleting an account:** Settings → Delete account. Step 1 asks what happens to the author's breadcrumbs: *Keep them for my family* (default; entries stay read-only and attributed, under the stewards) or *Delete them too*. Step 2 confirms with a plain summary and the close date. One 30-day window: nothing changes until the close date, signing in cancels it, and on that date the account closes and, if chosen, the breadcrumbs are permanently deleted. If no steward is chosen, step 1 offers to choose one first. Minors cannot delete their own account.
- An author can mark entries **Preserved**. Deleting a preserved entry needs a 30-day wait and re-entering the security code.
- Removing a member from a Family ends their access; it never deletes their breadcrumbs.
- Privacy-law deletion requests from the author are always honoured; preservation never overrides a living author's right to delete.
- When an author can no longer manage their account, their breadcrumbs become read-only and follow their recorded wishes.

### Preservation (built for 100+ years)

- Originals are kept untouched; transcripts, tags and indexes can always be rebuilt from them.
- Archival copies in open formats (FLAC or WAV audio, standard video, plain-text and JSON transcripts with metadata), readable without the app.
- Three copies in two providers and two regions, including one write-once (object-lock) copy no one can alter or delete early.
- SHA-256 checksum per file, regular integrity checks, and a hash-chained audit log, so a descendant can verify a recording is unaltered.
- AI output is never written back into the corpus. The agent can be rebuilt on any future model.
- **Family export:** a complete, self-contained archive (recordings, transcripts, family tree) on demand and on a schedule to storage the family controls.
- **Continuity plan:** terms state the family owns its content; a data-escrow or archival-partner arrangement keeps Family archives retrievable if Breadcrumbs ever winds down.

### Security

- **Sign-up (3 screens):** 1 phone number + email + 18+ terms, with the text code entered on the same screen · 2 create security code · 3 enter it again, with a "Use Face ID" switch (on by default). The email is confirmed by a link the person taps whenever they like (no second code during sign-up); if it is still unconfirmed the next day, a single gentle reminder. Invitees follow the same three screens, with their number already filled in from the invite.
- **Opening the app (person's choice):** at sign-up and in Settings the person chooses *Face ID* (recommended) or *Security code only*. Everyone has a security code; with Face ID chosen, the code is always available as the fallback.
- **Banking-app standards:** biometrics only through the operating system (iOS LocalAuthentication, Android BiometricPrompt), with keys held in the Secure Enclave or Android Keystore, so the app never sees face data; adding a new face or fingerprint on the phone switches Face ID off for Breadcrumbs until the code is entered; auto-lock after 5 minutes in the background, never during a recording (recording continues; the lock applies when the person returns, and the draft is kept); app contents blurred in the app switcher; step-up confirmation (Face ID or code) before changing the code, phone number or email, exporting, signing out all devices or deleting the account; device-integrity checks (App Attest, Play Integrity) and jailbreak/root detection; TLS 1.2+ with certificate pinning; no breadcrumb content in notifications; unusual-sign-in monitoring; annual penetration test.
- **Security launch checklist (release blocked until every item passes):** (1) security code verified server-side, salted hash only, lockouts at 5 and 10 tries tested; (2) obvious codes rejected; (3) new phone requires text code + security code, tested against a SIM-swap scenario; (4) every recovery path tested end to end with two proofs, and the 72-hour support hold enforced; (5) Face ID through the OS only, disabled after new biometric enrollment; (6) auto-lock at 5 minutes, never interrupting a recording; (7) step-up confirmation on every sensitive change; (8) app-switcher blur and no content in notifications; (9) device-integrity and jailbreak/root checks; (10) certificate pinning; (11) RLS on every table with minor-refusal tests passing; (12) external penetration test with all high and critical findings fixed.
- **Security code rules:** one per person, never shared: each Family member creates their own at sign-up (enter twice); no admin, parent or relative can see it or set it (a parent can trigger a reset for their minor child through the parent's email); obvious codes blocked (111111, 123456, 654321); verified on the server, stored only as a salted hash; 5 wrong tries → sign in again with a text code; 10 wrong tries on a new phone → 1-hour lockout. Changeable in Settings.
- **New phone or reinstall (two-step):** text code to the person's number (Supabase Auth phone OTP), then their security code. Forgot the code → reset with a 6-digit code to the verified email, then create a new one.
- **Two-step verification (2FA), always on:** every new-phone sign-in and every recovery needs two different proofs from: something you have (a code to your phone number or your email), something you know (your security code), something you are (Face ID, on a known phone only).
  | Situation                                                                   | Proof 1                                                                                                                | Proof 2                                                 |
  |-----------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------|
  | Opening the app on a known phone                                            | Face ID or security code (the phone itself is already verified)                                                        |                                                         |
  | New phone or reinstall                                                      | Text code to your number                                                                                               | Security code                                           |
  | Forgot security code                                                        | Text code to your number                                                                                               | Email code, then create a new code                      |
  | Lost phone number                                                           | Email code                                                                                                             | Security code, then confirm the new number by text code |
  | Sensitive change (code, number, email, export, sign out everywhere, delete) | Already signed in                                                                                                      | Face ID or security code again (step-up)                |
  | Lost number and email                                                       | Support confirms it's you using details on the account; 72-hour security hold; notices to the number and email on file |                                                         |
- **Change notices:** changing the phone number triggers an email to the account's email; changing the email triggers a text to the account's number (sent to the person only, never to other Family members).
- **Behind the scenes (no extra steps for users):** rate limits and lockouts on codes, 10-minute expiry, carrier SIM-swap checks where available, short-lived sessions with refresh-token rotation, "Sign out on all devices" revoking every session (global sign-out).
- **Minors are enforced on the server, not only in the interface.** signing a minor out, changing their notification settings or deleting their account requires a household admin of that minor; `delete-account` refuses a minor caller; `entries` insert requires `life_stage = 'adult'`. Each rule has a test that calls the function as a minor and expects a refusal.
- Destructive admin actions (removing a member, changing admins, exporting) need a second admin's approval.
- RLS on every table; service role only in Edge Functions; browser holds the anon key only.
- Encryption in transit and at rest, plus per-Family envelope encryption for recordings and sensitive profile fields.
- Only the retrieved passages go to Claude, never a whole corpus; confirm Anthropic's commercial data-retention terms and use zero data retention if the account qualifies.
- Access and admin audit log visible to Family admins; rate limits and alerts on unusual access.
- Immutable backups with point-in-time recovery; penetration test before launch; incident-response plan.

---

## 10 — Feeding the Family Agent (decided December 1)

- **Onboarding asks one question, optional:** "What's one thing your family should always remember about life?" Asked after sign-up ("You're all set" → Continue) and on the accepted-invite welcome. Typed or said out loud. Each item becomes a **value** ("Be fearless", "Never get comfortable"); the person can remove or add. Skip is always available.
- **Each value is asked about in four steps, one question at a time:** **Meaning** ("You said X. What does that mean to you?") → **Story** ("When did you live X?", the most valuable) → **Source** ("Where did you learn X: a person, a scripture, a book?") → **For them** ("What do you want them to do when X comes up for them?"). A saved breadcrumb answering a step marks it done.
- **One suggestion at a time on the Leave home, in this order:** (1) a family member's unanswered question ("Your son wondered"); (2) a milestone (a grandchild's birthday, a graduation) from dates the family entered; (3) the next open step of the first unfinished value; (4) the prompt library. A prompt declined does not come back unless the family asks.
- **Your values** screen (tray on Leave): each value with its four steps marked, the next question with Answer, add a value, and **Import what you've already written**.
- **Import:** paste or choose a file → the app proposes breadcrumbs, each with title, category and type, for the person to tick; nothing is saved until they confirm. The person's words are never rewritten. A story that matches an existing breadcrumb is **merged**, not added twice. Items with only a title are left out and added to their values to answer later.
- **Entry types:** Principle · Principle (index) · Life Example · Scripture + Commentary. **Categories** start from the founder's list: Mindset & Identity; Relationships, Marriage & Family; Scripture & Biblical Foundations; Growth vs Comfort; Discipline, Consistency & Work Ethic; Perseverance & Resilience; Courage & Fearlessness; Career & Calling; Living for God (Purpose & Motives); Discernment & Gut Instinct. Families can add their own.
- **Scripture is stored apart from the person's words** (`entry_segments.kind = 'scripture'`, with reference and translation). The agent attributes it ("Dad pointed to Proverbs 23:7") and never presents a verse as the person's own words. App prompts use references only, never printed verses.
- **Answer composition:** when one value has several entries, the agent answers with the principle in the person's words, offers the story ("Want to hear when he lived it?"), and names the source.

### Data model additions (extend §04)

| Table | Key columns | Policy |
|---|---|---|
| `entries` (add) | **type** (`principle` \| `principle_index` \| `life_example` \| `scripture_commentary`), **addressed_to** (family \| children \| a member id), **import_batch_id**, preserved, deleted_at | Unchanged from §04 |
| `entry_segments` | entry_id, idx, kind (`own` \| `scripture`), ref, translation, text | Written text and imported entries; read via parent entry. Scripture segments are cited, never quoted as the person's words |
| `values` | id, giver_id, title, position, created_from (`onboarding` \| `added` \| `import`) | Owner only |
| `value_steps` | value_id, step (`meaning` \| `story` \| `source` \| `for_them`), entry_id, answered_at | Owner only; drives the next suggestion |
| `entry_values`, `entry_categories` | entry_id, value_id · entry_id, category | Same as entries |
| `import_batches` | id, giver_id, source (`paste` \| `file`), status (`proposed` → `confirmed`), proposals jsonb | Owner only; proposals never readable by family until confirmed |
| `milestones` | family_id, member_id, kind, date | Family members read; admins write |

### Edge Function: `import-writing`

Owner JWT only. Splits pasted text or a file into proposed entries (title, category, type, scripture segments, value links), detects duplicates against the author's existing entries and proposes merges, and returns proposals; writes nothing until the author confirms. Never rewrites the author's words.

---

## 11 — Scripture translation (decided December 1)

| Where the person is using Breadcrumbs | Translation |
|---|---|
| United States | King James Version (KJV) |
| Outside the United States | World English Bible (WEB) |
| Location unknown | WEB |

- Applies to built-in Scripture lookup and every verse the Family Agent pulls in.
- Label every verse with its translation, e.g. "Psalm 23:1 (KJV)".
- Scripture a family member quoted inside their own breadcrumb stays exactly as they saved it.

---

## 12 — Reference

- `docs/prototype/` — the prototype's screen files (`Main.dc.html` walkthrough, `SignUp`, `AcceptInvite`, `FamilySetup`, `Library`, `AddStory`) and `Handoff.dc.html`. They are design references only: read the markup for layout, copy and states. Never import them into app code.
- Fixture content in the prototype ("When the shop closed", Robert / Marcus / Eli) is fictional and must not ship.

---

## 13 — Current codebase (as of `main` 10fee6e, December 1)

What is built today, carried over from the November "current state" docs and checked against the code. This is the starting point for the reconciliation in §00, not the target: where it differs from §01–§11, the spec wins, but change it by extending, never by breaking what works.

- **Stack:** Next.js App Router (`next@16`, React 18, TypeScript strict), Supabase Auth + Postgres + Storage, Anthropic SDK (`claude-sonnet-4-6`, in `src/lib/ai.ts`), Tailwind + Framer Motion, Vitest in `__tests__/`. Voice transcription uses OpenAI Whisper in `/api/upload-voice` (non-fatal if `OPENAI_API_KEY` is missing). iOS is currently a Capacitor shell under `ios/` (§01 and §06 point to Expo).
- **Claude calls run in Next.js API routes today**, not Supabase Edge Functions (§01). Moving them is part of the migration.
- **Route guard:** `src/proxy.ts` (Next 16 `proxy` convention; the `middleware.ts` migration is done).
- **Pages:** `/`, `/capture`, `/archive`, `/foundation`, `/ask`, `/setup`, `/signup`, `/login`, `/login-email`, `/unlock`, `/family/invite`, `/family/invitations`, `/invite/[token]` (+ `/join`, `/finalize`), `/onboard/invited`, `/settings` (+ `/passcode`, `/two-factor-auth`, `/devices`), `/auth/callback`, `/auth/verify-mfa`, legal and help pages.
- **API routes:** `/api/profile`, `/api/setup`, `/api/generate-prompt`, `/api/save-entry`, `/api/upload-voice`, `/api/entries`, `/api/discover`, `/api/foundation`, `/api/family-agent`, `/api/location-search`, `/api/send-magic-link`, invite routes (`/api/invite`, `/api/invite/[token]` + `correction` / `decline` / `finalize`, `/api/invitations`, `/api/invitations/[id]/revoke`).
- **Data contracts in force:**
  - `breadcrumbs` holds authored content today (§04 calls it `entries`). The legacy `entries` bridge still exists and must stay non-breaking.
  - Family-scoped access resolves through `resolveFamilyAccess`; writes must pass `canWriteFamilyContent` (`src/lib/family-access.ts`). Never bypass family scoping in an API route.
  - Invitation tokens are stored as SHA-256 hashes, never raw (`src/lib/invite-token.ts`).
  - Do not regress the `/auth/callback` sign-in flow.
- **UI building blocks:** shared primitives in `src/components/ui/design-primitives.tsx`; passcode helpers in `src/lib/passcode.ts`. Check both against §07 tokens and §09 security rules before reusing.
- **Schema:** loose root-level `supabase_*.sql` scripts. Normalising them into ordered migrations is open work, and should come before the §04 migration.
- **Merge gate:** `npm run test`, `npm run build` and `npm run lint` must all pass.
- **Known follow-up:** `src/app/capture/page.tsx` is large and should keep being split into smaller flow components.
