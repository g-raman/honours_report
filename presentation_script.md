# Improving Umple: Presentation Script

**Presenters:** Raman Gupta, Aryan Gupta, Simon Tougas-Fryzuk
**Deck:** `presentation.html` (open it in a browser; press F for fullscreen, N for speaker notes)
**Time limit:** 13 minutes for the presentation, then 2 minutes for questions. This script plans **11:40**, which leaves a 1:20 buffer before the 13:00 mark.

> **About the demo steps.** Every step marked **[Placeholder]** is a suggested way to demo that pull request, based on its write-up in this repo. Adjust them to match how you actually plan to show each change. The timings stay the same.
>
> Presenter order follows the list we agreed on: **Raman, then Simon, then Aryan**. The demos are done live by screen sharing, ideally on one shared computer, switching straight from one presenter to the next.

## Timing overview

| # | Segment | Slide on screen | Time | Duration | Running total |
|---|---|---|---|---|---|
| 1 | Title and welcome | Slide 1: Improving Umple | 0:00–0:15 | 0:15 | 0:15 |
| 2 | Umple intro | Slide 2: What is Umple | 0:15–0:45 | 0:30 | 0:45 |
| 3 | Live demos: Raman (#2581, #2596, #2601) | Slide 3: Raman, Live demo | 0:45–4:45 | 4:00 | 4:45 |
| 4 | Live demos: Simon (#2547, #2608) | Slide 4: Simon, Live demo | 4:45–7:45 | 3:00 | 7:45 |
| 5 | Live demos: Aryan (#2583, #2560) | Slide 5: Aryan, Live demo | 7:45–10:35 | 2:50 | 10:35 |
| 6 | Our pull requests (work log, live) | Slide 6: Our pull requests | 10:35–11:00 | 0:25 | 11:00 |
| 7 | Next steps | Slide 7: What we would do next | 11:00–11:30 | 0:30 | 11:30 |
| 8 | Closing | Slide 8: Questions? | 11:30–11:40 | 0:10 | 11:40 |
| 9 | Questions | Slide 8: Questions? | 11:40–13:40 | 2:00 | 13:40 |

If a demo runs long, take the time from the work log, then shorten next steps to the new UmpleOnline theme. Aim to be on the Questions? slide by 13:00 at the latest.

---

## 1. Title and welcome: 0:00–0:15 (0:15)

**Slide 1:** Improving Umple, with the three names.

**Speaker (suggested: Raman):**
> "Hi everyone, we're Raman Gupta, Aryan Gupta and Simon Tougas-Fryzuk. Our honours project this term was Improving Umple: we contributed fixes and new features to Umple and its online editor, UmpleOnline."

---

## 2. Umple intro: 0:15–0:45 (0:30)

**Slide 2:** Umple intro.

**Speaker (suggested: same person as the welcome):**
> "Umple is an environment and compiler that makes software engineering simpler. You can draw a model or write it as text, and Umple generates the code. Umple now also lets AI convert requirements into models, and that work is progressing to make it more comprehensive. Next, we'll each demo a few of our improvements to Umple and UmpleOnline, live."

*Go to slide 3 and switch the shared screen to the browser.*

---

## 3. Raman: live demos, 0:45–4:45 (4:00)

<details>
<summary>Issue summaries for Raman</summary>

- [Issue #2026](https://github.com/umple/umple/issues/2026) · [PR #2581](https://github.com/umple/umple/pull/2581) · Ticket looked like two separate links. I added a junction and a dashed line to show that the ticket describes the relationship between a holder and a performance.
- [Issue #2588](https://github.com/umple/umple/issues/2588) · [PR #2596](https://github.com/umple/umple/pull/2596) · The editor couldn’t tell which class a junction represented. I made it select Enrollment and hide the junction when all participants are filtered out.
- [Issue #2212](https://github.com/umple/umple/issues/2212) · [PR #2601](https://github.com/umple/umple/pull/2601) · A unicycle inherits a collection of wheels, but the generator called missing singular methods. I fixed the Java so replacing a wheel also detaches the old one.

**Other contributions for Q&A**

- [Issue #2257](https://github.com/umple/umple/issues/2257) · [PR #155](https://github.com/umple/umpleonline/pull/155) · “In UmpleOnline V2, clicking a relationship could select an entire class. I changed the editor to highlight just the statement that defines the relationship.”
- [Issue #5](https://github.com/umple/umpleonline/issues/5) · [PR #144](https://github.com/umple/umpleonline/pull/144) · “I worked on reopening older projects in UmpleOnline V2. My importer brings back the tabs and diagram layout together, and shared links open the requested model.”

</details>

**Before presenting**

Open the following tabs in order. Zoom in until the labels are easy to read and both the editor and diagram fit. Keep slide 3 open in the deck.

1. [Original Ticket diagram](raman/2581/before.png)
2. [Ticket in classic UmpleOnline](https://try.umple.org/umpleonline/umple.php?diagramtype=GvClass&text=class%20Performance%20%7B%0A%20%20date%3B%0A%20%20title%3B%0A%7D%0Aclass%20TicketHolder%20%7B%0A%20%20name%3B%0A%7D%0AassociationClass%20Ticket%20%7B%0A%20%20*%20Performance%3B%0A%20%20*%20TicketHolder%3B%0A%20%20seatNumber%3B%0A%7D)
3. [Enrollment in classic UmpleOnline](https://try.umple.org/umpleonline/umple.php?diagramtype=GvClass&text=class%20Student%20%7B%7D%0Aclass%20Course%20%7B%7D%0Aclass%20Extra%20%7B%7D%0A%0AassociationClass%20Enrollment%20%7B%0A%20%20*%20Student%3B%0A%20%20*%20Course%3B%0A%7D)
4. [Filtered Enrollment](https://try.umple.org/umpleonline/umple.php?diagramtype=GvClass&text=class%20Student%20%7B%7D%0Aclass%20Course%20%7B%7D%0Aclass%20Extra%20%7B%20*%20-%3E%201%20Enrollment%3B%20%7D%0A%0AassociationClass%20Enrollment%20%7B%0A%20%20*%20Student%3B%0A%20%20*%20Course%3B%0A%7D%0Afilter%20%7B%20include%20Enrollment%2C%20Extra%3B%20%7D) as a backup.
5. [Unicycle wheel replacement in classic UmpleOnline](https://try.umple.org/umpleonline/umple.php?diagramtype=GvClass&text=class%20Vehicle%20%7B%7D%0Aclass%20Wheel%20%7B%7D%0Aclass%20Bicycle%20%7B%20isA%20Vehicle%3B%20%7D%0Aclass%20Unicycle%20%7B%20isA%20Vehicle%3B%20%7D%0Aassociation%20%7B%200..1%20Vehicle%20--%200..*%20Wheel%3B%20%7D%0Aassociation%20%7B%200..1%20Bicycle%20vehicle%20--%200..2%20Wheel%3B%20%7D%0Aassociation%20%7B%200..1%20Unicycle%20vehicle%20--%200..1%20Wheel%3B%20%7D%0A%0Aclass%20Demo%20%7B%0A%20%20public%20static%20void%20main%28String%5B%5D%20args%29%20%7B%0A%20%20%20%20Unicycle%20bike%20%3D%20new%20Unicycle%28%29%3B%0A%20%20%20%20Wheel%20first%20%3D%20new%20Wheel%28%29%3B%0A%20%20%20%20Wheel%20spare%20%3D%20new%20Wheel%28%29%3B%0A%20%20%20%20first.setVehicle_Unicycle%28bike%29%3B%0A%20%20%20%20spare.setVehicle_Unicycle%28bike%29%3B%0A%20%20%20%20System.out.print%28%22Wheel%20count%3A%20%22%29%3B%20System.out.println%28bike.numberOfWheels%28%29%29%3B%0A%20%20%20%20System.out.print%28%22Old%20wheel%20detached%3A%20%22%29%3B%20System.out.println%28%28first.getVehicle%28%29%20%3D%3D%20null%29%29%3B%0A%20%20%20%20System.out.print%28%22Spare%20attached%3A%20%22%29%3B%20System.out.println%28%28spare.getVehicle%28%29%20%3D%3D%20bike%29%29%3B%0A%20%20%7D%0A%7D). Wait for the diagram to load. Under **Generate**, select **Java Code** and click **Execute It** once to check the output. Keep the [setter comparison](raman/2601/setter.png) ready if the service is slow.

**Last setup step:** Copy `filter { include Enrollment, Extra; }` to the clipboard.

### 0:45–0:55 · Slide 3

> “I worked on how you read a relationship in a diagram, how you edit it, and how Umple turns it into Java. Let’s start with a concert ticket.”

### 0:55–2:15 · Show the relationship (#2581)

**0:55 · Intro**

> “My first issue was how Umple drew association classes. I changed the diagram to show when a relationship has data of its own.”

**1:05** Open the original diagram and point to `seatNumber` in Ticket.

> “I’ve got seat 12 tonight. Someone else could have that seat tomorrow. So the seat number belongs on the ticket for this particular performance.”

**1:20** Trace the two solid lines in the original. Switch to the live Ticket tab. Point to `associationClass Ticket` in the editor, then follow the dashed line from Ticket to the dot.

> “The old drawing made these look like two independent links. In the model, Ticket is an association class. That means the relationship itself carries data. I changed the parser to identify the participants, then changed how Graphviz draws them.”

**1:50** Trace the solid path from TicketHolder through the dot to Performance. Pause at each star.

> “One person can attend several performances, and each performance can have many ticket holders. That’s what the stars at the ends tell us. The dashed line shows where the seat number fits in. Now, what should happen if I click that dot?”

If the model fails to load, use the [updated diagram](raman/2581/after.png).

### 2:15–3:35 · Edit and filter the relationship (#2596)

**2:15 · Intro**

> “Once I added that dot, I had to make it work in the editor. I fixed what happens when you click it or filter out the classes it connects.”

**2:27** Open Enrollment. Point to Student, Course, the dot and the disconnected Extra class.

> “Imagine Extra is a lab kit. If I give it to the student, how do I know which course it’s for? I need to link it to their enrollment.”

**2:40** Right-click the **Extra** class name, choose **Add Association**, then click the **small dot** between Student and Course. Pause while the diagram redraws. Point to `* -> 1 Enrollment;` inside Extra.

> “The dot only exists in the drawing. I changed the editor to look up the class behind it. You can see the new line here in Extra. It points to Enrollment.”

**3:05** On a new line after the final closing brace, paste `filter { include Enrollment, Extra; }`. If the click missed or time is short, switch directly to the filtered tab.

> “Now I’ll hide Student and Course. Watch the middle of the diagram. The junction and dashed line disappear because both participants are hidden. The link I just added stays visible because Extra and Enrollment are still here.”

Offline fallback: [filtered diagram](raman/2596/filtered.png).

### 3:35–4:35 · Replace a wheel on a unicycle (#2601)

**3:35 · Intro** Open the Unicycle tab.

> “My last fix was in the Java generator. Limiting a vehicle to one wheel produced Java that wouldn’t compile.”

**3:44** Point to `0..* Wheel` on Vehicle and `0..1 Wheel` on Unicycle.

> “A unicycle can have at most one wheel. What happens if I give it a spare?”

**3:50** Point to the two `setVehicle_Unicycle` calls. Click **Execute It** with **Java Code** selected.

> “I attach the first wheel, then the spare. The unicycle still stores wheels in a collection it inherits from Vehicle. I fixed the generator to use that collection’s methods and detach the old wheel.”

**4:10** Read the three lines under **Execution Output**.

```text
Wheel count: 1
Old wheel detached: true
Spare attached: true
```

> “We still have one wheel. But that count alone can’t tell us which one. The old wheel no longer points to the unicycle, and the spare does. That’s why I tested both ends of the relationship.”

If execution stalls, show the [generated Java comparison](raman/2601/setter.png). Point to `existing.setVehicle(null)` detaching the old wheel, then `setVehicle(aNewVehicle)` connecting the spare.

### 4:35–4:45 · Hand off to Simon

Return to the deck and advance to slide 4.

> “That’s how the relationship works in the generated Java. Simon will show you how to get your work back if you save the wrong change.”

---

## 4. Simon: live demos, 4:45–7:45 (3:00)

<details>
<summary>Issue summaries for Simon</summary>

- [Issue #1923](https://github.com/umple/umple/issues/1923) · [PR #2547](https://github.com/umple/umple/pull/2547) · Saving a mistake could overwrite the only server copy. I added version history so users can preview an earlier model, restore it and undo the restore.
- [Issue #2605](https://github.com/umple/umple/issues/2605) · [PR #2608](https://github.com/umple/umple/pull/2608) · Deleting Card also broke classes that inherited from CardSet. I changed deletion to match complete names so those subclasses keep their parent.

**Other contributions for Q&A**

- [Issue #2549](https://github.com/umple/umple/issues/2549) · [PR #2551](https://github.com/umple/umple/pull/2551) · A bare filename could send several users’ builds to one folder. I made the compiler reject that input and give clients a fresh directory when they omit the filename.
- [Issue #2218](https://github.com/umple/umple/issues/2218) · [PR #2530](https://github.com/umple/umple/pull/2530) · Five manual links led to missing pages. I updated six compiler messages to point to a working placeholder while the documentation was being written.
- [Issue #2356](https://github.com/umple/umple/issues/2356) · [PR #2610](https://github.com/umple/umple/pull/2610) · One 7,817-line file handled most editor actions. I split it into 22 feature files, preserved line history and added a test for script load order.

</details>

**Slide 4:** Live demo, Simon.

**Before presenting:** Open the [#2547 demo model](https://try.umple.org/umpleonline/umple.php?diagramtype=GvClass&text=class%20Student%20%7B%0A%20%20name%3B%0A%20%20Integer%20studentNumber%3B%0A%20%20%2A%20--%20%2A%20Course%3B%0A%7D%0A%0Aclass%20Course%20%7B%0A%20%20title%3B%0A%20%20Integer%20credits%3B%0A%7D%0A%0Aclass%20Professor%20%7B%0A%20%20name%3B%0A%20%20office%3B%0A%20%201%20--%20%2A%20Course%3B%0A%7D%0A) in its own tab and don’t reload it, because reloading a `text=` link starts a new model. The server backs up the model as it was first loaded, with Professor, and that backup appears as Version 0. For a fuller list, make five small edits at least two minutes before presenting, then one more, so an automatic backup also appears. Open the [old deletion result](simon/2608/before.png) and a fresh [OhHellWhist example](https://try.umple.org/umpleonline/umple.php?example=OhHellWhist&diagramtype=GvClass) in separate tabs. Keep Aryan’s examples open separately.

### 4:45–6:35 · Restore an earlier version (#2547)

> **Pacing.** This segment is dense. Talk while you click, and skip the line marked *(optional)* if you’re behind. The technical notes below cover the rest for questions.

**4:45 · Intro**

> “My main feature is version history for UmpleOnline. Before it, the server kept just one copy of each model, so one bad save, or another browser tab saving over your work, lost it for good. Now the server keeps a history you can preview, restore and undo.”

**5:05** Switch to the demo model. Delete the Professor class and wait a moment for it to save.

> “While that saves, here’s what happens on the server. The editor saves about a second and a half after I stop typing. Each save that really changes the text, and each tab rename or deletion, goes through one PHP class, VersionHistory, and gets the next version number. That number is kept in the name of a marker file next to the model.”

**5:30** Open **Save & Load → Restore Earlier Version**. Point to the version numbers and times in the list.

> “Not every version becomes a backup, or we’d fill the disk. A backup is a full copy of the model’s files, and the server makes one only after at least five changes and at least two minutes since the last backup. Both must hold, and a change means a saved edit, not a keystroke. It also backs up before the first change, before any restore, and before an out-of-date tab overwrites newer work.”

*(optional)*

> “Older backups thin out over time, on the schedule from the issue: everything from the last half hour, then one per five minutes up to two hours, and so on down to one per month, with a cap of 500. Files that haven’t changed are hard links, so they take no extra space.”

**6:00** Select the backup containing Professor ([screenshot](simon/2547/dialog.png)). Compare its preview with the current source, click **Restore this version**, then point to [Undo restore](simon/2547/restored.png).

> “I can check that Professor is in this version before I restore it. The restore is recorded as a new version, and the server backs up what I had just before. That backup is what Undo restore brings back, so even restoring the wrong version can’t lose work.”

**6:20** If time allows, show the [prompt in an older tab](simon/2547/conflict.png).

> “Each tab remembers the version it loaded. When I come back to a tab, it asks the server for the current version, and if another tab saved since, it offers to load it. If an old tab saves anyway, the server backs up the newer work first.”

<details>
<summary>Technical details for #2547 (for Q&A)</summary>

- **Size.** 28 files and about 3,400 added lines. The server side is `version_history.php` (the `VersionHistory` class) and `version_control.php`, a small JSON endpoint. The browser side is `umple_version_history.js`. Saves reach it through `compiler.php`, and tab renames and deletions through `tab_control.php`.
- **Storage.** Each model directory gets a `versionHistory/` folder:
  - `currentVersion00022-2026-10-04-09-48-03` is an empty marker file. Its name holds the latest version number and when it was saved (UTC).
  - Each `backup00017-…/` folder holds the model’s `.ump` files, its `tab_index` and a `backupinfo.json` that records why the backup was made.
  - The history is deleted along with the model, which the privacy page now says.
- **What counts as a change.** The editor saves 1.5 seconds after typing stops (`Action.waiting_time = 1500`). A save gets a new version only if the model text is different. Whitespace at the end is ignored, and the diagram layout saved right after an edit counts as part of that edit. So “five changes” means five saved edits, not five characters or keystrokes. Renaming or deleting a tab is also a change.
- **When a backup is made.**
  - *Automatic:* at least 5 versions (`MIN_CHANGES_BETWEEN_BACKUPS`) **and** at least 120 seconds (`MIN_SECONDS_BETWEEN_BACKUPS`) since the latest backup. Both conditions must hold. The PR description says “whichever comes first”, but the code and the user manual require both.
  - *Initial:* just before the model’s first change, so the model as first loaded can always be restored.
  - *Before a restore:* this backup is what **Undo restore** brings back.
  - *Conflict:* before a tab that was showing an older version overwrites a newer one, or when the user chooses **Keep this tab’s version**.
  - No backup is made if the model is empty or identical to the latest backup.
- **Thinning.** These rules come from the issue. Every backup less than 30 minutes old is kept. After that, only the newest backup is kept in each 5-minute period up to 2 hours old, each 10 minutes up to 12 hours, each half hour up to 2 days, each UTC day up to 30 days, and each month after that. The newest backup is always kept, and there are never more than 500 (`MAX_BACKUPS`).
- **Space and safety.**
  - Files that are identical to those in the previous backup are hard links, so unchanged tabs take no extra space.
  - Each backup is written to a `.incomplete-` folder and renamed when complete, so a crash never leaves half a backup.
  - Every change holds the model’s `.lockfile` (`flock`), the same lock that `compiler.php` and `tab_control.php` use, so two tabs can’t write at once.
- **Detecting another tab.**
  - The page records the version it loaded, and every save sends it as `baseVersion`.
  - Responses carry `X-Umple-Version` and `X-Umple-Version-Changed`, plus `X-Umple-Version-Replaced` if the save overwrote newer work.
  - When a tab regains focus or becomes visible, it asks `version_control.php?status=1` for the current version, and it shows the prompt if that version is newer.
- **Restoring.**
  - A model with one tab is restored through the editor, so **Undo** in the Tools menu works and collaborators see the change.
  - A model with several tabs is restored on the server, and the page then reloads. The “Restored version” message survives the reload in `sessionStorage`.
  - Read-only pages don’t offer the feature. Collaboration sessions skip the newer-version prompt, because collaborators already share the same text.
- **Tests and docs.** 32 PHP unit tests cover the `VersionHistory` class, using a replaceable clock so the tests can control time. 13 HTTP tests cover `version_control.php`, and 13 browser tests cover the menu, preview, restore, undo and the prompts between two tabs. The user manual and privacy page were updated.
- **Next step.** Porting it to the new UmpleOnline is UmpleOnline #145.

</details>

### 6:35–7:35 · Delete Card and keep CardSet (#2608)

**6:35 · Intro** Show the [old result](simon/2608/before.png) and point to `et;` in the source.

> “My second fix was about what happens when you delete a class. Deleting Card also broke two classes that inherited from CardSet. I changed the editor to match the full class name.”

**6:50** Switch to OhHellWhist. Point to the two lines connecting Trick and NotDealtCardSet to CardSet.

> “Watch these two lines. Both classes inherit from CardSet. What should happen to them when I delete Card?”

**7:05** Right-click **Card**, choose **Delete Class** and let the diagram redraw. Point to both `isA CardSet;` statements.

> “Both lines are still there. Before the fix, the editor removed part of that inheritance statement and left just these two letters, ‘et’. Umple treated them as a new attribute. My regression test repeats this deletion through the same menu.”

Offline fallback: compare the [original](simon/2608/before.png) and [corrected](simon/2608/after.png) diagrams.

<details>
<summary>Technical details for #2608 (for Q&A)</summary>

- The bug was in `Action.deleteClass`, then in `umple_action.js` and now in `scripts/graphviz/umple_action_gv_class_menu.js` after #2610. It edits the model text with regular expressions.
- `isA\s+Card` also matched the start of `isA CardSet;`. The code then deleted one extra character after the match, meant to be the `;`. Together, that removed `isA CardS` and left `et;`. The pattern is now `isA\s+Card\s*;`, and the extra character is no longer removed.
- The two association patterns now require a word boundary (`\b`) before the class name, so deleting Card no longer removes associations to `PlayingCard` or with the role name `topCard`.
- The regression page `testsuite/javascript/delete_class_menu.html` clicks the real right-click menu in four cases:
  - sibling `isA CardSet;` statements are kept
  - `isA Card;` is removed when Card has no parent
  - subclasses are linked to the deleted class’s parent
  - associations to longer names are kept

</details>

### 7:35–7:45 · Hand off to Aryan

Return to slide 5.

> “That’s what happens when I’m allowed to edit the model. Aryan will show you what that menu looks like in read-only mode.”

---

## 5. Aryan: live demos, 7:45–10:35 (2:50)

<details>
<summary>Issue summaries for Aryan</summary>

- [Issue #2216](https://github.com/umple/umple/issues/2216) · [PR #2583](https://github.com/umple/umple/pull/2583) · Read-only diagrams still let users edit and drag classes. I disabled those actions while keeping the options to focus on a class or hide it.
- [Issue #1042](https://github.com/umple/umple/issues/1042) · [PR #2560](https://github.com/umple/umple/pull/2560) · Class diagrams omitted enumeration values. I added a box for each enumeration and included its owner in the identifier so classes can reuse the same name.

**Other contributions for Q&A**

- [Issue #1650](https://github.com/umple/umple/issues/1650) · [PR #2582](https://github.com/umple/umple/pull/2582) · Search engines could index temporary model links. I added noindex to those pages while keeping examples and saved bookmarks eligible for indexing.
- [Issue #2218](https://github.com/umple/umple/issues/2218) · [PR #2562](https://github.com/umple/umple/pull/2562) · W7002 linked to a placeholder. I wrote two runnable examples showing why a remote Supplier needs access to Product and how making Product distributable clears the warning.
- [Issue #2540](https://github.com/umple/umple/issues/2540) · [PR #2550](https://github.com/umple/umple/pull/2550) · The manual left out two ways to import models. I documented the three built-in pattern libraries and showed how to load a remote .ump file over HTTPS.
- [Issue #2531](https://github.com/umple/umple/issues/2531) · [PR #2559](https://github.com/umple/umple/pull/2559) · PHP still ran inside commented-out menus and logged three missing-file warnings per visit. I removed the obsolete code and kept the visible menu intact.

</details>

**Slide 5:** Live demo, Aryan.

**Speaker: Aryan.** Start with a short summary while the slide is still up (about 0:20):
> "My changes make UmpleOnline's diagrams safer to share and more complete. Read-only diagrams no longer offer editing menus, and enumerations now appear on class diagrams. Let me show you."

Then take about 0:10 to switch screens:

**#2583, hiding editing menus in read-only Graphviz diagrams** (about 1:00)
- [Placeholder] Open OhHellWhist in read-only mode (`?example=OhHellWhist&readOnly&diagramtype=GvClass`) and right-click Card. Only *Focus on this class* and *Do not show this class* appear.
- [Placeholder] Open the editable OhHellWhist and right-click Card to show all the editing actions.
- Say: *"Someone viewing a shared model can explore it but can't change it by accident."*

**#2560, drawing enumeration boxes on class diagrams** (about 1:10)
- [Placeholder] Load a model with Student, Course, a model-level `Status` enum and a class-level `Level` enum, in the Graphviz class diagram view.
- [Placeholder] Point out the new UML-style boxes with the `«enum»` stereotype and their literal values, beside Student and Course. Fallback: `aryan/2560/comparison.png` or `aryan/2560/umpleonline.png`.
- Say: *"Enums used to be missing from the class diagram. Now the allowed values sit right beside the classes."*

*About 0:10: return to the deck and go to slide 6.*

---

## 6. Our pull requests: 10:35–11:00 (0:25)

**Slide 6:** Work log, Our pull requests.

**Speaker (suggested: Aryan):**
> "Here's the Umple work log, filtered to our pull requests. [Switch to the spreadsheet, already filtered to the three of us, and scroll briefly.] Together these changes make Umple's diagrams clearer, its editing safer and its users' work easier to recover."

*Tip:* apply the filter and set the zoom before presenting, so no time goes to setup.

---

## 7. Next steps: 11:00–11:30 (0:30)

**Slide 7:** What we would do next, four themes ending on the new UmpleOnline.

**Speaker (suggested: Simon):**
> "Here's where we'd take Umple next. First, editing directly on the diagram, with the text always kept in sync. Second, making sure generated code behaves correctly in the edge cases, not just that it compiles. Third, bringing Umple into the tools people already use: editors, AI assistants, and requirements as a full feature. And above all, the new UmpleOnline. It's the modern rewrite, and it needs to reach full parity with the classic site so it can replace it, including features like version history and running generated code."

*Background, if asked:* the new UmpleOnline's roadmap still has epics for the text editor, diagram generation, code generation and execution, and diagram editing. Porting version history is UmpleOnline #145, building on Simon's #2547, and running generated Java is #143. Click-to-add diagram editing is UmpleOnline #136 to #139, and the remaining selection glitch is #2257. The generated-code theme comes from #2212, where Raman's #2601 fixed one case. The tools theme covers the Language Server Protocol (#1985), AI skills and the Model Context Protocol (#2302, #2275), AI autocomplete (UmpleOnline #153) and taking requirements out of beta (#1865).

---

## 8. Closing: 11:30–11:40 (0:10)

**Slide 8:** Questions?

**Speaker (suggested: Aryan):**
> "Thanks for listening. We're happy to take questions."

---

## 9. Questions: 11:40–13:40 (2:00)

Leave the Questions? slide up.

---

## Before the presentation: checklist
- [ ] Replace or adjust the **[Placeholder]** demo steps.
- [ ] Use one shared computer. Open the deck and every demo URL in its own tab, in presentation order.
- [ ] Open the #2547 demo model in its own tab and don’t reload it. Optionally make five edits, wait two minutes and make one more, so the list shows an automatic backup as well as Version 0.
- [ ] Keep the repo screenshots ready as fallbacks.
- [ ] Pre-filter the work log to the three of us.
- [ ] Open `presentation.html` from the repo folder; the font and logo are embedded, so it works offline.
- [ ] Do one timed run-through and aim to reach Questions? by 11:40.
