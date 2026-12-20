# Improving Umple: Presentation Script

**Presenters:** Raman Gupta, Aryan Gupta, Simon Tougas-Fryzuk
**Deck:** `presentation.html` (open it in a browser; press F for fullscreen, N for speaker notes)
**Time limit:** 13 minutes for the presentation, then 2 minutes for questions. This script plans **12:50**, which leaves a 10-second buffer before the 13:00 mark.

> **About the demo steps.** Every step marked **[Placeholder]** is a suggested way to demo that pull request, based on its write-up in this repo. Adjust them to match how you actually plan to show each change. The timings stay the same.
>
> Presenter order follows the list we agreed on: **Raman, then Simon, then Aryan**. The demos are done live by screen sharing, ideally on one shared computer, switching straight from one presenter to the next.

## Timing overview

| # | Segment | Slide on screen | Time | Duration | Running total |
|---|---|---|---|---|---|
| 1 | Title and welcome | Slide 1: Improving Umple | 0:00–0:15 | 0:15 | 0:15 |
| 2 | Umple intro | Slide 2: What is Umple | 0:15–0:45 | 0:30 | 0:45 |
| 3 | Live demos: Raman (#2581, #2596, UmpleOnline #155) | Slide 3: Raman, Live demo | 0:45–4:45 | 4:00 | 4:45 |
| 4 | Live demo: Simon (#2547) | Slide 4: Simon, Live demo | 4:45–7:45 | 3:00 | 7:45 |
| 5 | Live demos: Aryan (#2582, #2583, #2560) | Slide 5: Aryan, Live demo | 7:45–11:45 | 4:00 | 11:45 |
| 6 | Our pull requests (work log, live) | Slide 6: Our pull requests | 11:45–12:10 | 0:25 | 12:10 |
| 7 | Next steps | Slide 7: What we would do next | 12:10–12:40 | 0:30 | 12:40 |
| 8 | Closing | Slide 8: Questions? | 12:40–12:50 | 0:10 | 12:50 |
| 9 | Questions | Slide 8: Questions? | 12:50–14:50 | 2:00 | 14:50 |

If a demo runs long, take the time from the work log, then shorten next steps to the new UmpleOnline theme. Aim to be on the Questions? slide by 13:00 at the latest.

---

## 1. Title and welcome: 0:00–0:15 (0:15)

**Slide 1:** Improving Umple, with the three names.

**Speaker (suggested: Raman):**
> "Hi everyone, we're Raman Gupta, Aryan Gupta and Simon Tougas-Fryzuk."

---

## 2. Umple intro: 0:15–0:45 (0:30)

**Slide 2:** Umple intro.

**Speaker (suggested: same person as the welcome):**
> "Umple is an environment and compiler that makes software engineering simpler. You can draw a model or write it as text, and Umple generates the code. Umple now also lets AI convert requirements into models, and that work is progressing to make it more comprehensive. Next, we'll each demo a few of our improvements to Umple and UmpleOnline, live."

*Go to slide 3 and switch the shared screen to the browser.*

---

## 3. Raman: live demos, 0:45–4:45 (4:00)

**Slide 3:** Live demo, Raman.

**Speaker: Raman.** About 0:10 to switch screens, then:

**#2581, showing association classes in diagrams** (about 1:20)
- [Placeholder] Open the Ticket model in UmpleOnline in the Graphviz class diagram view.
- [Placeholder] Point out that Ticket attaches with a dashed line to a junction between Performance and TicketHolder, so it reads as one relationship with its own data. Mention that before, the two lines looked like separate associations.
- [Placeholder] Point out that role names and multiplicities stay at the participant ends. Fallback if the live view fails: `raman/2581/before.png` and `raman/2581/after.png`.
- Say: *"A ticket belongs to one holder for one performance. The diagram now shows that Ticket describes the relationship itself."*

**#2596, editing and filtering association classes** (about 1:20)
- [Placeholder] Open the Enrollment association-class model.
- [Placeholder] Use Add Association and click the junction to show that the association class (Enrollment) is targeted, not a participant.
- [Placeholder] Apply a filter that keeps only Enrollment and Extra, and show that the junction and dashed line disappear cleanly when every participant is hidden, with no dangling junction. Fallback: `raman/2596/filtered.png`.
- Say: *"You can connect an association straight to the association class, and filtering no longer leaves a dangling junction."*

**UmpleOnline #155, selecting association source from a class diagram** (about 1:00)
- [Placeholder] In the class diagram, click an association line.
- [Placeholder] Show that exactly the association declaration is selected in the source editor, ending at its semicolon, even when the declaration is written in the other endpoint class or compactly, like `1--*Y;`.
- Say: *"Clicking an edge takes you straight to the declaration that defines it."*

*About 0:10: return to the deck, go to slide 4, and hand the computer to Simon.*

---

## 4. Simon: live demo, 4:45–7:45 (3:00)

**Slide 4:** Live demo, Simon.

**Speaker: Simon.** About 0:10 to switch screens, then:

**#2547, restoring earlier versions of a model in UmpleOnline** (about 2:40)
- [Placeholder] Before presenting, prepare a saved UmpleOnline model that already has version history, including a version that contains a class such as Professor. Backups are kept only after at least five changes and two minutes, so this has to be set up in advance.
- [Placeholder] Delete Professor from the model and save.
- [Placeholder] Open Save & Load, choose **Restore Earlier Version**, and preview an earlier version that still contains Professor (`simon/2547/dialog.png`).
- [Placeholder] Restore it and point out that Professor is back and the top bar offers **Undo restore** (`simon/2547/restored.png`).
- [Placeholder] If time allows, mention that a browser tab showing an out-of-date model asks whether to load the latest version (`simon/2547/conflict.png`).
- Say: *"Before, the server kept only the latest copy of a model. Now work deleted by mistake, or overwritten from another tab, can be brought back."*

*About 0:10: return to the deck, go to slide 5, and hand the computer to Aryan.*

---

## 5. Aryan: live demos, 7:45–11:45 (4:00)

**Slide 5:** Live demo, Aryan.

**Speaker: Aryan.** About 0:10 to switch screens, then:

**#2582, keeping temporary UmpleOnline models out of search engines** (about 1:10)
- [Placeholder] Create or open a temporary model so the URL contains `?model=tmp...`, then view the page source and find `<meta name="robots" content="noindex" />` in the `<head>`.
- [Placeholder] Open the default UmpleOnline page or a bookmarked model and show that the tag is absent there, so examples and bookmarks stay indexable. Fallback: `aryan/2582/noindex.png`.
- Say: *"Scratch models that people share aren't picked up by search engines, while examples and bookmarks still are."*

**#2583, hiding editing menus in read-only Graphviz diagrams** (about 1:10)
- [Placeholder] Open OhHellWhist in read-only mode (`?example=OhHellWhist&readOnly&diagramtype=GvClass`) and right-click Card. Only *Focus on this class* and *Do not show this class* appear.
- [Placeholder] Open the editable OhHellWhist and right-click Card to show all the editing actions.
- Say: *"Someone viewing a shared model can explore it but can't change it by accident."*

**#2560, drawing enumeration boxes on class diagrams** (about 1:20)
- [Placeholder] Load a model with Student, Course, a model-level `Status` enum and a class-level `Level` enum, in the Graphviz class diagram view.
- [Placeholder] Point out the new UML-style boxes with the `«enum»` stereotype and their literal values, beside Student and Course. Fallback: `aryan/2560/comparison.png` or `aryan/2560/umpleonline.png`.
- Say: *"Enums used to be missing from the class diagram. Now the allowed values sit right beside the classes."*

*About 0:10: return to the deck and go to slide 6.*

---

## 6. Our pull requests: 11:45–12:10 (0:25)

**Slide 6:** Work log, Our pull requests.

**Speaker (suggested: Aryan):**
> "Here's the Umple work log, filtered to our pull requests. [Switch to the spreadsheet, already filtered to the three of us, and scroll briefly.] Together these changes make Umple's diagrams clearer, its editing safer and its users' work easier to recover."

*Tip:* apply the filter and set the zoom before presenting, so no time goes to setup.

---

## 7. Next steps: 12:10–12:40 (0:30)

**Slide 7:** What we would do next, four themes ending on the new UmpleOnline.

**Speaker (suggested: Simon):**
> "Here's where we'd take Umple next. First, editing directly on the diagram, with the text always kept in sync. Second, making sure generated code behaves correctly in the edge cases, not just that it compiles. Third, bringing Umple into the tools people already use: editors, AI assistants, and requirements as a full feature. And above all, the new UmpleOnline. It's the modern rewrite, and it needs to reach full parity with the classic site so it can replace it, including features like version history and running generated code."

*Background, if asked:* the new UmpleOnline's roadmap still has epics for the text editor, diagram generation, code generation and execution, and diagram editing. Porting version history is UmpleOnline #145, building on Simon's #2547, and running generated Java is #143. Click-to-add diagram editing is UmpleOnline #136 to #139, and the remaining selection glitch is #2257. The generated-code theme comes from #2212, where Raman's #2601 fixed one case. The tools theme covers the Language Server Protocol (#1985), AI skills and the Model Context Protocol (#2302, #2275), AI autocomplete (UmpleOnline #153) and taking requirements out of beta (#1865).

---

## 8. Closing: 12:40–12:50 (0:10)

**Slide 8:** Questions?

**Speaker (suggested: Aryan):**
> "Thanks for listening. We're happy to take questions."

---

## 9. Questions: 12:50–14:50 (2:00)

Leave the Questions? slide up.

---

## Before the presentation: checklist
- [ ] Replace or adjust the **[Placeholder]** demo steps.
- [ ] Use one shared computer. Open the deck and every demo URL in its own tab, in presentation order.
- [ ] Prepare a saved model with version history for #2547 ahead of time.
- [ ] Keep the repo screenshots ready as fallbacks.
- [ ] Pre-filter the work log to the three of us.
- [ ] Open `presentation.html` from the repo folder; the font and logo are embedded, so it works offline.
- [ ] Do one timed run-through and aim to reach Questions? by 12:50.
