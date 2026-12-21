# Improving Umple: Aryan’s Script

**Slot:** 7:45–10:35 (2:50), slides 5 to 7 of `presentation.html`.
**Before me:** Simon hands off with “Aryan will show you what UmpleOnline’s class menu looks like in read-only mode.”
**After me:** advance to slide 8, the work log.

**Slides 5 to 7:** my summary, then one screenshot slide per change. There’s no live demo, so stay in the deck the whole time.

### 7:45–8:05 · Slide 5: summary of my changes

> “My changes make UmpleOnline’s diagrams safer to share and more complete. First, when you share a diagram as read-only, people can explore it but can no longer edit it by accident. Second, enumerations used to be missing from class diagrams, and now they’re drawn right beside the classes. Let me show you both.”

### 8:05–9:20 · Slide 6: read-only diagrams can’t be edited (#2583)

*Point to the editable menu on the left while describing the problem, then the read-only menu on the right.*

> “This menu lets you delete a class, which is what you want when it’s your own model. But UmpleOnline also lets you share a diagram as a read-only link, the kind you’d send someone just to look at. Before my change, that read-only diagram still showed the full menu you see on the left: add an attribute, rename the class, delete it, add a subclass or an association, change its colour. The menus on states, transitions, attributes and associations still worked too, and you could even drag classes around, so anyone viewing the link could change a model that was meant to be view-only. I changed the diagram so that in read-only mode every one of those editing actions is switched off, and the class menu keeps only the two options on the right: focus on this class, or hide it. The editable version keeps everything, and I added two automated browser tests to check both modes. The impact is that you can now share a read-only link on the live site and people can still explore the model by focusing on or hiding classes, without any risk of changing it by accident.”

### 9:20–10:35 · Slide 7: enumerations on class diagrams (#2560)

*Point to **Before** while describing the problem, then to the **Status** and **Level** boxes under **After**.*

> “An enum is a fixed list of allowed values. In this model, a student is either full-time or part-time, and either an undergrad or a grad student. Before my change, the class diagram didn’t draw enums at all. You could see that Student has a status and a level, but not what values they’re allowed to take, so you had to go back and read the code. Now each enum gets its own UML-style box with its name, the «enum» label, and its list of values, drawn right beside the classes. Status is declared on its own, but Level is declared inside Student, so I give Level an identifier that includes its owner. That way, two classes can each have an enum with the same name without their boxes clashing, and I added unit tests for both cases. The impact is that the diagram now tells the whole story of the model: you can see the allowed values at a glance, and this is live on the UmpleOnline site today.”

**10:35** Advance to slide 8.
