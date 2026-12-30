# SEBI_PHASE1_LAB: Final Audit Report

Version 1.0 | Dec 30, 2026 | Lab version 1.2 | Independent practice tool, not affiliated with SEBI

## 1. Result in short

- **No answer key was found wrong.** All 926 questions were read again. 49 questions got clearer wording, reasons or explanations. No key letter changed.
- **Scoring was right in every run.** No reviewer found a wrong score.
- **The storage part had serious faults.** A full browser storage, damaged data or two open tabs could lose results. They were fixed, and the fixes were reviewed again in four more rounds.
- **Your NABARD files were never received.** The lab was tested with stand-in NABARD keys in the same browser. They stayed byte for byte the same. Your real NABARD lab was not tested.
- **Not all is proven.** Section 7 lists what is still open. Section 8 lists what was not tested.

- **Final check with one tab:** a reviewer ran 45 random study sessions with 122 browser restarts. No result, answer, lesson, note or bookmark was lost. After that I changed four small places in the program and ran 40 more sessions of the same kind with 80 restarts, with 0 differences.

## 2. Who checked what

All reviewers were AI models from one maker, each started separately. They did not build the lab. They can share the same blind spots. No person has checked the lab yet.

| Round | Reviewers | Looked at |
|---|---|---|
| 1 | 10 | The delivered version 1.1: seven subject reviewers, one for structure and scoring, one for functions, one for storage and phone |
| 2 | 4 | All corrections of round 1: two for texts, one for scoring and retests, one for storage and phone |
| 3 | 2 | Corrections of round 2 |
| 4 | 1 | Storage corrections of round 3, with a short check of all tests |
| 5 | 1 (the reviewer of round 4) | Corrections of round 4, and ordinary use with one tab |

## 3. What was run

### Questions, code and SQL (round 1)

| Area | Run or computed | Result |
|---|---|---|
| Programming (C, C++, Java, Prolog) | 333 programs compiled; 135 question programs run | 135 of 135 agree with the key |
| Database, SQL, Data Warehousing | 265 statements in PostgreSQL 16.16, 257 in MySQL 8.0.46, 256 in SQLite 3.55.0 | All agree |
| Python, R, Algorithms, Shell | 186 scripts, 45 more answers computed | All agree |
| Networking, Security | Every numeric key computed, 4 programs run, 25 web calls | All agree |
| Quantitative Aptitude | 100 of 100 answers computed again | All agree |
| Reasoning | 12 puzzle sets solved by a second solver; 6 syllogisms and 6 inequalities tried case by case | One solution each, all agree |
| English | 98 questions read; sentence order and evidence lines checked by script | No wrong key; one item had a second answer and was rewritten |
| General Awareness | 98 questions read, 45 web calls | No wrong key; 29 keys judged from knowledge only |

Definition items cannot be proved by a run. They were read and reasoned.

### Corrected texts (round 2)

Two new reviewers solved the 49 corrected questions without the key. All 49 answers matched. They found 10 small points in the corrections. These were fixed and checked again in round 3.

### Scoring, mocks, retests, timers

| Round | Scored attempts | Retests | Differences |
|---|---|---|---|
| 1 | 648 | 281, and 346 checks of other retests | 0 |
| 2 | 608 | 656 | 0 in the lab (1 from rounding in the test script) |
| 3 | 386 | 283 | 0 in the lab (1 from rounding in the test script) |
| 4 | 37 | 79 | 0 |

- All 37 tests were scored in each round. Exact cut-off values, changed marks, no cut-offs, section cut-offs and zero penalty were included.
- Full mocks were also taken by real clicks, with the change from Paper 1 to Paper 2.
- Timers: end of time in both papers, during a reload, with the submit window open, with the tab closed for hours, and after midnight.
- All retest types were run from topic tests, sectional tests, mocks and other retests.

### Storage, tabs, backup, offline, phone

| Check | Runs | Result on the last build that had this check |
|---|---|---|
| Damaged or hostile backups with Replace | 616 files on the final program files | 602 were accepted after cleaning and 14 refused. No page broke, no script ran |
| The same files with "Add missing results" | All 616 in round 2, 163 in round 4 | No page broke, no script ran |
| Random actions in 1 to 3 tabs, simulated | 6,000 sequences on the final program files | 0 differences |
| Stand-in NABARD keys | 19 keys, 15 scenarios, 158 hostile restores | Byte for byte the same |
| Network requests | 7,197 page and file loads | All local. None to the internet |
| Phone sizes, upright and sideways | 8 sizes, 3 text sizes | No sideways scroll; last option and palette can be used |
| Accessibility scan (axe, WCAG A and AA) | 228 page views in round 4, light and dark | 0 faults |

### My own tests on the final ZIP

The ZIP was extracted to a new folder. 215 checks ran on that copy with the network off: 60 for the lab, 62 for retests, 93 for the faults of this audit. All 215 passed. After the storage tests above, only one line of text in README.html was added.

## 4. Faults found and fixed

Numbers are the reviewers' own counts. The same cause can appear in more than one round.

| Round | Critical | Major | Minor |
|---|---|---|---|
| 1, questions and lessons | 0 | 12 | 43 |
| 1, structure and functions | 0 | 5 | 20 |
| 1, storage and phone | 3 | 6 | 6 |
| 2, texts | 0 | 0 | 10 |
| 2, functions | 0 | 1 | 5 |
| 2, storage | 2 | 4 | 7 |
| 3, texts and functions | 0 | 0 | 4 |
| 3, storage | 3 | 4 | 5 |
| 4, storage | 0 | 4 | 3 |
| 5, storage | 0 | 1 | 2 |

**Some of these faults came from my own fixes.** Two of the three critical faults of round 3 were new in the version made after round 2. This is why the storage part was reviewed five times.

### The most important ones

| Fault | Needed | Now |
|---|---|---|
| Submit crashed, or the result was lost | Full browser storage | The result is kept, a red note stays, and the lab saves it when there is room |
| Restore replaced only a part of the data | Little free storage | All or nothing |
| "Open in another tab" after every reload in a test | Ordinary use | Gone |
| A fresh test took other topics without saying so | Ordinary use | The lab says how many are on the same topics and lets you choose |
| Questions with shown answers came back as "unused" | Ordinary use | They count as used |
| Retests on days 1, 2 and 3 used up the day 7 suggestion | Ordinary use | Day 7 stays |
| A second tab took over a closed test and ran its clock | Two tabs | It waits for "Continue here" |
| Results, lessons or notes lost or counted twice | Two tabs, with full or damaged storage or saves at the same moment | Tabs join their changes. Each result counts once |
| A backup file made by someone else could run code and change NABARD data | Restoring a hostile file | Every value is checked and rebuilt. Code cannot run |
| Damaged saved data gave a blank page | Damaged storage | The lab starts, says so, and lets you download the damaged data |
| No room for the question on a phone held sideways | Phone | At least half of the height is free |
| Wrong "cleared" message | A settings file without cut-offs or with section cut-offs | The text follows the settings |

### Questions corrected

- **EN:** 0011, 0045, 0046, 0059, 0068, 0071, 0080, 0091, 0096
- **GA:** 0004, 0009, 0014, 0015, 0021, 0059, 0061
- **QA:** 0007, 0012, 0019, 0053, 0055, 0058, 0088, 0093
- **RE:** 0047, 0048, 0060, 0067, 0086, 0096
- **PRG:** 0016, 0047, 0108, 0110, 0118
- **DB and SQL:** DB-0018, SQL-0006, SQL-0013, SQL-0040
- **DAL and ALG:** DAL-0033, ALG-0017, ALG-0019
- **NET and SEC:** NET-0029, NET-0042, NET-0047, SEC-0004, SEC-0010, SEC-0026, SEC-0048

Lesson parts were corrected in most subjects. Most were rules that needed a limit, or tables that were missing.

## 5. Syllabus coverage

- All 128 subtopics (86 for the IT paper, 42 for Paper 1) have a lesson and at least 3 questions.
- Weights, marks, times and cut-offs agree with the SEBI papers of the 2025 cycle. These were read through a web reading tool, not from the PDF files.
- Coverage is thin in some places. See section 7.

## 6. NABARD

- No NABARD file was received, opened or changed.
- The lab uses only three storage names: `sebiA_it_p1_state`, `sebiA_it_p1_attempts`, `sebiA_it_p1_active`. The code has no command that lists or clears the storage of other tools.
- The stand-in NABARD data stayed the same through tests, retests, restore, delete, full storage and browser restarts.
- All tools opened as files in one browser can share one storage space. If your NABARD lab fills it, this lab shows a red note.

## 7. Open points

### Exam facts

1. SEBI has not published the 2026-27 pattern. The mocks follow the 2025 cycle and are **provisional**. The full advertisement is due on Jan 29, 2027. That date can change.
2. The 50 questions in Paper 2 are your approved working value. SEBI has not confirmed it.
3. It is not confirmed whether you can return to Paper 1 after its time ends. The lab does not allow it.

### Questions

4. 95 questions are "Checked", not "Verified". They have no source or proof. No mock uses them.
5. 29 General Awareness keys were judged from knowledge in this audit. Their sources from earlier sessions are in the bank, but were not opened again.
6. Not confirmed in this audit: CRR and SLR for December 2026, the start date of the Mutual Funds Regulations, the deposit insurance report, the present status of the Calcutta Stock Exchange, and whether the Securities Markets Code passed after Oct 26, 2026. The CERT-In rule of 180 days was not opened. The IT Resilience Index was read only in a republished copy.
7. Many General Awareness and cyber facts can change. Each has a recheck date. The first is Jan 7, 2027.
8. No practice question outside mocks: Cloze test, Mensuration, Linear seating, Syllogism, Blood relations, Direction, Coding and decoding, Data sufficiency.
9. In no mock: Ranking, Critical reasoning, Concurrency control, Inner join, Charts, Tree and graph traversals, Dynamic programming, Data transformation, Shell variables.
10. 12 subtopics have only one practice question. Critical reasoning has 3 questions, none Verified. ER model has 5, one Verified.
11. The target times of a Paper 2 mock add up to about 46 minutes. The paper has 40. The targets are my estimates.
12. The reserve holds 110 questions. After a few fresh tests it runs out. The lab says so.

### Program

13. **Use one tab.** If the same lesson, bookmark or note is changed in two tabs before either is saved, only one change stays. If the same question is wrong in two tabs while both results are unsaved, the weak list counts it once.
14. A result saved within a few milliseconds of "Delete my progress" in another tab can be deleted with the rest.
15. After a sudden end of the browser, the lab can say "open in another tab" if you open it again within about 8 seconds. Press "Continue here". No answer is lost.
16. A computer sleep of less than 2 minutes counts as test time.
17. If the browser storage is full, new progress cannot be saved until there is room. The red note asks you to download a backup.
18. **The last four small changes were not seen by an outside reviewer.** They came after round 5. I tested them with new checks and with the reviewer's own scripts on the same program files.
19. If a tab of version 1.0 or 1.1 is still open beside the new version, close it. The two versions do not know each other's data fields.

## 8. Not tested

- Firefox, Safari, Edge itself, Windows and Mac. All browser tests used Chromium on Linux without a visible window.
- Real phones, the text size setting of a phone, browser zoom, screen readers.
- A real browser crash, a real computer sleep, and tabs that the browser itself slows down.
- The browser's own switch to block site data. Blocked storage was only simulated.
- Oracle and SQL Server. Their facts come from manuals or general knowledge.
- Your real NABARD lab next to this one.
- Real exam difficulty. The levels and target times are estimates.

## 9. Files

| File | Version |
|---|---|
| `SEBI_PHASE1_LAB_FINAL.zip` | 1.2, SHA-256 `540e13ad71db5b749ae03af7b98a8886f7e4511191328fd054911c855d59beb2` |
| `SEBI_MASTER_QUESTION_BANK.json` | 1.1.0 |
| `SEBI_TESTS.json` | 1.1.0, same questions in every test as before |
| `SEBI_ANSWER_BOOK.md` | 1.1 |

This report replaces no earlier report. `SEBI_AUDIT_REPORT.md` still describes how the bank was built.
