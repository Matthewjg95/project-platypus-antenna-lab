# Session knowledge — Antenna Lab

Notes recovered from Claude Code sessions on Sep 4 and Oct 10, 2026, captured so they aren't
lost in chat history. Items marked **(unconfirmed)** need Matthew's check.

## 1. Work on an unmerged branch

- **Branch `claude/contest-tag-automation-issues-6aa3et`** (a PR #3 ref exists for it on GitHub)
  carries two commits that are not on `main`:
  - `0c3f8e5` (Sep 4) adds `.github/workflows/release.yml` and removes the `v*` tag trigger
    from `ci.yml`. The release job is a superset of CI's Windows job, so running both on a tag
    would build twice.
  - `779a208` (Oct 10) corrects the Rev 7.13.1 substrate string in `PlatypusCatalog.java`
    (see §3).
  _Source: "Contest tag automation and issue review" session, Sep 4 and Oct 10, 2026_
- The `recovery-2026-08-18` branch points at the same commit as `main` (`13cc27f`), so it holds
  nothing unique. (Checked with `git ls-remote` during this sweep.)

## 2. Release workflow (on the branch)

- **Trigger and build:** runs on `v*` tags on windows-latest with Temurin 26 and
  `gradle/actions/setup-gradle@v4`. It runs `./gradlew build`, then publishes a GitHub Release
  (`softprops/action-gh-release@v2`, generated notes) with two assets from `app/build/dist/`:
  - `AntennaLab-<version>-windows-x64.zip` from `:app:packageZip` (the recommended download:
    no WiX, no SmartScreen prompt).
  - `Antenna Lab-<version>.msi` from `:app:packageInstaller`.
- **Task order matters.** The `doFirst` in `commonJpackageArgs` deletes the previous app image
  *and any `*.msi`/`*.exe`* in `dist/`. The workflow therefore runs `packageZip` and then
  `packageInstaller` as two separate Gradle invocations, zip first.
- **WiX may be missing on the runner.** `packageInstaller` needs WiX 3.x, which newer
  windows-latest images dropped. A step checks for `candle.exe`, installs WiX with Chocolatey
  only when it's missing, and appends its bin dir to `GITHUB_PATH`, because a running job
  doesn't see choco's machine PATH change.
- **Guard step:** the release fails if either artifact is missing, since jpackage has
  "succeeded" without output before.
- **Validation:** both workflows passed PyYAML parsing and `actionlint` v1.7.7. CI only runs on
  pushes to `main` and on PRs, so the branch push itself ran nothing.
- **Known bug to fix before the first release tag:** the app version is hardcoded as `0.1.0` in
  `app/build.gradle.kts` (line 88). A `v0.2.0` tag would publish files named
  `AntennaLab-0.1.0-…`. Derive the version from the tag, or fail when the two disagree.
  (Claude's own bug; flagged Oct 10 and not yet fixed. Note that tags `v1.0.0-submission` and
  `v0.2.0-hardware-validated` already exist.)
  _Source: "Contest tag automation and issue review" session, Sep 4 and Oct 10, 2026_

## 3. Rev 7.13.1 surface finish: the catalog is wrong on `main`

- `PlatypusCatalog.SUBSTRATE` on `main` says "ENIG, purple mask". Matthew confirmed the 7.13.1
  boards were ordered from **JLCPCB with leaded HASL**. The ENIG came from the KiCad README's
  design spec and was copied into the catalog in commit `5822b33` (Aug 7). The branch fix
  changes it to "FR4 TG135, h=1.6mm, er=4.4, tan d~0.02, 2-layer, 1oz outer copper, leaded
  HASL, purple mask".
- **Saved lab libraries still say ENIG.** The app seeds the Platypus boards only when the
  library is empty (`AntennaLabApp.java` around line 108). Edit the three board records in the
  app by hand, and don't delete the library to re-seed it, or the experiments go with it.
- The fix wasn't compiled: that cloud container only had JDK 21, and the project's preview
  class files need exactly JDK 26.
  _Source: "Contest tag automation and issue review" session, Oct 10, 2026_
- Naming: "Rev 2" in issue #1 and in the Tindie × NextPCB paperwork is the same board as KiCad
  Rev 9. _Source: "Contest tag automation and issue review" session, Oct 10, 2026_

## 4. Next steps proposed Oct 10 (Matthew deferred them: "I'll look at this for antenna lab later")

Claude's suggested order is item 1's version fix, then item 4, then item 5.

1. Merge the CI/release branch after fixing the version bug above.
2. Correct ENIG in the saved lab library (see §3).
3. **Stale docs:**
   - README's "Deliberately not implemented yet" section (about line 317) still says serial
     capture throws. Serial capture works; only `ReplaySource` is still unbuilt.
   - `docs/TOMORROW.md` is the finished Aug 15 contest plan. Archive or delete it.
4. **Model the Rev 9 board differences as real fields.** Add fields to `Dut.PatchAntenna` for
   mask state (bare/masked), panel position/column and surface finish, with a schema version
   bump. Add a Rev 9 catalog of the 9 boards whose IDs match the VNA file naming
   (`<rev>_<design><board#>_<bare|mask>`).
   - The column layout is deliberate. Col 1 is bare + MMCX, col 2 masked + u.FL, col 3
     masked + MMCX.
   - Columns 1 vs 3 isolate the mask (VNA M3). Columns 2 vs 3 isolate the connector (VNA M4).
   - A finish field (instead of free text) would have stopped the ENIG error from spreading.
5. **Touchstone (`.s1p`) import.** It is the highest-value feature, because every milestone in
   the hardware repo's `VNA_TEST_PLAN.md` produces `.s1p` files and the session store currently
   rejects a `vna_s1p` source as unknown. Build it from the published spec now and add a real
   VNA export as a test file later. Scope:
   - Resonant frequency, return loss there, −10 dB bandwidth and impedance (M1).
   - An |S11| plot and a report section.
   - The M0 repeatability check: re-mated sweeps agree within ±5 MHz / ±2 dB.
   - Cal-plane metadata stored with each sweep.
   - The M2 edge resistance R/cos²(πy₀/L), computed from the stored feed inset and patch length.
6. Start VNA work on the existing 7.13.1 boards; there's no need to wait for Rev 9.
7. Restructure issue #1 (see §5) and set a trial count.
8. Commit the first real dataset under `experiments/`. The folder doesn't exist yet; issue #1
   wants it as the regression fixture.
9. **Later:**
   - Replay is unblocked: raw serial bytes have been logged since commit `13f8837` and the Tab5
     format is parsed, so replay can feed the logs back through the existing parser.
   - A session overlay is useful for comparing Rev 7.13 against Rev 9 and bare against masked.
   - Park SCPI instruments and AI assistance until the VNA work and campaign are done.
_Source: "Contest tag automation and issue review" session, Oct 10, 2026_

## 5. Issue review (Sep 4; issues left unedited)

- **General:** neither open issue has labels. Claude suggested something like
  `campaign` / `hardware` / `deferred`.
- **#1, Rev 2 validation campaign:**
  - It is an epic: split it into a sub-issue checklist (procure/inspect, register DUTs, run
    the campaign, analysis/report, commit the dataset, README + follow-ups).
  - Add a status heartbeat for the board delivery. (The boards arrived Nov 2, 2026, per the
    patch-antenna sessions.)
  - Move the methodology bullets to a `docs/campaign-protocol.md`.
  - Replace "enough repeated trials" with a number, e.g. ≥10 interleaved trials per design per
    configuration.
- **#2, deferred ADL5920 scalar analyzer:**
  - Add a wake-up trigger ("revisit after #1 closes").
  - Add phase 1 on the ADI ADL5920 eval board with known loads (exit when measured within about
    1 dB of a reference) before any custom PCB.
  - Name the RF source, which is the biggest unstated unknown, plus the MCU/ADC and budget as
    open questions.
  - The ADL5920 is a leadless LFCSP, so any custom board for it needs ENIG, not HASL (noted
    Oct 10).
- `gh` wasn't available in the cloud session; the GitHub MCP tools did the same job.
_Source: "Contest tag automation and issue review" session, Sep 4 and Oct 10, 2026_
