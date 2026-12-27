# Case studies — problem, solution, verified outcome

These are bounded examples from my work. The first two describe real operational or authored outputs; the others describe reproducible reference-tool evaluations. They are not claims of customer outcomes, certification or autonomous reliability.

## Real-world work

### 1. Eburg Jobs — make local opportunities easier to find

**Problem:** Local job information is scattered across employer websites. Outdated or repeated entries make it harder for residents to find the actual application.

**Solution:** Build a local job board that links to employer-controlled applications. Use source-backed identity, employer-link QA, conservative closure decisions and review before publication. Keep the live service separate from a generic, portable board starter.

**Verified outcome:** The December 26, 2026 operator review recorded ten listings first made public that day. A separate paginated catalog read on December 26 (Pacific time), with one consistent snapshot across 14 pages, counted 273 records: 193 verified, 3 active and 77 closed, or **196 nonclosed entries**, across 80 source records. These are catalog counts, not a count of new employment, successful applications, or independently reopened employer listings. Source freshness changes; the dated snapshot is not a current promise.

**Explore:** [Live Eburg Jobs board](https://eburgjobs.com/) · [Generic Community Jobs Board starter](https://github.com/jonathon2333/community-jobs-board/blob/d74cf8fd0492ddb766944ceea9dbfa59639ae1cd/README.md) · [QA record](https://github.com/jonathon2333/community-jobs-board/blob/d74cf8fd0492ddb766944ceea9dbfa59639ae1cd/docs/QA.md). The public starter uses fictional rows, not the live catalog.

### 2. Crosswind Creative — deliver a clearer narrated film

**Problem:** A year-in-review animated business film contained long quiet spans, a problematic board-projection spill, and a visible profile shot that did not work with the narration.

**Solution:** Inspect decoded media, map corresponding cues instead of comparing mismatched timestamps, correct targeted visuals and shorten unnecessary waits while retaining the recorded voice. Use a landscape cutaway instead of implying unverified side-profile lip sync.

**Verified outcome:** The actual before/after narrated exports measured 300.708 and 278.75 seconds (**21.958 seconds shorter**). In a separate earlier/corrected matching-frame test the lettering spill disappeared; wall-region pixels differing by more than the stated channel threshold fell from 4.1% to 0%. In a protected prefix/suffix test, 4,256/4,256 ordered video packet payloads matched; this does not establish audio or timing equality. The final 4:39 film is available on the personal YouTube channel. These are concrete observations, not complete editorial, lip-sync, or accessibility certification.

**Explore:** [2026: A Year of Building](https://www.youtube.com/watch?v=xB0r0qutWCI) · [Real-media validation notes](https://github.com/jonathon2333/icm-video-qa/blob/862b13786f983cb69829ab6df6892608992641eb/evidence/real-media-validation-notes.md) · [Visual regression notes](https://github.com/jonathon2333/icm-video-qa/blob/862b13786f983cb69829ab6df6892608992641eb/evidence/visual-regression-pilot-notes.md). Private production files, raw test clips and unrelated account details are not published.

## Reproducible engineering examples

### 3. ICM Project Tracker — durable handoffs and safe recovery

**Problem:** A restarted assistant or interrupted write can lose a decision, a pending handoff or the distinction between an approved version and a proposed candidate.

**Solution:** Use a single authoritative local register, append-only event history, exact event and revision checks, derived open-decision views, and a separate human approval and release-receipt gate. Back up to a new path, restore into isolation, compare state and history before any activation.

**Verified outcome:** v0.1.0 passed **48 automated tests**, including competing writers, an uncommitted process interruption, corrupt snapshot rejection, stale revisions, and approval-gate checks. A fictional walkthrough restored and read back an identical projection and distinguished copied from restored-and-checked. Not a production tracker integration or live recovery.

**Explore:** [Recovery walkthrough](https://github.com/jonathon2333/icm-project-tracker/blob/1dbd40e3e97b47d6a1ca0225a8b67e42eee5167f/examples/walkthrough.md) · [Test receipt](https://github.com/jonathon2333/icm-project-tracker/blob/1dbd40e3e97b47d6a1ca0225a8b67e42eee5167f/evidence/test-results.txt).

### 4. Security Review Skill — make missing evidence explicit

**Problem:** Security questionnaires can create false assurance when a policy or public page is mistaken for proof of an underlying control.

**Solution:** Map reviewer-supplied redacted observations to selected control objectives. Unknown, stale, conflicting or out-of-scope data cannot create a pass. Compare a narrower correction against the same reviewed target.

**Verified outcome:** v0.1.0 passed **47 automated tests**. In the fictional correction fixture, the target web issue was corrected and three other unresolved HOLD items remained. Four fictional example reports reproduced exactly in clean-package testing. No actual client, insurer submission, compliance certification, security scan or production fix is represented here.

**Explore:** [Review examples and commands](https://github.com/jonathon2333/security-review-skill/blob/1f8a3be833722b605bc6eba112b0bd043218625a/START-HERE.md) · [Test receipt](https://github.com/jonathon2333/security-review-skill/blob/1f8a3be833722b605bc6eba112b0bd043218625a/TESTING.md).

### 5. Content Repurposing Tool — preserve source facts during adaptation

**Problem:** Repeatedly making platform-specific video drafts can lose the original facts, create duplicates, crop content badly or obscure what still needs review.

**Solution:** Use an approved source manifest, explicit clip spans and factual hooks to prepare local exports, captions, source-frame cover candidates, and separate human/technical QA records.

**Verified outcome:** v0.1.0 passed **39 automated unit/integration tests**. One generated eight-second silent fictional source yielded all eight expected drafts (six video derivatives and two text drafts); 49 artifact hashes matched. Real LIVE input, speech/ASR, actual native publishing and end-to-end Video QA integration were not established by this test.

**Explore:** [Quick start](https://github.com/jonathon2333/content-repurposing-tool/blob/d4e63ac3d2af929e7ed8bd14621bfd5b89c8c19b/START-HERE.md) · [Test evidence](https://github.com/jonathon2333/content-repurposing-tool/blob/d4e63ac3d2af929e7ed8bd14621bfd5b89c8c19b/docs/TESTING.md) · [Fixture receipt](https://github.com/jonathon2333/content-repurposing-tool/blob/d4e63ac3d2af929e7ed8bd14621bfd5b89c8c19b/examples/verified-fixture-receipt.json).

### 6. Job Search Engine — separate authorization from submission

**Problem:** A job seeker needs a truthful way to find matches, avoid duplicate applications and distinguish a submit click from a receipt.

**Solution:** Use a private source résumé and criteria, verify the exact employer form, prepare supported claims, submit only within authority, and reconcile receipts in a private ledger.

**Verified outcome:** The published research describes fictional blind evaluations, a 12-opening supervised field check (no submission), and one separately verified authorized live-pilot submission and receipt. The v1.0.1 four-case retest matched all four expected decisions. This is not a promise of interviews or hiring, and does not establish unattended application reliability.

**Explore:** [Evidence index](https://github.com/jonathon2333/job-search-engine/blob/fd0e44da49e59658ab52e2c750ca670674be6e32/research/README.md) · [Public supervised field check](https://github.com/jonathon2333/job-search-engine/blob/fd0e44da49e59658ab52e2c750ca670674be6e32/research/field-check.md) · [Evaluation results](https://github.com/jonathon2333/job-search-engine/blob/fd0e44da49e59658ab52e2c750ca670674be6e32/research/qa/Results.md). No private career materials or personal application history are reproduced here.
