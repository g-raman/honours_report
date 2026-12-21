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

**Before presenting**

Open the following tabs in order. Zoom in until the labels are easy to read and both the editor and diagram fit. Keep slide 3 open in the deck.

1. [Original Ticket diagram](raman/2581/before.png)
2. [Ticket in classic UmpleOnline](https://try.umple.org/umpleonline/umple.php?diagramtype=GvClass&text=class%20Performance%20%7B%0A%20%20date%3B%0A%20%20title%3B%0A%7D%0Aclass%20TicketHolder%20%7B%0A%20%20name%3B%0A%7D%0AassociationClass%20Ticket%20%7B%0A%20%20*%20Performance%3B%0A%20%20*%20TicketHolder%3B%0A%20%20seatNumber%3B%0A%7D)
3. [Enrollment in classic UmpleOnline](https://try.umple.org/umpleonline/umple.php?diagramtype=GvClass&text=class%20Student%20%7B%7D%0Aclass%20Course%20%7B%7D%0Aclass%20Extra%20%7B%7D%0A%0AassociationClass%20Enrollment%20%7B%0A%20%20*%20Student%3B%0A%20%20*%20Course%3B%0A%7D)
4. [Filtered Enrollment](https://try.umple.org/umpleonline/umple.php?diagramtype=GvClass&text=class%20Student%20%7B%7D%0Aclass%20Course%20%7B%7D%0Aclass%20Extra%20%7B%20*%20-%3E%201%20Enrollment%3B%20%7D%0A%0AassociationClass%20Enrollment%20%7B%0A%20%20*%20Student%3B%0A%20%20*%20Course%3B%0A%7D%0Afilter%20%7B%20include%20Enrollment%2C%20Extra%3B%20%7D) as a backup.
5. [UmpleOnline V2](https://newumpleonline.umple.org/). Skip the tour, choose **GraphViz Class Diagram** and paste this into a fresh editor.

```umple
class X {
  // 1--*Y;
  1--*Y; String next;
}
class Y {}
```

**Rehearse the V2 click first.** Click the middle of the line between X and Y. During rehearsal the public site selected the entire class. If that still happens, use the terminal comparison below. If it selects only the statement, show that directly. Click elsewhere to reset the selection.

<details>
<summary>Prepare the terminal comparison for #155 before the talk</summary>

On the presentation computer, run this once with GitHub CLI and Bun. It downloads the selection function from the merged PR into a temporary directory and runs it on the same example. Leave that terminal open. During the talk, press ↑ then Enter to repeat the last command offline.

```sh
demo_dir=$(mktemp -d)
cd "$demo_dir"
gh api 'repos/umple/umpleonline/contents/frontend/src/components/editor/diagramSelection.ts?ref=080519d32e9db3522f31c3bc9a5052428adec7d5' -H 'Accept: application/vnd.github.raw+json' > diagramSelection.ts
bun -e 'import {findDiagramRange} from "./diagramSelection.ts";
const code = "class X {\n  // 1--*Y;\n  1--*Y; String next;\n}\nclass Y {}";
const {from,to} = findDiagramRange(code,{name:"X->Y",kind:"edge"});
console.log(code, "\n\nSelected:",code.slice(from,to).trim())'
```

Expected output ends with `Selected: 1--*Y;`. If the terminal is unavailable, open the [regression test](raman/155/regression.png) and point to the expected selection on the last line.

</details>

**Last setup step:** Copy `filter { include Enrollment, Extra; }` to the clipboard after preparing V2 and the terminal.

### 0:45–0:55 · Slide 3

> “I worked on how you read a relationship in a diagram, how you edit it, and how you find the code behind it. Let’s start with a concert ticket.”

### 0:55–2:15 · Show the relationship (#2581)

**0:55** Open the original diagram. Point to `seatNumber` in Ticket.

> “Say I have seat 12 for tonight’s show. Tomorrow I might sit somewhere else, and someone else might have seat 12. So where does that seat number belong? It belongs on my ticket for that particular performance.”

**1:20** Trace the two solid lines in the original. Switch to the live Ticket tab. Point to `associationClass Ticket` in the editor, then follow the dashed line from Ticket to the dot.

> “The old drawing made these look like two independent links. In the model, Ticket is an association class. That means the relationship itself carries data. I changed the parser to identify the participants, then changed how Graphviz draws them.”

**1:50** Trace the solid path from TicketHolder through the dot to Performance. Pause at each star.

> “One person can attend several performances, and each performance can have many ticket holders. That’s what the stars at the ends tell us. The dashed line shows where the seat number fits in. Now, what should happen if I click that dot?”

If the model fails to load, use the [updated diagram](raman/2581/after.png).

### 2:15–3:35 · Edit and filter the relationship (#2596)

**2:15** Open Enrollment. Point to Student, Course, and the junction. Identify Extra as the disconnected class.

> “Here the relationship is a student’s enrollment in a course. Imagine Extra is a lab kit. I want to assign it to this particular enrollment. If I attach it to the student, I lose which course it’s for.”

**2:40** Right-click the **Extra** class name, choose **Add Association**, then click the **small dot** between Student and Course. Pause while the diagram redraws. Point to `* -> 1 Enrollment;` inside Extra.

> “The dot only exists in the drawing. I changed the editor to look up the class behind it. You can see the new line here in Extra. It points to Enrollment.”

**3:05** On a new line after the final closing brace, paste `filter { include Enrollment, Extra; }`. If the click missed or time is short, switch directly to the filtered tab.

> “Now I’ll hide Student and Course. Watch the middle of the diagram. The junction and dashed line disappear because both participants are hidden. The link I just added stays visible because Extra and Enrollment are still here.”

Offline fallback: [filtered diagram](raman/2596/filtered.png).

### 3:35–4:35 · Find the source statement (UmpleOnline #155)

**3:35** Switch to V2. Point to the commented line and the real declaration directly below it.

> “The same text appears twice. This one is a comment. The next one defines the relationship, and there’s another attribute on the same line. If I click the line between X and Y, how much text should the editor select?”

**3:55** Click the middle of the line. Choose the cue that matches the screen.

- **Whole class selected:** “That’s the original problem. The selection includes the entire class. Here’s the same click passed to the selection function from my merged change.” Switch to the prepared terminal and rerun the command. Point to `Selected: 1--*Y;`.
- **Only the declaration selected:** “There’s the selection. It skips the comment and stops at the first semicolon. The attribute beside it stays outside.”

**4:20** Point out where the selection ends.

> “I search both classes because either one can declare the relationship. I skip comments and quoted text, then stop at the semicolon. That leaves me with just the statement I want to edit.”

### 4:35–4:45 · Hand off to Simon

Return to the deck and advance to slide 4.

> “That’s how I find and edit a relationship. Simon will show you how to get your work back if you save the wrong change.”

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
