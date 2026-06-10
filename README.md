# Open Source Contribution Log — Roy Alda

**Program:** CodePath DTS SU26 — AI301
**Student:** Roy Alda ([@LifeBringer](https://github.com/LifeBringer))
**Status:** Phase I Complete
**My fork:** https://github.com/LifeBringer/pulumi-awsx

---

## Phase I: Issue Selection

### Issue

**[pulumi/pulumi-awsx#1365 — VPC should filter out Local Zones & Wavelength Zones when fetching the list of AZs](https://github.com/pulumi/pulumi-awsx/issues/1365)**

Labels: `good-first-issue`, `help-wanted`, `kind/enhancement`, `size/S`

**Problem summary:** When a user creates an `awsx.ec2.Vpc` without explicitly listing availability zones, the library calls AWS's `getAvailabilityZones` API with no filters, so the returned list can include Local Zones and Wavelength Zones in regions where the account has opted into them. Those zone types don't support core networking resources like NAT gateways, so the VPC deployment fails with confusing errors. The fix is to filter the availability-zone lookup down to standard AZs (the `opt-in-status: opt-in-not-required` filter suggested in the issue body) in `awsx/ec2/vpc.ts`, while leaving explicitly user-specified zones untouched.

### Why I Chose This Issue

I chose this issue because it sits exactly at the intersection of my three selection criteria: it's a maintainer-curated `good-first-issue`, it's TypeScript (my strongest language alongside Python), and Pulumi is a genuinely remote-first company — their job postings describe distributed-by-default operation, and they're Seattle-based, so squarely in Americas time zones, which matters to me since I'm targeting remote-first companies in my region.

What convinced me after reading the full thread and the live code:

1. **The design is pre-approved.** The issue was written by a maintainer and the body contains the suggested fix itself (add an opt-in-status filter to the `getAvailabilityZones` call). I'm not guessing at what the maintainers want.
2. **Maintainers re-confirmed interest recently.** A maintainer (corymhall) re-triaged the issue on 2026-03-16, applying `help-wanted`, `good-first-issue`, and `size/S` (estimated 1–2 days of code work) — this is not a stale wish-list item.
3. **It's verifiably unclaimed.** As of 2026-06-10: open, zero comments, no assignees, and no PR in any state (open, closed, or merged) has ever referenced it. The unfiltered call still exists on `master` in `getDefaultAzs` (`awsx/ec2/vpc.ts`, ~line 574).
4. **I can test it without an AWS account.** The provider's Jest suite (`make test_provider`) already mocks `getAvailabilityZones` and inspects its call arguments, so a unit test proves the fix. The repo has a devcontainer, a devbox setup, and an AGENTS.md that explicitly welcomes AI-assisted contributions — a great match for how this program teaches us to work.
5. **What "fixed" looks like is crisp:** a default `awsx.ec2.Vpc` only ever places subnets in standard availability zones, with a unit test asserting the filtered API call.

The scope risk I'm accepting: the code has evolved since the issue was filed (the call now takes a `region` argument), so my change must merge the new filter with the existing arguments rather than copy-paste the snippet from the issue — a small, known adaptation.

Left a [comment on the issue](https://github.com/pulumi/pulumi-awsx/issues/1365#issuecomment-4667727978) (2026-06-10) expressing intent, outlining my test-first plan, and asking whether the filter should be unconditional or configurable.

### Issue Selection Checklist (my notes)

| Check | pulumi-awsx #1365 | Runner-up: pocket-casts-ios #1952 | Runner-up: teku #10247 |
|---|---|---|---|
| 1. I understand the problem | ✅ one-sentence explainable | ✅ RTL bug, repro video in issue | ✅ add `--log-format=json` flag |
| 2. Scope fits 3–4 weeks | ✅ maintainer-sized S (1–2 days code) | ✅ small localized fix | ✅ bounded, reference impl exists |
| 3. Matches my skills | ✅ TypeScript | ⚠️ Swift/UIKit (learnable) | ⚠️ Java/Gradle (stretch) |
| 4. Active & claimable | ✅ verified live 2026-06-10 | ✅ verified live 2026-06-10 | ✅ but approach needs maintainer confirmation |
| 5. Helpful context | ✅ fix suggested in issue body | ✅ exact repro steps + video | ✅ sibling project has merged reference PR |
| 6. Clear setup docs | ✅ devcontainer + DEVELOPMENT.md | ✅ `make external_contributor` | ✅ good docs, heavy build |
| **Score** | **6/6** | **6/6** | **5/6** |

All three survived adversarial verification (live GitHub checks for open/linked PRs, claims in comments, staleness, and hidden scope). Several higher-volume candidates were eliminated by live verification despite looking good on paper: the Backstage community-plugins chores (claimed upstream with open PRs), Home Assistant's DeviceScanner migrations (hidden requirement to author a PyPI library + need for physical router hardware), WooCommerce Payments (external PRs effectively unreviewed; dev-tools repo now private), and Parabol (requested behavior already implemented; no community merges in 6+ months).

---

## Phase II: Understanding & Planning

> Status: drafted in advance from issue-thread and codebase research; to be validated against the running dev environment during Phase II. Items marked TODO are evidence I have not produced yet.

### Understanding the Issue

- **Component:** `awsx` is Pulumi's higher-level AWS library (a multi-language provider written in TypeScript). The `Vpc` component resolves which availability zones to use in `getDefaultAzs()` in `awsx/ec2/vpc.ts` (~line 574 on current `master`).
- **Root cause:** `getDefaultAzs()` calls `aws.getAvailabilityZones(...)` with no `filters`, so in accounts that opted into Local Zones (e.g., `us-west-2-lax-1a`) or Wavelength Zones, those zones can be returned and selected for subnet placement. NAT gateways and several other resources are unsupported there, so `pulumi up` fails.
- **Intended behavior:** default AZ discovery should return only standard AZs — AWS distinguishes them via `opt-in-status: opt-in-not-required` (standard AZs) vs `opted-in` (Local/Wavelength zones).
- **Constraints:** users who pass explicit `availabilityZoneNames` must keep full control (no filtering of explicit input). The function recently gained a `region` argument (PR #1942), so the filter must compose with existing arguments.
- **Out of scope:** any option to deliberately include Local Zones — unless maintainers ask for it in review.
- TODO: confirm the exact current shape of `getDefaultAzs()` and its call sites after cloning; confirm whether the multi-language provider schema is affected (expectation: no — this is runtime behavior, not a schema change).

### Reproduction Process

1. **Code-level (no AWS account):** read `awsx/ec2/vpc.ts` on `master` and confirm `aws.getAvailabilityZones` is called without `filters`. ✅ confirmed via the GitHub API on 2026-06-10; TODO: re-confirm in my local clone.
2. **Unit-test-level (primary, no AWS account):** write a Jest test in the provider test suite that mocks `getAvailabilityZones` (existing tests already do this) and asserts the arguments it is called with. Today that test demonstrates the missing filter; after the fix it asserts the filter is present. TODO: failing-test commit link.
3. **Real-AWS-level (stretch, optional):** in an AWS account with a Local Zone opted in, create a default `awsx.ec2.Vpc` and observe zone selection / NAT gateway failure before the fix, success after. TODO: decide whether I have AWS access for this; screenshots if so.

### Solution Approach (UMPIRE)

- **Understand:** Default AZ discovery returns all zone types; unsupported zone types break core VPC resources. Input: optional `region`; output: list of AZ names used for subnet layout. "Fixed" = only standard AZs returned by default.
- **Match:** This matches a known AWS pattern — the `DescribeAvailabilityZones` API's `opt-in-status` filter (same approach Terraform users apply to the `aws_availability_zones` data source). Two recent merged PRs touched this same function (#1703 better errors, #1942 region argument) and serve as templates for an acceptable change + test shape in this repo.
- **Plan:**
  1. Set up env (devbox shell or devcontainer; Node + Go toolchains per DEVELOPMENT.md).
  2. Write the failing unit test (assert filter args on the mocked `getAvailabilityZones` call).
  3. Add `filters: [{ name: "opt-in-status", values: ["opt-in-not-required"] }]` to the invoke args in `getDefaultAzs()`, merged with the existing `region` argument.
  4. Run `make test_provider` and lint; fix fallout in any tests that assert the old call shape.
  5. Check CHANGELOG/docs conventions in CONTRIBUTING.md and update as required.
  6. Open PR referencing #1365 with before/after behavior description.
- **Implement:** TODO — implementation notes, branch name, commit links (Phase III).
- **Review:** self-review the diff; verify no schema/codegen diff (`make build` artifacts clean); respond to maintainer review.
- **Evaluate:** edge cases — regions with no opted-in zones (behavior unchanged), explicit `availabilityZoneNames` (bypasses filter), `numberOfAvailabilityZones` larger than the filtered list (error message should still be the improved one from #1703).

---

## Phase III: Build

### Testing Strategy

- **Unit (primary):** Jest provider tests via `make test_provider` — no AWS credentials needed. New test: `getDefaultAzs` passes the `opt-in-status` filter and respects the `region` argument. Existing suite guards against regressions in zone-count logic.
- **Static:** repo lint/build targets per DEVELOPMENT.md; TypeScript compile across the affected package.
- **Integration (stretch):** AWS-backed examples under the repo's integration tests require credentials; not required for this change per maintainers' test guidance. TODO: note here if I run any.
- **Evidence:** TODO — test output, CI run link after PR.

### Implementation Notes

- TODO: branch, commits, surprises found while implementing, review-driven changes.
- Known-ahead notes: full builds are memory-hungry (~12GB for the container build) — prefer `make test_provider` for the dev loop; AGENTS.md documents the expected AI-assisted workflow and fast validation paths.

---

## Phase IV: Pull Request & Review

### Pull Request

- TODO: PR link, title, description summary.
- PR etiquette plan: reference `#1365`, summarize before/after, call out the test demonstrating the fix, note the explicit-AZ bypass.

### Maintainer Feedback Log

| Date | Reviewer | Feedback | My response |
|---|---|---|---|
| TODO | | | |

---

## Learnings

- TODO (ongoing). Early lessons from Phase I:
  - A curated issue list goes stale fast — of 27 candidates verified live, several "open unclaimed" issues were already fixed by merged PRs that never referenced the issue number. Always verify against GitHub, not the spreadsheet.
  - "Good first issue" labels can hide structural blockers: one project required authoring a new PyPI library plus physical hardware; another bans AI-assisted PRs on exactly the issues labeled for beginners; another doesn't review external PRs at all. Checking *merge behavior toward outside contributors* is as important as checking the issue itself.

## Appendix: Vetted Backup Issues

The course allows swapping issues with no penalty during Phase I. These runner-ups passed the same live verification and adversarial review (open, unassigned, unclaimed, no PR in any state attempting them, active maintainers, current setup docs — verified 2026-06-10) and are my fallbacks if my chosen issue develops a blocker:

1. **[Automattic/pocket-casts-ios#1952 — Player doesn't appear as the first screen when using RtL language](https://github.com/Automattic/pocket-casts-ios/issues/1952)** (6/6). A crisp UI bug with exact repro steps and a screen recording in the issue body: in right-to-left languages, tapping the mini player opens the Bookmarks tab instead of Now Playing. The suspect tab-paging math in `PlayerContainerViewController+Scroll.swift` has no RTL handling. The repo merges external PRs, documents a dedicated `make external_contributor` setup, and ships CLAUDE.md/AGENTS.md. Trade-off: Swift/UIKit is outside my core stack, but the fix is small and localized, and I'm on macOS with Xcode. Automattic is the canonical remote-first company (fully distributed since 2005, US-based).

2. **[Consensys/teku#10247 — Add option to log as JSON](https://github.com/Consensys/teku/issues/10247)** (5/6). Add a `--log-format=json` CLI flag to an Ethereum consensus client, wiring a Log4j2 JSON layout through the existing logging config — with a merged reference implementation of the identical feature in sibling project web3signer (PR #1146) to model on. Trade-offs: Java/Gradle is a stretch from my Python/TS base, a CLA is required, and one maintainer initially preferred a docs-only approach (though another applied `good first issue` two days later) — so step one would be confirming the flag-based approach in the thread. Consensys is verified remote-first with Americas-friendly time zones.

## Resources

- Chosen issue: https://github.com/pulumi/pulumi-awsx/issues/1365
- Repo dev guide: https://github.com/pulumi/pulumi-awsx/blob/master/DEVELOPMENT.md and CONTRIBUTING.md
- Related merged PRs (templates for this change): pulumi/pulumi-awsx#1703, pulumi/pulumi-awsx#1942
- AWS docs — `DescribeAvailabilityZones` / `opt-in-status` filter, Local Zones & Wavelength Zones documentation
- Pulumi remote-first evidence (my criterion #2): Pulumi careers/job postings (distributed-by-default), Seattle HQ (Americas time zones)
- CodePath AI301 course materials; First Contributions tutorial: https://github.com/firstcontributions/first-contributions
