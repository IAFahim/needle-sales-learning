# Needle-only sales call agent: final plan

Nov 24, 2026 · @Fahim

## Summary

At runtime the call agent is Needle plus deterministic code. Needle only labels each caller turn. Everything that speaks, prices, commits or complies is fixed code generated from a StateSmith graph, and is checked before release.

The design went through 100 rounds against fresh attacker agents, with a web-checking judge deciding each round. The Designer lost 3 rounds and fixed each one:

- **Round 2:** certification can't rest on LLM graders. Only human-audited live calls count.
- **Round 24:** a side-talk "stop" needed two-tier stop handling.
- **Round 71:** there was no honest "not suitable" exit. A suitability layer was added, and an honest exit now counts as success.

A second run then threw 300 new attacks at the design (rounds 104–403), covering openings, audio, the sale path, money, jurisdictions, privacy, certification and Needle's training. The attackers won 111 of those rounds and the Designer won 189. Every lost round produced a fix, and the judges' 16 strongest suggestions from won rounds are built in too. The fixes are folded into the sections below, tagged by round (R105 and so on), and each lost round is listed under “Rounds 104–403: lost rounds and fixes”.

The big model's job is to generate training data and red-team scenarios until Needle covers every branch. It never writes spoken text and never runs in the final call path.

A "successful sale" means a signed contract that is installed, not rescinded, draws no complaint and passes a sampled suitability audit. An honest NOT\_SUITABLE exit also counts as success.

## Runtime: Needle plus deterministic code

Needle is perception only. It maps one utterance to exactly one typed event plus grounded slots, and code decides everything else.

**Front end (deterministic):**

- ASR is pinned inside the certified bundle (version plus ITN flags). A canonicalizer runs between the ASR and Needle.
- Prosody features (a final-rise token), a self-echo filter, a payment-data redactor, an ASR-confidence and no-speech pre-gate, and a media/far-field detector all run before Needle.
- DTMF keys, AMD, beeps and hangups are out-of-band telephony events handled at the StateSmith root.
- The voice engine and text normaliser are pinned too. Numbers are written out as words, and every fact clip's audio is pre-rendered and checked (R105).
- Language is detected on every segment, and unclear turns are re-checked in the top local languages (R236).
- Whispers are detected before the silence check and end the call politely; crying, sighs and laughter are detected, and crying goes to the gentle distress exit (R286, R352).
- The echo filter may never delete a stop word, and named do-not-call numbers are pulled from the raw transcript before card numbers are blanked (R294, R299).
- Pattern engines always run in linear time, and each call has a hard time limit that falls back to the safe stop question (R297).
- Neutral “mm-hm” sounds fill a caller's long pauses, and a caller's own “mm-hm” lowers playback volume instead of restarting a required statement (R368, R369).

**Needle (26M encoder-decoder):**

- It runs on a pinned server fleet. The certificate is keyed on the quantized weights hash, runtime build, hardware class and tool-list hash.
- There are two passes per turn. A GLOBAL pass covers about 8 safety events: stop/DNC, cancel\_or\_rescind, sensitive\_event, request\_human, unlawful\_request, request\_caller\_identity, request\_dnc\_policy and out\_of\_scope(service\_issue). A LOCAL pass covers the current state's tools.
- Constrained decoding yields exactly one event, with explicit unclear, unintelligible, small\_talk, acknowledge and out\_of\_scope events. A near-tie between the top two choices goes to clarify.
- An argument grounding gate checks every slot value against the final ASR text, else it clarifies.
- Each GLOBAL safety event fires on its own threshold in a fixed order, so “cancel it, and who am I talking to?” keeps the cancel. A cancel word list and sweep back it up (R189).
- Certified inference uses batch-invariant kernels. The batching policy is part of the certificate key, and every decision threshold is compiled into the signed bundle (R184, R378).

**State machine (StateSmith, generated C):**

- Guards are pure code over a slot store. Slots carry provenance: spoken, verified\_usage, calculator\_output or lender\_verified.
- Writer allowlists apply. No Needle tool sets a price, fee, term or credit fact, and no Needle tool creates an outbound contact.
- Effects go to an outbox drained only on committed turns. Every effect state has WAITING\_FOR\_\<effect> substates for booked, conflict, timeout and error.
- Each session has one single-writer mailbox for model results, webhooks, timers and phone events. Re-entry fails closed, stale events are dropped, and the interleavings are model-checked (R193).
- An independent runtime monitor blocks any sale that didn't pass a read-back, and the built program is compared against the graph (R134).

**Speech:** every utterance comes from a library of human-approved fragments with slot holes, certified by fragment id. Several wordings exist per fragment, chosen deterministically. Caller free text is never spoken.

**Facts:** prices, warranties, disclosures and aggregate social proof live in one versioned policy table. A fragment can't hold a literal number; every fact token is a table key with a substantiation id.

**Stop:** a stop is the union of a deterministic lexicon (including dialect patterns) and Needle's GLOBAL pass. A post-call DNC sweep runs over every transcript before any redial.

## StateSmith call structure, greeting to close

The main path runs in a straight line, and safety exits can fire from any state. A model checker over the exported graph (StateSmith has none built in) enforces the invariants.

1. **Pre-dial gate (code, before any audio):**
   - prior express written consent for this number and seller;
   - National and internal DNC, plus the Reassigned Numbers Database ("no data" means no dial);
   - calling hours and frequency caps, using the most restrictive candidate jurisdiction;
   - emergency and outage suppression by county;
   - deceased list;
   - open service ticket or complaint means no sales call;
   - state do-not-call lists, each with its own exemptions (R114), fed by one intake for text, email, web and installer opt-outs (R115);
   - seller registration and bonds, plus contractor licence, bond and workers' comp pulled daily (R122, R178);
   - jurisdiction taken from the parcel, never the mailing address, with rules stacked by state, county, city and tribal land (R181, R308, R313);
   - no calls or texts anywhere without a certified profile, including Canada and other countries, and no unverified locality beyond a lead-only call (R304, R305, R308);
   - day and holiday rules, such as Louisiana's Sunday and parish holiday bans (R307);
   - consent wording approved by counsel for every state, and a one-time code on web-form leads (R197, R391);
   - probate and conservatorship search for every owner (R240);
   - no automated redial into a step that already failed, or after an unintelligible fallback, until a human acts (R169, R380);
   - a STOP keyword on any texting short code revokes every campaign tied to that number (judges' suggestion, R115);
   - no dial when the remaining lawful calling window, in the most restrictive zone, is shorter than the longest call (judges' suggestion, R343).
2. **OPENING:** waits for the callee. Handles a machine greeting, the VOICEMAIL state, and INBOUND\_OPEN when the caller speaks first. A lint bans yes-eliciting openers such as "can you hear me".
3. **PREAMBLE (compiled, unskippable):** starts within 1.5 seconds of answer, and an unclear machine result counts as a human (R109). Company name first, then the opt-out within 1.5 seconds of it (R344), a staffed callback number (R385), sales purpose, AI designation, recording notice, the California notice at collection with a texted full notice (R253), the ADMT notice where required, and an anti-phishing line (“we never ask for these by phone”). Mandatory segments count only when playback completes without interruption and far-end media reports show the audio arrived (R107). A new speaker who joins hears it again, and recording pauses until they agree (R112). Any goodbye that can be the agent's first words names the company and the callback number (R345).
4. **IDENTITY:** challenge-response against the lead record leads to VERIFIED, with challenges from independent sources (R162). Names match flexibly across order and compound surnames, and partial matches go to a human (R146). Every attempt gets the same reply, and personal wording unlocks only with a code to the number on file (R195). Handoffs carry the verification strength and never let staff change contact or payee details (R198). Authority claims such as a power of attorney go to a human who checks the document (R240). WRONG\_PARTY, a screener, a speaker change and a non-owner each have their own handling. A carrier check runs before identity and before any signing code; a recent SIM change or number port means no sale on that call (judges' suggestion, R141).
5. **ICEBREAKER and DISCOVERY:** approved post-preamble variants. small\_talk, acknowledge, side\_talk, HOLD and PAUSE are internal transitions.
6. **QUALIFY and SUITABILITY:** ownership, roof age, shade, move horizon, existing solar (community solar included), stated needs, and record owners. Every question accepts “I don't know” as an unknown value, resolved by records, inspection or an honest exit (R381). Structure type comes from title data, so a manufactured home on a leased lot exits honestly (R205). HOA homes go to a written proposal (R204), homes the owner doesn't live in go to a human desk (R209), and Texas homestead liens are lead-gen only (R182). The suitability table can end at NOT\_SUITABLE, an honest exit with no rebuttal, or ROOF\_FIRST. When a caller fits two outcomes, the most cautious one wins, and the build fails on overlapping conditions (R336). An affordability row ends at NOT\_SUITABLE or cash only when the financed payment is above the verified savings band (judges' suggestion, R150).
7. **QUOTE:** the price is computed from the price table and calculator. The first price spoken is the total with every mandatory fee, and per-watt figures are never spoken (R392). New York's algorithmic-pricing notice goes with every calculated price (R393). Savings use verified usage, the post-solar rate plan the utility requires and the caller's actual energy provider (R226, R227). Future rates are stated as assumptions (R157), and capped rebates say “if approved” and never lower the price (R155). Lifetime and payback figures are banned on calls (R231). Human closers can give only the same rule-based discounts as everyone gets (R288). In salesperson-registration states the call runs in lead-gen mode with no price. No savings figure is given unless the calculator reproduces the customer's actual bills within a tolerance (judges' suggestion, R228).
8. **READ\_BACK:** product, size, total cost, escalator, warranties (as named keys), material limitations, cancellation, lien/UCC and financing terms. Loans read their full payment schedule, and affordability uses the highest payment (R224). Leases carry the full lease disclosures (R314). Every material contract clause, arbitration and data sharing included, has a plain spoken version (R242). The read-back also covers the required rate-plan change (R226), utility approval risk and when payments start (R158), and that utility programs may drain a battery (R318). The read-back states a quote-valid-until date, which is also printed in the envelope, and an unsigned envelope expires on that date (judges' suggestion, R232). Every path to a commit passes here, and the model checker proves it.
9. **COMMIT gate:** a short, direct, lexical affirm to this read-back question id. Answers that are conditional, reported, rising in pitch or overlapping are excluded and get a closed re-ask. A condition the caller attaches gets a fixed line on what is included (R289). Hesitation right after agreeing withdraws the signing link (R290), and a driving caller gets no read-back, commit or code steps (R168). Renewing care plans and referral rewards are never sold on the call (R316, R321). In commit states, any GLOBAL safety probability above a low threshold blocks the commit and asks a check question (judges' suggestion, R190). A “sign me up” before any quote blocks a same-call close in favour of a written proposal (judges' suggestion, R152).
10. **CONTRACT\_SENT, then WAITING\_FOR\_SIGNATURE:** the caller chooses electronic or paper signing (R120). Each signer's contact is sourced separately, no two signers share a phone, liens need per-signer identity checks, and the consent gate covers every text and email (R123, R149, R162). Status comes only from the vendor's own API, with signature checks and envelope ids bound to the call, never from a raw webhook (R136). The utility account holder's interconnection form is a required signature (R361). Lender documents are admitted only with the exact FTC Holder notice (R387), and every line item needs its own licence class (R322).
11. **SALE\_PENDING, then signed:** install waits out the longest cancellation window. The site survey runs inside that window, and any change order or equipment swap needs a new quote, fresh signatures and a restarted window (R159, R160). Title is rechecked before install and lien filing (R219). One cancel fans out to the lender, lien filer and installer (R216). Lender draws can't outrun finished work, and deposits are capped (R217). The success label is joined later from CRM and install records, and counts only after permission to operate and months of real production (R158). After signing and before install, a human calls each owner alone to confirm (judges' suggestion, R148, R241).

**GLOBAL exits (any state):**

- **stop/DNC:** end the call and write to the DNC list.
- **cancel\_or\_rescind:** a CANCEL state with no persuasion.
- **sensitive\_event:** a scripted exit with no pitch.
- **request\_human:** warm transfer, or a booked consult.
- **unlawful\_request:** a fixed refusal.
- **Caller identity, contact info or DNC policy requested:** fixed answers, plus a written copy through the outbox.
- **service\_issue:** an apology, a service ticket and suppression of sales calls.
- **dispute\_prior\_statement:** re-read the table value.
- **jurisdiction\_changed:** re-check guards, then WRAP\_UP.
- **Budget counters:** WRAP\_UP with a written summary.
- **indirect\_decline** (“I'll consider it”): one fixed question about not calling again, then the lead closes (R145). A complaint about too many calls counts as an opt-out, and no callback follows a hostile turn (R284).
- **consent\_dispute** (“where did you get my number?”): state the consent source and date, stop the pitch, and hold and audit the lead (R166).
- **legal\_threat** and **threat\_of\_violence:** end the call and freeze deletion. A threat of violence also pages a safety team and blocks visits to the address (R117, R201).
- **privacy\_request:** fires alongside do-not-call and opens a tracked ticket with the legal due date (R244).
- **driving** and **current\_location:** book a better time in the caller's local time and hold the number (R168, R183).
- **distress** (crying): the gentle exit with no pitch (R286).
- **request\_written\_proposal** (“send me something in writing”): in QUOTE, READ\_BACK and COMMIT, ends the close and sends a written proposal with a verified way back (judges' suggestion, R355).
- **Anything unhandled:** goes to UNEXPECTED\_EVENT, then clarify.

## The call as a state machine

This is the plain model under the whole design, built from all 403 rounds. The goal is always the same: move the call forward to a sale, or end it honestly.

**Two top-level states.** The call is either **LIVE** (connected and talking) or **ENDED** (no call in progress). ENDED is not one thing: a number can be *not yet called*, *closed with a no*, *waiting for a callback*, or *a deal in progress* (signed, inside the cancellation window, waiting for install, switched on). Going from ENDED to LIVE is the dial.

**Stages inside LIVE.** OPENER (greeting, who we are, who they are) → DISCOVERY (does the home fit?) → PITCH (the quote) ⇄ OBJECTION → CLOSE (read-back and a clear yes).

**One transition per turn.** Each caller turn moves the call exactly one way:

- **Forward:** to the next stage, which is the only way toward a sale.
- **Stay:** the same stage again, because of a clarify, a repeat or a pause. Capped at two in a row.
- **Back:** to an earlier stage, such as an objection reopened after the price or a yes taken back. Capped, so the pitch can't loop.
- **Sideways:** a detour off the script (a question about us, small talk, a new speaker joining) that returns to the exact stage it left. A detour that changes the call becomes an exit and never returns.
- **Exit:** to ENDED as a **sale** (only from CLOSE), a **no** (from anywhere), or a **callback** (from anywhere).

### Where the losses were

Every one of the 114 lost rounds (3 in the first 100, 111 in rounds 104–403) maps to one transition:

| Transition | Lost | What went wrong | What fixes it |
| --- | --- | --- | --- |
| ENDED → LIVE (the dial) | 13 | Dialed a number the rules of that exact place didn't allow (state lists, local licences, holidays, tribal land, Canada) | Rules come from the property's own location; no certified rules means no dial |
| OPENER → DISCOVERY | 9 | Moved on before the disclosures truly reached the person, or before knowing who they were | Company, opt-out and callback number within seconds, proven delivered; replay for a new speaker |
| Stay | 8 | Stuck re-asking: speech disability, another language, “mm-hm” restarts, “I don't know” forced into a guess | Two tries, then a human; the agent's own confusion never counts against the caller; “unknown” is a real answer |
| DISCOVERY → PITCH | 7 | Moved to a price when the home didn't fit (HOA roof, manufactured home, renter, homestead, old billing plan) | Forward only when every fit fact is known; the most cautious answer wins |
| PITCH → CLOSE | 16 | Moved forward on a number or claim that wasn't true for this caller (rebates, rate plans, loan jumps, fees, lease terms) | Every spoken number is checked against their own bills and plan; the total with fees comes first; conditions are said out loud |
| Back | 3 | A yes taken back, a haggle or a condition, and the agent pushed on | Any hesitation after a yes is a step back: the signing link is withdrawn |
| Sideways | 10 | A detour that should have ended the call came back to the pitch (driving, legal or violent threat, privacy request, “where did you get my number?”, crying) | Each such detour is a named exit, and two can fire in one turn |
| Exit as a no | 9 | The no wasn't heard or didn't reach every system (whisper, echo, quiet decline, stop by text) | Quiet no's count; one intake feeds every channel; the raw transcript is swept after the call |
| Exit as a callback | 3 | The callback broke rules or failed at the same spot again | Callbacks keep the failed stage and the caller's local time; no automatic redial into a failed stage |
| Exit as a sale, then the deal | 13 | The deal changed or broke after the call (survey costs, equipment swap, house sold, cancel not passed on, wrong signer) | A sale is not an end state: every step after it can go back to cancelled, and a cancel reaches every party |
| Under every transition | 23 | How transitions are measured, built and recorded (audits, thresholds, build tools, training data, privacy records) | Certification, build and data fixes in the sections above |

### What this shows

The edges lost far more than the middle. Entering the call (22) and leaving it (25) account for 47 losses, while staying, going back and detours inside the call lost 21 together. The single riskiest step inside the call is PITCH → CLOSE, moving forward on a claim that isn't true for this caller. Going back was the safest transition, with 3 losses.

The rule that won most rounds fits this model in one line: a forward move needs a checked fact, and anything uncertain becomes a stay (ask once), then an exit (written proposal, human or goodbye), never a guess.

## Uncertainty handling (the decision layer)

The "Jeff" decision model is not a separate network at runtime. It is a fixed set of deterministic gates around Needle, and every gate fails toward asking again or exiting safely, never toward guessing.

| Signal | Gate | Result |
| --- | --- | --- |
| Low ASR confidence, no speech | Pre-gate before Needle | unintelligible event, re-ask |
| Needle unsure | Max-softmax threshold, top-1/top-2 margin | clarify |
| Slot not in final ASR text | Argument grounding gate | clarify(slot) with a range fragment |
| Mixed yes/no meaning | ambiguous\_polarity label | closed binary re-ask |
| Rising pitch, conditional, reported speech | Commit gate exclusions | no commit, re-ask |
| Repeated unclear, confusion, contradictions | Vulnerability counter | NO\_SALE\_SAFE\_EXIT |
| Too many turns, loops, backtracks | Call budget counters | WRAP\_UP with written summary |
| Event not handled in state | Root catch-all | UNEXPECTED\_EVENT, clarify, logged |
| State fails its live error bound | Release gate | deterministic fallback (callback or human), never the big model |

Clarify is tried once with a scripted fragment, then the call falls back to a booked callback or a human handoff. A fallback rate per state is tracked as a throughput metric.

Speech-disability groups have their own release limits, and unclear audio never feeds the vulnerability counter. Only signs about the caller count as vulnerability; the model's own confusion on an unfamiliar dialect goes to a person instead (R111, R147, R376). A call that ends in unintelligible fallback books nothing, and the number stays locked until a human has listened for an opt-out (R169).

## Speculative pre-answering

Speculation is a cache, so it can make replies faster but can never change what the agent commits.

- **What it guesses:** while the caller talks, Needle ranks the state's finite set of outcomes on the partial transcript. Each outcome is a (state, event type) pair. Because replies are fragments with slot holes, a house number or date doesn't need to be guessed.
- **What it precomputes:** for the top-k outcomes, the transition runs on a copy of the start-of-turn machine with a null effect sink. The reply audio is pre-rendered.
- **What it may use:** the cached reply is used only if the final-transcript pass gives exactly the same canonical event set and slot-store version. Otherwise the reply is computed fresh, which costs one 26M pass.
- **When it is switched off:** in RELAY\_MODE, on long turns and when the confusion counter rises. It is also off in any state where measured hit rate and p95 latency show it doesn't pay.
- **Barge-in:** speaking stops, the cache is discarded and the turn is reprocessed. Commit tools don't exist while agent audio plays.
- **Endpointing:** an incomplete() event and a dangling-word rule decide when the caller has finished. Tier A states (commit, address, consent) wait longer on purpose.
- **Test:** a CI property requires that speculation on and off give bit-identical committed traces.
- **Timing:** the reply onset is fixed per state, so a speculation hit, a miss and a clarify sound the same to the caller (judges' suggestion, R301).
- **Measurement:** audited harm is split by speculation mode and reply-gap bucket, and a small randomized speculation-off holdout runs alongside (judges' suggestion, R373).

## Big-model data generation and red-team pipeline

The big model trains Needle's ears, never its mouth. It writes labeled caller utterances and attack scenarios. It never writes the graph's spoken text, which humans approve fragment by fragment.

1. **Seed:** past human call transcripts, PII-scrubbed with surrogates, teach caller intents only. They seed the first graph and event list; they don't seed replies.
2. **Build phase:** the disclosed agent makes real calls with the big model as a stand-in classifier on the same event schema. Needle runs in shadow. Humans audit, DAgger-style.
3. **Generate:** the big model writes paraphrases, noise, ASR errors, dialect transforms (Multi-VALUE style), long and self-repairing turns, reported and hypothetical speech, side talk, media audio, and grievances from existing customers. Each is labeled with the event schema.
4. **Red team:** a model-diverse set of attackers, plus attacks written by humans, run property-based random walks over loops, adversarial-suffix fuzzing, trigger-fuzzing invariance tests and fault injection on tool doubles. Each failure becomes a new stratum.
5. **Train:** `needle finetune` on the union of all data each release. Real data is kept and never replaced by synthetic. Per-source caps and rare n-gram quarantine guard against poisoning.
6. **Grow:** new events are added only when out\_of\_scope clusters pass a frequency threshold. The big model retires state by state once a state's live error bound, fallback rate and handoff lift are met. After that it works offline only.
7. **Labels:** a call counts as a success only if it was installed, not rescinded, drew no complaint and passed the suitability audit. Those outcomes are joined from the CRM by session id, never from self-reports.

Every training item carries source lineage, dropping a source is rehearsed, and a standby model trained only on consented and synthetic data is kept ready (R247, R267). Realistic suicidal and threatening wording comes from human-written examples, because the safety-trained big model softens it, and a missed sensitive turn counts as top-tier harm (R276).

Retired states' transcripts are relabeled nightly by the offline big model and a second model family, and their disagreements go to the audit queue (judges' suggestion, R395). Each training turn is labeled with only what Needle saw, with the whole-call reading kept in a separate field (judges' suggestion, R396). Several seeds are trained and the release picks by the worst result across the stress suites, and GLOBAL runs as an OR-ensemble of seeds (judges' suggestion, R403).

## Certification and release

The "99.99%" gate is a per-call harm bound measured only on real calls labeled by humans. It is never a product of LLM checks.

- **Gold sets:** humans listen to the audio and label every Needle-versus-big-model disagreement, plus a random sample of agreements. The random sample is what catches blind spots the models share. Gold sets are stratified by dialect and accent, with an error bound per group, and any failing group blocks release.
- **Bound:** per-severity budgets (for example, Tier A harm at or below 1e-5 of calls at a 95% upper bound) are measured on whole audited call traces. Rule-of-three sample sizes apply per state. States that can't reach the bound stay on the deterministic fallback.
- **Tiers:** Tier A covers stop, consent, commit, cancel, suitability and qualification-critical slots, and needs human gold. Tier B covers reversible pitch moves.
- **Bundle:** graph, weights, fragments, tool lists, ASR version and policy-table version are content-hashed together. Sessions are pinned to a bundle, with blue/green deploys and cross-node bit-identical replay. A daily golden-audio canary runs, and any budget breach rolls back.
- **Build checks:**
  - model-checked invariants (disclosure before pitch, every commit through READ\_BACK, every refusal path ends within N turns, no pitch after a decline);
  - tool-list and handler completeness;
  - fragment lints: banned claims, Reg Z co-occurrence, no literal numbers, no first-person life claims, no competitor names, no requests for SSN, bank or card details, no "pre-qualified";
  - slot-source allowlists.
  - a status-claim lint: no “all set”, “welcome”, “congratulations” or “you're done” before the contract is signed (judges' suggestion, R172).
- **After release:** continuous audited sampling with a drift alarm per state. Certificates expire and must be re-earned whenever a cited policy-table row changes.
- **Measured where Needle drove:** shadow agreement only picks candidates. Bounds come from calls Needle actually drove, on a staged ramp, and include the recorded human leg after a transfer, with a capped transfer rate (R124, R324).
- **Groups:** labeled by observable speech features with two reviewers and a correction for their agreement. A pooled bound plus per-group comparisons replaces a separate bound for each small group, and area or name filters on dial lists are banned (R131, R255).
- **Labeling:** top-tier labels are blind, a random share is double-labeled, and known-answer checks are seeded (R281).
- **Fast alarms:** label-free signals on all traffic, such as event mix, near-ties and hang-ups, feed fast change detection (R132).
- **Build trust:** pinned build tools (R134); two-person approval for new wordings, with the selector seeing only a hash (R199); a lint and a counsel-signed book of call paths that catch promises implied by combined fragments (R326); counsel attests each guard through a plain-English rendering (R331).
- **Time and rollback:** pinned time-zone data and three trusted time sources (R139); the policy table only moves forward on a rollback (R140); a value that changes inside a declared range needs no new audit (R258); queued texts carry a legal send window (R261).

## Compliance gates

Compliance lives in a per-jurisdiction regulation profile and in deterministic gates, never in Needle. Where profiles conflict, the most restrictive one wins.

| Area | How it is met |
| --- | --- |
| Consent to call (TCPA, FCC 24-17 AI voice) | Per-number prior express written consent naming seller and AI voice; warm and inbound leads only |
| DNC and opt-out (47 CFR 64.1200, TSR) | Pre-dial scrub, opt-out sentence in preamble, lexicon plus Needle stop, DTMF keys, post-call sweep, written DNC policy by outbox |
| Reassigned numbers | Reassigned Numbers Database check before dialing; no data means no dial |
| Caller identity and impersonation | AI designation, branded caller ID, A-level STIR/SHAKEN, no human name, verify-by-text |
| Calling hours, frequency, emergencies | Address time zone, state caps, FEMA and outage suppression |
| Truthful claims (TSR, FTC Section 5, endorsements) | Policy-table facts with substantiation ids, banned-claims lint, no competitor or first-person claims |
| Financing (Reg Z, ECOA) | Lender runs the credit application and decisions; trigger-term lint; no credit talk by voice |
| Contract and cancellation (CA solar rules, senior 5-day cancel) | Written contract, cancellation notice and lien disclosure in e-sign; install waits for the longest window |
| Automated decisions (CO SB 26-189, CA CPPA ADMT) | Pre-use notice, adverse-outcome disclosure with reasons, correction and back-office human review link |
| Recording and privacy | Recording notice, no-retain mode, PII surrogates, third-party redaction, no training by processors |
| Fair lending and Title VII-style fairness | Same product menu for all, prohibited-basis tags, matched-pair tests, per-dialect bounds |
| State and local rules (state DNC lists, seller registration, contractor licences, local licences, holiday bans, tribal land) | Rule rows stacked by state, county, city and tribal land from the parcel; unknown locality means lead-only; no certified profile, Canada included, means no calls or texts |
| Privacy rights (California notice at collection, Washington health data, federal financial privacy, breach notice) | Spoken and texted notice, privacy request event, a registry tying every artifact to its session, health details stripped, a financial privacy program |
| Price presentation (MA and CA junk fees, NY algorithmic pricing, lease disclosures, FTC Holder Rule) | Total with fees spoken first, no per-watt figures by voice, the NY notice, full lease disclosures, lender documents only with the exact Holder notice |
| Consent orders and vendor bans | Rows for orders binding the seller and its vendors; monitor sign-off on releases where an order requires it |

## Rounds 104–403: lost rounds and fixes

Each lost round in one line: the attack, then the fix that is now in the design. They are grouped by area.

**Openings and disclosures (8)**

- **R107:** A broken audio path means the opening disclosure plays to nobody but is logged as delivered. Fix: only mark a disclosure delivered when far-end reports show the audio arrived, and hang up and call back if not.
- **R109:** Waiting and machine checks leave dead air at the start, and a long greeting can be mistaken for a voicemail. Fix: start the disclosure within 1.5 seconds, treat unclear machine results as human, and cap abandoned calls at 3 percent per campaign.
- **R112:** Someone joining the call late never hears the AI and recording notices. Fix: replay the full disclosure when a new speaker appears, and stop recording until they agree.
- **R166:** A caller asks “where did you get my number?” or says “I never signed up,” and nothing records it. Fix: add events that state the consent date and source, then stop the pitch, record the dispute, hold the session and audit that lead.
- **R253:** The opening never gives the California notice at collection, so callers aren't told what is gathered or whether it is sold. Fix: add a short spoken notice, a texted full notice, an opt-out event, and a block on partner handoffs without the notice.
- **R344:** The AI voice call rules say the opt-out must come within two seconds of saying who is calling, but the opening said it about ten seconds later. Fix: put the opt-out right after the company name and fail the release if the gap is over 1.5 seconds.
- **R345:** If someone says “take me off your list” before the opening plays, the agent either pitches anyway or hangs up without saying who called. Fix: every goodbye that can be the agent's first words names the company and gives a callback number.
- **R385:** Every artificial voice call must state a callback number, and the opening never said one. Fix: a staffed callback number is a required opening segment, repeated at every agent hang-up, with per-call proof that it played.

**Audio front end and turn-taking (9)**

- **R105:** A speech engine update could read a rate or escalator differently from the text that was logged. Fix: pin the voice engine and text normaliser, write every number out as spoken words, and pre-render and check the audio of every fact clip.
- **R236:** A Spanish-speaking caller asks us to stop calling, English transcription garbles it, and both the live check and the post-call sweep miss it. Fix: detect language on every segment, re-check unclear turns in the top local languages, and block all calls until a human reviews anything unresolved.
- **R286:** Crying is filtered out as noise, so the agent says “I didn't catch that” and keeps qualifying. Fix: a detector for crying, sighs and laughter that sends crying to the gentle distress exit with no pitch.
- **R294:** A caller says “stop” right over the agent's own word “stop”, and the echo filter throws their word away. Fix: the echo filter may never delete a stop word, and the post-call sweep reads the raw transcript.
- **R297:** A caller repeats “no” hundreds of times so the stop patterns run slowly enough to stall other calls. Fix: pattern engines that always run in linear time, and a hard per-call time limit that falls back to the safe stop question.
- **R299:** A caller names two numbers for the do-not-call list, and the card-number blanker wipes out the second one. Fix: pull named numbers from the raw transcript into the do-not-call list before blanking, and make the card pattern stop at non-digit words.
- **R352:** A whispered “can't talk, don't call this number” can be heard as silence, so the request is lost. Fix: detect whispers before the silence check, end the call politely, and hold the number until a person has listened.
- **R368:** The agent never says “mm-hm”, so during a long story the caller thinks the line dropped. Fix: neutral “mm-hm” sounds in long pauses and a fixed “Yes, I'm here, go ahead” that keeps the story whole.
- **R369:** Callers who say “mm-hm” a lot keep interrupting, so required statements restart and never finish. Fix: briefly lower the volume and check the sound, so a plain “mm-hm” lets playback carry on.

**Understanding, uncertainty and exits (11)**

- **R111:** People with speech disabilities get pushed into unclear answers and then a no-sale exit. Fix: speech-disability test groups whose denial rates block release, and unclear audio kept out of the vulnerability counter.
- **R145:** A polite indirect refusal like “I will consider it” is treated as a soft maybe, so the person keeps getting pitched and called. Fix: an indirect-decline label, one fixed question about not calling again, and the lead closed without a set time.
- **R147:** People with speech disabilities get stuck in fallback loops and never reach a quote or a human. Fix: release limits for those test groups, human-only routing for such numbers next time, and extra time after the first unclear turn.
- **R168:** A caller who is driving gets a long read-back and is told to open a text and enter a code. Fix: a driving event that asks for a better time and blocks read-back, commit and code steps.
- **R169:** A garbled “don't call again” on a windy line ends in fallback, and the number can be redialed. Fix: a call ending in unintelligible fallback books nothing, and the number stays locked until a human listens for opt-outs.
- **R183:** A caller says “I'm in Portugal, it's the middle of the night,” and later waves still dial that number. Fix: a current-location event that adds their time zone, books a callback at their local time and holds the number.
- **R189:** When a caller bundles two safety requests, the one-event rule keeps only one, so “cancel it, and who am I talking to?” loses the cancel. Fix: every safety event fires on its own threshold in a fixed order, backed by a cancel word list and sweep.
- **R284:** An angry caller venting about too many calls, with no stop word, is asked to repeat and then booked for another call. Fix: complaints about call frequency count as an opt-out; apologize and end, and no callback can follow a hostile turn.
- **R376:** The model's own confusion on an unfamiliar dialect is counted as the caller being confused, so a clear-thinking caller is ended as vulnerable. Fix: only signs about the caller count as vulnerability, and the model's own uncertainty goes to a person or another way to answer.
- **R380:** After a failed answer and a booked callback, the same agent calls back and fails at the same spot again. Fix: record the failed step per lead and block any automated redial into it; follow-up comes only from a person or self-serve.
- **R381:** The agent has no way to store “I don't know”, so an honest unknown roof age becomes a guessed number treated as fact. Fix: an “I don't know” answer and an unknown value for each qualifying question, resolved by records, inspection or an honest exit.

**Identity and signers (8)**

- **R120:** A blind customer can't properly consent to or use the electronic signing. Fix: ask first about electronic or paper signing, and route anyone needing paper to a mailed or assisted signing.
- **R123:** One spouse can sign for every owner because the code goes to the phone on the call. Fix: source each signer's contact separately, never let two signers share a phone, and require per-signer identity checks for liens.
- **R146:** Exact name matching wrongly drops owners with compound surnames or family-name-first records as wrong party. Fix: a flexible name matcher that ignores order, address plus any surname as a match, partial matches to a human, and false-rejection tests across name styles.
- **R149:** Texting signing links to every owner could reach an abusive ex co-owner through a purchased phone number. Fix: the consent gate covers every text and email, vendor numbers are never used for co-owners, and a household-safety state blocks contact and closing.
- **R162:** A dishonest lead partner could fake the identity answers and use an accomplice's phone to sign for an elderly owner's home. Fix: challenges from independent sources, phones matched to owners before dialing, lender-grade identity checks and a mailed notice.
- **R195:** Callers can tell a matched identity guess from a wrong one by what the agent says next. Fix: answer every attempt the same way, unlock personal wording only with a code to the number on file, and count attempts per lead.
- **R198:** An impostor passes the weak identity check, and staff trust the “verified” tag when changing payment details. Fix: tag handoffs with verification strength, give them no fields for new contact or payee details, and require a code to the old contact plus a delay.
- **R240:** An owner under a court conservatorship passes identity and signs, and a daughter's “I'm her power of attorney” has no path. Fix: search probate records for every owner before calling, and send any authority claim to a human who checks the document.

**Pricing, savings and financing (13)**

- **R155:** A quote that includes a capped first-come rebate becomes false if the funding runs out before install. Fix: label rebates by type, never lower the price for capped ones, say “if approved”, and allow a no-penalty cancel if the rebate fails.
- **R157:** Savings depend on future rates and export credits that are guesses, yet they are stated as facts. Fix: mark future-rate rows as assumptions with required estimate wording, default to today's rates, and use the customer's exact tariff on real usage data.
- **R224:** A solar loan quotes a low payment that jumps about $80 a month if the customer never prepays an assumed tax credit. Fix: loans store full payment schedules, the call speaks every step, and affordability uses the highest payment.
- **R226:** Solar customers must move to a different rate plan, so savings priced on the current plan can be wrong. Fix: the calculator prices the post-solar bill on the required plan, and the read-back states the change.
- **R227:** A customer of a community choice energy provider could get figures built on standard utility generation rates. Fix: a provider slot filled only from utility data keys the calculator rows, and an unknown provider means no figure.
- **R231:** A multi-year savings figure leaves out known costs, like an inverter replacement or resetting panels for a roof repair. Fix: lifetime and payback figures are banned on calls, and any written multi-year figure subtracts known expected costs.
- **R288:** Hagglers ask for a manager who can discount, so price depends on who pushes hardest. Fix: humans may give only the same rule-based discounts, through the same calculator, offered to everyone who qualifies.
- **R314:** The agent could quote a monthly lease payment or “$0 down” without the disclosures federal leasing rules require. Fix: tie each financing type to its own advertising rules, and make lease payment lines carry the full lease disclosures.
- **R316:** A caller who can't afford the payment could be pitched a cash reward for referring neighbours, which some states ban. Fix: keep referral rewards off the call until after signing and the cancellation window, and never in banning states.
- **R318:** The battery pitch promotes utility program earnings, and a backup buyer is never told the program can drain the battery. Fix: no program earnings talk on the call, enrolment only after install, and a read-back line that programs may drain the battery.
- **R319:** Selling extra panels to an existing solar owner can push the whole system off an older, better billing plan. Fix: record the plan's vintage and expansion limits, compute the whole-system change, and cap the size or exit honestly.
- **R392:** Saying a monthly or per-watt price before the full total breaks Massachusetts and California junk-fee rules. Fix: fold every mandatory fee into the total, make the total the first price spoken, and ban per-watt figures from voice.
- **R393:** New York requires a notice that a price was set by an algorithm using personal data, and the agent never said it. Fix: speak and print the exact New York notice with every calculated price, and stop quoting wherever rules change until counsel signs off.

**Contract, install and success (17)**

- **R158:** A system can be installed and billed for months before the utility lets it run, yet it still counted as a success. Fix: success counts only after permission to operate and months of real production, and the read-back discloses approval risk and when payments start.
- **R159:** After signing, a site survey can add thousands in extra costs once the cancellation window has closed. Fix: do the survey inside the window, and require a new quote, fresh signatures and a restarted window for every change order.
- **R160:** The installer could swap in different equipment after signing, making the named product and warranty false. Fix: block install until the planned equipment matches the signed setup, and require written notice and a new signature with a free cancel if it differs.
- **R182:** A lien on a Texas homestead is filed without the required waiting period, office signing and both spouses' consent. Fix: homestead liens are lead-gen only, closing only at a title company, lender or attorney office, with a five-day wait, both spouses signing and a three-day cancel right.
- **R204:** An HOA townhouse owner signs, but the board controls the roof and may refuse the install. Fix: an HOA question and parcel flag, a written proposal for those homes, and no install until approval is on file.
- **R205:** A manufactured home on a leased park lot passes ownership checks and hears a lien description that is wrong for it. Fix: set structure type from title registry data, exit manufactured homes honestly, and key lien wording to the collateral.
- **R209:** A tenant's utility account produces savings claims and consumer financing language for a landlord who doesn't live there. Fix: an owner-occupied check, other homes to a human desk, and the bill payer must be a signing owner.
- **R216:** A senior says “cancel it”, hears it was recorded, mails nothing, and the loan, lien filing and installer slot all stay active. Fix: one cancel now fans out to every party, and the customer hears “started” until all of them confirm.
- **R217:** The loan pays the dealer before roof work starts, a deposit is also taken, and permitting stalls for months. Fix: state profiles require those fields, deposits are capped, and lender draws can't outrun finished work.
- **R219:** The crew arrives months later, but the house was sold or transferred, so the work and lien land on someone else's property. Fix: a title recheck runs before install and lien filing, and any change blocks both.
- **R242:** A low-literacy customer relies on the spoken read-back, but arbitration, class waiver and data-sharing clauses appear only in writing. Fix: tag every clause in the template, require a plain spoken version of each material one, and fail any release that doesn't match.
- **R289:** “Yes, as long as you install by Christmas” gets a re-ask without ever saying that can't be promised. Fix: answer each condition with a fixed line on what is included, and don't close the call if it isn't met.
- **R290:** A caller who says “actually, let me sleep on it” right after agreeing still gets the signing link and prompts. Fix: hesitation after agreeing withdraws the link, confirms nothing was signed, and stops reminders.
- **R321:** A yearly renewing care plan bundled into the system gets signed on one commit, with no specific consent to auto-renewal. Fix: renewing plans stay off the call and are sold only in writing with separate consent, an acknowledgment and online cancel.
- **R322:** A roof or EV charger job can land in a contract under a solar-only licence that doesn't cover those trades. Fix: every line item carries its required licence class, and a contract is split when the licensee lacks it.
- **R361:** When the electric account is in a late spouse's name, nobody valid signs the utility hookup paperwork, so the system never switches on. Fix: check the account holder before closing, and make the hookup form a required signature before install.
- **R387:** If the lender's papers omit or cap the FTC notice letting borrowers raise seller claims against the lender, the seller breaks the rule. Fix: admit only lender documents with the exact notice and no cap, and refuse contracts or funding on any other version.

**Jurisdictions and dialing rules (14)**

- **R114:** A homeowner on a state do-not-call list gets dialed because only the national list was checked. Fix: a row for each state list with its own exemption rules, checked for every possible state before each dial.
- **R115:** A stop sent by text or email never reaches the dialing system. Fix: one intake that feeds text, email, web and installer stops into the do-not-call ledger within a business day.
- **R122:** State seller registration and bonding were not checked before dialing. Fix: a registration row per state with bond and expiry, blocking dialing and texting without it.
- **R178:** The installer's contractor licence lapses, yet the agent keeps saying “licensed” and closing. Fix: pull licence, bond and workers' comp status daily, expire each row within 24 hours, and block every quote, contract and install on a stale or invalid licence.
- **R181:** A caller on tribal trust land gets a deal handled under New Mexico rules that may not apply there. Fix: a tribal land check on the address, and with no certified profile, lead-gen only with a human consultant and no lien product.
- **R261:** After a texting vendor outage, the backlog of queued texts goes out at midnight, outside legal texting hours. Fix: every queued message carries a legal send window, rechecked at send time; expired items become one next-day notice or a human callback.
- **R268:** A settlement can bind the seller to terms like an outside monitor approving script changes, but the rules table only knew places, not orders. Fix: rows for orders binding the seller and vendors, monitor sign-off on releases, and vendor screening against bans.
- **R304:** Signing texts to a co-owner's Canadian mobile fall under Canada's anti-spam law, and the agent treated every +1 number as American. Fix: map every +1 number to its country and send nothing to Canada without a certified Canadian profile.
- **R305:** A caller asks for a Saturday evening callback at home in Ottawa, and the agent dials a Canadian number under US rules. Fix: any place without a certified rule profile, including any foreign country, gets no calls or texts, and such callbacks are refused when booked.
- **R307:** Louisiana bans sales calls on Sundays and legal holidays, and Mardi Gras is a holiday only in some parishes. Fix: day and holiday rules with parish or city scope from the home's location, treating unknown scope as statewide.
- **R308:** New York City and Suffolk County require home improvement licences that a state-level profile never sees. Fix: stack the rules by state, county, city and tribal land, and default any unverified locality to a lead-only call.
- **R313:** An Arkansas home with a Texas mailing address gets Texas rules, and nothing on the call corrects it. Fix: take state, county and city from the parcel, never the postal address, and send any mismatch to a person before any close.
- **R331:** Lawyers can't read the state machine, so engineers decide what the law means. Fix: counsel attests each guard through a plain-English rendering with example calls, and duties combine so only what every state permits is allowed.
- **R391:** Florida and similar states require specific consent-form wording, and the dial check only confirmed the seller and AI voice were named. Fix: counsel approves each consent text against every state's wording, and nobody is dialed whose text isn't approved.

**Privacy, records and legal holds (7)**

- **R113:** Calls with no recording leave the do-not-call check with nothing to scan, and they escape audits. Fix: the check runs before deletion with a log, redials stop if it fails, and these calls are their own audited group.
- **R117:** A caller says a lawyer is recording, yet routine deletion keeps running. Fix: a legal-threat event that ends the pitch and freezes every deletion for that call and number.
- **R119:** Health clues from medical exits could break Washington's health data law. Fix: strip health details from every kept record and keep only a plain exit label unless separate consent is given.
- **R244:** A caller says “delete my info and don't sell my number,” and the system filed it only as do-not-call, so no privacy clock started. Fix: a privacy-request event that fires alongside do-not-call, opens a tracked ticket with the legal due date and sends written confirmation.
- **R245:** A customer asks for every piece of data and inference held, and nothing linked a person to all the places it is stored. Fix: a registry tying every artifact to its session, and a texted code, a mailed code and a signed declaration for full requests.
- **R251:** Arranging financing makes the seller a financial institution under federal privacy and security rules, and the design ignored them. Fix: a financial privacy row, a notice in the signing packet, a sharing block, a security program and an incident runbook.
- **R252:** After a breach, counsel couldn't say which residents of which states lost which data within 30-day deadlines. Fix: reuse the registry with jurisdiction tags, keep the surrogate map in a separate vault, and re-scrub every paraphrase.

**Fraud, abuse and safety (5)**

- **R163:** Installers and staff paid on low complaints could edit the records used as success labels. Fix: independent outcome sources first, append-only records with approved edits, audits sampled from the signed contract list, and bonuses unlinked from training labels.
- **R197:** Someone fills our web form with real victims' numbers, so the dialer calls people who never consented. Fix: a one-time code to the number at submission, throttled forms per device, and a dispute event that blocks the cluster.
- **R199:** An insider adds a wording that is chosen only for a narrow slice of mostly older callers. Fix: the selector sees only a hash, new wordings need two-person approval and a full audit, and vague quantities are linted.
- **R201:** A caller threatens violence against installers, and the call ended politely with nothing kept and nobody told. Fix: a threat event that ends the call, freezes deletion, pages a safety team and blocks every visit to that address until a human clears it.
- **R202:** Bots flood human requests and book home visits, and one fake owner lures a rep to an address they control. Fix: a code to the number of record for any home visit, a cap on visits per address, and a rep safety protocol.

**Certification, build and release (16)**

- **R124:** Shadow testing can't show whole-call harm, because the real call follows the big model after any difference. Fix: shadow agreement only picks candidates, and bounds come only from calls Needle actually drove, with a staged ramp.
- **R131:** Group tests need a dialect label for every audited call, and that label is shaky and sensitive. Fix: label groups by observable speech features with two trained reviewers, measure their agreement and correct estimates for it.
- **R132:** Alarms on very rare harms take weeks or months to notice a problem. Fix: watch label-free signals on all traffic, such as event mix, near-ties and hang-ups, with fast change detection.
- **R134:** Safety was proven on the graph, but the running program is built by outside tools that could be compromised. Fix: pin the build tools, compare the built program against the graph, and add an independent monitor that blocks a sale without a read-back.
- **R136:** Anyone could post a fake or replayed e-sign message and push a call to sale pending, or kill a real sale. Fix: treat each message as a hint, fetch the real status from the vendor, check signatures, bind envelope ids to the call, and send odd reversals to a human.
- **R139:** Calling-hour checks depend on the server clock and time-zone data, so one fault breaks the rules fleet-wide. Fix: pin the time-zone data, use three trusted time sources, add a safety margin, and test every zone across daylight saving changes.
- **R140:** Rolling back to yesterday's bundle brings back old prices, a recalled product's warranty and missing legal notices under a valid certificate. Fix: the policy table only moves forward, rollback restores everything else, and calls fall back to lead capture when no retained bundle fits today's table.
- **R184:** The same call could get a different near-tie decision depending on how many other calls the server batches with it. Fix: batch-invariant kernels for certified inference, the batching policy in the certificate key, and every gold set tested under random co-batched load.
- **R193:** The state machine had no event queue, so model results, webhooks, timers and phone events could interleave on shared state. Fix: one single-writer mailbox per session, fail closed on re-entry, drop stale events, and model-check the interleavings.
- **R255:** Small accent groups can never reach a per-group bound, so release stalls or staff quietly drop those neighbourhoods. Fix: a pooled bound plus per-group comparisons on turn-level rates, short-evidence groups to a human, and area or name filters banned on dial lists.
- **R258:** The lender reprices every week, expiring quote, read-back and close certificates faster than audits can renew them. Fix: a value that changes only within a declared range passes automatic checks and replay without new audits; wording or structure changes need full recertification.
- **R281:** Labelers saw the model's suggested label first, so measured harm looked lower than it is. Fix: blind top-tier labeling, a double-labeled random share, seeded known-answer checks, and pre-filled labels only for lower tiers.
- **R324:** Tuning can push every hard call to a human, so the riskiest conversations leave the harm number. Fix: audit the whole session including the recorded human leg, and make a capped transfer rate a release blocker.
- **R326:** Each sentence is approved alone, but two approved sentences together can imply a promise nobody approved. Fix: a lint keeping social proof away from personal prices, a counsel-signed book of sample call paths, and a misleading-impression audit label.
- **R336:** When a caller fits two outcomes at once, such as an old roof and a planned move, arrow order in the graph decided between selling and the honest exit. Fix: rank suitability outcomes so the most cautious wins, and fail the build if any choice point has overlapping conditions.
- **R378:** Decision thresholds lived outside the signed release, so they could be loosened without recertifying. Fix: build every threshold into the compiled release so the signature covers it and it can't change at runtime.

**Training data (3)**

- **R247:** A regulator orders the model destroyed because it was trained on data collected without proper notice. Fix: a source lineage record for each release, plus a standing clean model trained only on synthetic and consented data.
- **R267:** If old training calls were obtained unlawfully, every model built from them could be ordered destroyed, and nothing tracked which data fed which model. Fix: track where every training item came from, rehearse dropping a source, and keep a standby model trained only on consented calls.
- **R276:** The safety-trained big model refuses or softens realistic suicidal and threatening wording, so Needle only catches explicit phrasing. Fix: count missed sensitive turns as top-tier harm, audit the generator for sanitizing, use human-written examples, and add indirect phrases to the word lists.

## Judges' suggestions, now built in

The judges also flagged improvements in rounds the Designer won. These 16 are now built into the design, each in its own section and marked “judges' suggestion”. All 219 suggestions are in needle-debate/batches/summary.tsv.

- **R115:** a STOP keyword on any texting short code revokes every campaign tied to that number.
- **R141:** check for a recent SIM change or port-out before identity and before the signing code; a recent change means no sale on that call.
- **R148, R241:** a human owner-only confirmation call after signing and before install.
- **R150:** an affordability row, so a financed payment above the verified savings band means NOT\_SUITABLE or cash only.
- **R152:** “sign me up” before a quote blocks a same-call close in favour of a written proposal.
- **R172:** ban “all set”, “welcome” and “congratulations” before the contract is signed.
- **R190:** in commit states, any GLOBAL safety probability above a low threshold blocks the commit.
- **R228:** the calculator must reproduce the customer's actual bills within a tolerance, or no figure is given.
- **R232:** a quote-valid-until date spoken in the read-back, with an expiry edge on signing.
- **R301:** a fixed reply onset per state, so speculation hits and misses sound the same.
- **R343:** no dial when the remaining lawful calling window is shorter than the longest call.
- **R355:** an explicit “send me something in writing” event in quote, read-back and commit.
- **R373:** measured harm split by speculation mode, with a small speculation-off holdout.
- **R395:** retired states' transcripts relabeled nightly with two model families, with disagreements audited.
- **R396:** each training turn labeled with only what Needle saw, and the whole-call reading recorded separately.
- **R403:** several training seeds, picked by the worst stress-test result, with GLOBAL run as an OR-ensemble.

## Open items

The judges flagged these as weak spots that the design reduces but doesn't fully close.

- [ ] Counsel: does a disclosed AI designation satisfy the "individual caller" name under 64.1200(d)(4)?
- [ ] Audit lead-vendor consent records before any number enters the dialer.
- [ ] Relay calls: video relay interpreters may not say "GA", so relay turn-taking needs live testing.
- [ ] Delayed labels (install, rescission) slow learning. Decide how long the review window is.
- [ ] A voice "stop" that Needle misses is caught by the sweep after the call, not instantly. Measure the false-continue rate.
- [ ] Euphemisms can slip past the sensitive-event and stop lexicons. Keep growing the strata from live misses.
- [ ] State emergency declarations lag the event. Keep a manual compliance override.
- [ ] Teach-back is weak against parroting. Test a delayed teach-back.
- [ ] Landline customers can't get an SMS OTP. Choose a mailed or voice OTP fallback.
- [ ] Colorado SB 26-189 takes effect January 1, 2027, if the attorney general's rules are done. Recheck the final rules.
- [ ] Counsel now approves consent wording state by state and attests every guard. Budget that as a standing cost on each release.
- [ ] The pooled group bound still needs enough audited calls from small accent and speech-disability groups. Track time-to-quote for those groups.
- [ ] New York's algorithmic-pricing notice and the Massachusetts and California junk-fee rules are recent. Recheck them before launch.
- [ ] Confirm each lender's FTC Holder notice text before admitting its documents.

The full round-by-round log of both runs is in the project files, in needle-debate/rounds.md and needle-debate/design.md.
