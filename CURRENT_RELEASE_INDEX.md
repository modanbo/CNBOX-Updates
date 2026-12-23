# NAJXBox Current Public Release Index

Updated 2026-12-23. Manager Creator 2.1.7 only. Box, MoE and Language unchanged.

## Current install authorities

**External Aslain upstream:** `latestAslainVersion` in the live `channel.json` is **`2.4.1.0 #07`**, independently verified from official original installer SHA `2ea37fe040b7b547959774feeb1f67bf3d8df6a8271dda3bc76f9224ee4c6c75`. Native Choice36 #07 compatibility is an **independent, private TEST_ONLY workstream** ([Issue #20](https://github.com/modanbo/NA-BOX/issues/20)); its candidate is **NOT published** to this Public channel and is **not** a new BOX formal version. Game Runtime and actual Creator physical Apply/Rollback remain NOT_TESTED. The product download versions and SHA entries below are unchanged.

**Manager storage** The current GitHub distribution contains one Creator version with three byte-identical filenames. Older binaries are archived in Drive. Preserve all required build, audit and recovery tools.

- Public Manager discontinued. No Public EXE or update URL.
- [Manager Creator 2.1.7](manager/NAJXBox_Manager_Creator_v2.1.7.exe) / SHA256 `4d0bdf6df314ca176b94071bdd14a3f89a6307c7b17ebfa205a3cf4630624663`
- Box formal/display **current published release: 1.2.1** / WoT 2.4.1.0 / XVM 13.1.0.0098; **exact original owner-approved BOX-only T03 bytes, no repackage**, 533 files, SHA256 `ce38abf70ca43b443810a375d067367622b5cac96263511cef63c0b9186be36f`; GitHub Public `payloads/2.4.1.0/unified/CNBOX_PAYLOAD_1.2.1.zip`, functional manifest `manifests/2.4.1.0/CNBOX_FUNCTIONAL_R34_R2F9_R6_1.2.1.json` SHA256 `ea9ac327d7c27e0fd1ab43cfd2ec08bc6fb79038f81c7c337504954745fec94b`. Google Drive FINAL (access-controlled) https://drive.google.com/file/d/1sEPP-51tvNUPBWJ6KtpTAewwNCtB8WUM/view. **Normal standalone BOX does not depend on Aslain installation**; #05 is source provenance only. Owner explicitly waived new T03 Runtime as an admission condition; actual new Runtime remains **NOT_TESTED**, not PASS.
- Box **historical 1.2.0 ROLLBACK / WoT 2.4.1.0 (DRIVE ONLY)**: exact ZIP SHA `70c756fe280c76dbac2655d5bb1428d635f0e004f52d480dc5acf8fbb9ee1fe9`; original [Drive ZIP](https://drive.google.com/file/d/1g6T6pSm97lmF7-L7VIcHAgV1X03rKvWd/view). Old Public `CNBOX_PAYLOAD_R6.zip` removed from current release tree; historical functional manifest retained only for forensic reference.
- Box **1.1.0 (WoT 2.4.0.2 HISTORY / DRIVE ONLY)**: exact 534-file SHA256 b40c9b17b8ac42806b857bb92120e2ebc36148498ff28a6c046d72890d7406f2, [Drive original](https://drive.google.com/file/d/1hVtQ1Bw-lop9yAxo-yh2UFRT5GtYca0l/view). Owner storage policy removed the third Box GitHub ZIP and both WoT2402 Box live-channel rows after independent Drive SHA and Git blob verification. Historic client has no longer a current GitHub Box install route.
- Box previous Creator compatibility: 2402-02-R34-R2F9-FINAL_LOCK-R6 / b40c9b17b8ac42806b857bb92120e2ebc36148498ff28a6c046d72890d7406f2 (HISTORY / legacy WoT2402).
- MoE WoT 2.4.1.0: 1.3.1 / e003fbeaf1b015ae03fae521878a3ddf8a0e26dbb3b0c247fce3cfe1a6f34d2f
- MoE **1.3.0 / WoT 2.4.0.2 (DRIVE HISTORY ONLY)**: exact SHA `5d6bcfc871fdec58f8c8195eaecb0b9351a980ea917f3c054c0de66ebb134e19`, [original archive](https://drive.google.com/file/d/1Js4yxjtZYLxXCOB2uDdlpDJxGhFWqhNC/view); current channel no longer advertises an obsolete WoT generation.
- Language: 1.1.3 / 592a0822cd3547f09772bb16ea70ddb2cc21da381c3a548ed6eae624e67afcc5 (WoT 2.4.1.0, R13 user Runtime PASS)
- Box CURRENT 1.2.1 and Drive-only old rollback 1.2.0 both target WoT 2.4.1.0. Box1.1.0/WoT2.4.0.2 is Drive historical only; MoE previous 1.3.0 may still target WoT2.4.0.2; Language current targets WoT2.4.1.0.
- Box 1.2.1 original engineering source: T03 Aslain #05 (provenance only; not an install prerequisite); 1.2.0 rollback was sourced at #03; previous Box 1.1.0 original manufacturing provenance #01, compatibility #06
- XVM: 13.1.0.0098 for current Box 1.2.1; old 13.1.0.0093 is WoT2402 legacy only

[Manager Creator 2.1.7 manifest](manager/NAJXBox_Manager_Creator_2.1.7_RELEASE_MANIFEST.json). Windows self-tests, live NA thresholds and live XVM checks passed. Real-client rollback untested. Previous 2.1.6 archived. Gitee excludes Creator.

**Current BOX 1.2.1 published and downloadable:** original approved T03 SHA256 `ce38abf70ca43b443810a375d067367622b5cac96263511cef63c0b9186be36f`, 533 members, exact 530/533 member SHA identical to earlier 1.2.0, only one XVM WOTMOD and two Loading XCs changed. New `channel.json` has 1.2.1 standalone (Aslain ANY) and Creator compatibility provenance rows and complete 533-file hashes. GitHub binary publishing Run [39449616658](https://github.com/modanbo/CNBOX-Updates/actions/runs/39449616658) SUCCESS; public blob SHA1 `d8895dee71eb7a357107751cd5b8bc95b2426405` matches exact original T03 Git object; Drive new FINAL exact SHA, former BOX1.2.0 original Drive copy preserved as rollback, old GitHub binary removed. No new T03 game Runtime claimed. Gitee backup separate deferred.

- **Historical-only** Aslain 2.4.1.0 #06 / Choice36 engineering selection check (2026-10-19): A delta review was done as independent compatibility reference, **not a BOX installation prerequisite or lock blocker**. New BOX1.2.1 is already exact published T03; its own new game Runtime was not run and is owner-declared NOT_REQUIRED_FOR_LOCK. The #06 installer archive is a separate Aslain tool reference, not an installed BOX dependency. Evidence: https://github.com/modanbo/NA-BOX/blob/main/03_EVIDENCE/ASLAIN2410_06/ASLAIN2410_06_CHOICE36_LOW_RISK_AUDIT_REVIEWS_20261019.json .
