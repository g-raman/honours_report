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

> “I’ll show three of my fixes. Two are in the Graphviz class diagram, and one is in the Java compiler.”

### 0:55–2:15 · #2581 · Drawing association classes

**0:55 · Open the original Ticket diagram.** Point to the two solid lines from Ticket.

> “The problem here is that Umple drew an association class exactly like a regular class with two separate links. If I only had this diagram, I couldn’t tell which one the author had written.”

**1:13 · Point to the attributes.** Start with the holder’s name and the performance date. Finish on seatNumber.

> “Think about a concert. My name belongs to me. The date belongs to the performance. But what about seat 12? I could sit somewhere else tomorrow, and someone else could have seat 12 tonight. The seat number belongs to my ticket for that particular performance.”

**1:37 · Switch to the live Ticket model.** Point to `associationClass Ticket` and the two starred declarations in the source.

> “That’s what an association class lets us express. The relationship has its own data. Umple’s parser expanded these two declarations into separate links. I added a flag so the diagram generator could tell which links came from the association class declaration.”

**1:58 · Trace the solid path from TicketHolder to Performance, then the dashed line to Ticket.**

> “Graphviz now joins the participants at this dot. The stars tell us a person can attend many performances and a performance can have many attendees. The dashed line tells us what the Ticket describes.”

If the site stalls, compare the [original drawing](raman/2581/before.png) with the [updated drawing](raman/2581/after.png).

<details>
<summary>Technical detail and questions about #2581</summary>

**Why change the parser?** An association class can also have ordinary associations. For example, Ticket could have a separate link to Receipt. Counting the lines coming out of Ticket would make Receipt look like another participant. I added `isAssociationClassEnd` so the generator can distinguish the declared participants from an ordinary link.

**What did Graphviz receive?** I emitted a small point node and routed each participating connection through it. The point is a drawing aid. The model still has the same classes, and Ticket still owns seatNumber. The exported SVG uses the same notation.

**What did you test?** I checked named roles, a relationship where the same class appears twice in different roles, and a relationship with three participants. I also tested an ordinary association declared before the participants, so the drawing doesn’t depend on declaration order.

</details>

### 2:15–3:35 · #2596 · Editing and filtering Enrollment

**2:15 · Open the unfiltered Enrollment example.** Point to the isolated Extra box, then Student, Course and Enrollment.

> “In this model, Enrollment records one student taking one course. Imagine Extra is a lab kit issued for that course. I wanted to connect the kit to the enrollment, but clicking the dot didn’t tell the editor which class to use.”

**2:38 · Right-click the name Extra, choose Add Association, then click the small dot between Student and Course.** Wait for the editor to update.

> “The editor needs a class name to write the new line of code. The dot has its own name inside Graphviz, but there’s no class with that name in the source. I changed the click handler to look up the class the dot represents.”

**3:00 · Point to `* -> 1 Enrollment;` inside Extra.**

> “You can see the result inside Extra. Each kit points to one enrollment, and one enrollment can have several kits. The editor picked Enrollment even though I clicked the dot.”

**3:15 · Paste `filter { include Enrollment, Extra; }` on a new line outside the classes.** Let the diagram redraw.

> “This filter keeps just those two classes. The old drawing left a dot and a dashed line pointing to nothing. I made the generator check which participants are still visible. The dot disappears, and the link I added stays.”

If you miss the dot, switch to the preloaded filtered tab. If the site stalls, use the [filtered diagram](raman/2596/filtered.png). To repeat the edit, reopen the original Enrollment link in a fresh tab.

<details>
<summary>Technical detail and questions about #2596</summary>

**Why does the direct link survive?** The filter removes Student and Course before Graphviz runs. I check whether any participating association remains on Enrollment. Extra is still connected, but that ordinary association doesn’t count as a participant. If even one participant remains visible, I keep the junction.

**What else did the click handler need?** Add Association temporarily listens for a click on every candidate node. Once I pick a target, I remove the same listener from all of them. That prevents a later click from repeating the previous edit. The browser test checks that the operation saves once.

**Where do the labels go?** I reserved space along the connecting lines for long role names. The multiplicities stay at the participant ends. Moving the numbers to the dot would make it harder to tell which end each number describes.

</details>

### 3:35–4:35 · #2601 · Replacing a wheel in generated Java

**3:35 · Open Unicycle.** Point to `0..* Wheel` on Vehicle and `0..1 Wheel` on Unicycle.

> “This model was valid Umple, but the Java it generated wouldn’t compile. A vehicle can have any number of wheels. A unicycle limits that to one, but it still inherits the collection that Vehicle uses to store wheels.”

**3:54 · Point to the two `setVehicle_Unicycle` calls.** Select **Java Code** and click **Execute It**.

> “The generator assumed that one wheel meant a singular method name. It tried to call getWheel with no arguments. The inherited collection method is getWheels, plural. I changed the generator to look up the inherited name.”

**4:13 · Point to each line under Execution Output.**

```text
Wheel count: 1
Old wheel detached: true
Spare attached: true
```

> “Here I’ve fitted one wheel and then replaced it with a spare. A count of one would also pass if the swap did nothing. So I checked the wheels themselves. The old wheel no longer points to the unicycle, and the spare does.”

If execution stalls, show the [generated setter comparison](raman/2601/setter.png). Point to `existing.setVehicle(null)` detaching the old wheel and `setVehicle(aNewVehicle)` assigning its replacement.

<details>
<summary>Technical detail and questions about #2601</summary>

**Why didn’t changing the method names finish the fix?** It got the Java to compile. At runtime, the generated setter also had to update the references on both objects. I reused the existing association setters so the wheel and vehicle agree about the replacement.

**Why copy the collection?** Detaching a wheel changes the vehicle’s collection. The generated loop goes through a copy so it can safely detach the previous wheel. It skips the wheel being assigned, which matters if the same assignment happens twice.

**What does zero mean in 0..1?** The unicycle can temporarily have no wheel. After clearing the association, the optional getter should return `null`. Deleting the vehicle also needs to clear its inherited collection.

**How far does the fix go?** I added three runtime tests covering default and explicit role names, repeat assignment, replacement, moving a wheel between vehicles, clearing and deletion. The tests have timeouts to catch a deletion loop. This covers the reported Vehicle, Bicycle and Unicycle cases. Other combinations of association limits in issue #2212 still need separate checks.

</details>

### 4:35–4:45 · Hand off to Simon

Return to the deck and advance to slide 4.

> “That covers my three demos. Simon will show you version history and the class deletion fix.”

### Other contributions for Q&A

<details>
<summary>UmpleOnline #155 · Selecting the source of an association</summary>

> “In the V2 editor, clicking a line between two classes could select the entire class. I changed the lookup so it finds the statement that created that line. That’s useful when the class contains dozens of attributes and methods.”

**Example.** In `class X { 1--*Y; String next; }`, the selection should stop after `1--*Y;`. The declaration can be inside either class, so I search both endpoints. I skip comments and quoted strings, which can contain text that looks like an association. I also tested inheritance statements and different spacing around the arrow.

**Evidence.** Show the [regression test](raman/155/regression.png). During rehearsal the public V2 build still highlighted the whole class. The merged selection function returned the expected statement for this example.

</details>

<details>
<summary>UmpleOnline #144 · Reopening older projects and shared links</summary>

> “Opening an older project in V2 meant finding more than the main file. A model could have several tabs and a saved diagram layout. I wrote an importer to bring those back together.”

**Which model opens?** If I worked on one model yesterday and follow a classmate’s link today, I expect to see their model. I gave an explicit link priority over the previous browser session. The editor can open a saved model, an example, inline source, or a public source file. Editing keeps the original URL until I share my changes and get a saved-model link.

**How did you check it?** The [browser test](raman/144/regression.png) opens a legacy model and switches to the companion tab to check its contents. A reviewer also edited an imported project, reopened it and generated Java. One limitation is that loading a remote file doesn’t automatically fetch its relative `use` dependencies.

</details>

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

**Before presenting:** Prepare a saved model with an earlier version containing Professor. Open the [old deletion result](simon/2608/before.png) and a fresh [OhHellWhist example](https://try.umple.org/umpleonline/umple.php?example=OhHellWhist&diagramtype=GvClass) in separate tabs. Keep Aryan’s examples open separately.

### 4:45–6:35 · Restore an earlier version (#2547)

**4:45 · Intro**

> “I added version history to UmpleOnline. If I delete part of a model by mistake and save it, I can now go back and recover my work.”

**5:05** Open the prepared model, delete Professor and save. Open **Save & Load → Restore Earlier Version**.

**5:35** Preview a [backup containing Professor](simon/2547/dialog.png). Compare it with the current source, restore it and point to [Undo restore](simon/2547/restored.png).

> “I can check that Professor is in this version before I restore it. If I pick the wrong backup, I can undo the restore too.”

**6:10** If time allows, show the [prompt in an older tab](simon/2547/conflict.png). Explain that the editor offers to load changes saved in another tab.

### 6:35–7:35 · Delete Card and keep CardSet (#2608)

**6:35 · Intro** Show the [old result](simon/2608/before.png) and point to `et;` in the source.

> “My second fix was about what happens when you delete a class. Deleting Card also broke two classes that inherited from CardSet. I changed the editor to match the full class name.”

**6:50** Switch to OhHellWhist. Point to the two lines connecting Trick and NotDealtCardSet to CardSet.

> “Watch these two lines. Both classes inherit from CardSet. What should happen to them when I delete Card?”

**7:05** Right-click **Card**, choose **Delete Class** and let the diagram redraw. Point to both `isA CardSet;` statements.

> “Both lines are still there. Before the fix, the editor removed part of that inheritance statement and left just these two letters, ‘et’. Umple treated them as a new attribute. My regression test repeats this deletion through the same menu.”

Offline fallback: compare the [original](simon/2608/before.png) and [corrected](simon/2608/after.png) diagrams.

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
- [ ] Prepare a saved model with version history for #2547 ahead of time.
- [ ] Keep the repo screenshots ready as fallbacks.
- [ ] Pre-filter the work log to the three of us.
- [ ] Open `presentation.html` from the repo folder; the font and logo are embedded, so it works offline.
- [ ] Do one timed run-through and aim to reach Questions? by 11:40.
