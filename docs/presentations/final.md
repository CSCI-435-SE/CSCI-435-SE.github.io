---
hide:
  - navigation
---

# Final Project Presentation: Dec 1 & 3

**Dec 1 and Dec 3, 12:30 PM &middot; 15 minutes per team + 5 minutes Q&A &middot; 100 points (9% of course grade)**

The final project presentation covers your team's **Sprint 3 work** (including your team feature) and your **plan for Sprint 4**. See [Slide and Presentation Guidance](#slide-and-presentation-guidance) at the bottom of this page for expectations on slides and delivery.

All team members must come to class on **both days** to present.

---

## Logistics

- **Dates:** Tuesday, Dec 1, and Thursday, Dec 3, in class. Three teams present each day.
- **Order:** random, drawn in class. **Every team must be ready to present on Dec 1.**
- **Duration:** 15 minutes + 5 minutes Q&A
- **Submission:** every team uploads its slides as a PDF to Blackboard by **12:20 PM on Dec 1**, including teams that present on Dec 3.
- **Points:** 100 total (10 + 20 + 15 + 15 + 15 + 15 + 10 pts)
- **Format:** team-level presentation: any team member may present any section. Every member should be prepared to speak to any part and answer Q&A questions on any section.

**Flexibility:** the per-section times shown in each heading below are suggestions only. Your team is free to organize the presentation as you see fit (including section order and time per section), as long as all information requirements are covered and the total stays within 15 minutes.

---

## Section 1: Project and Sprint 3 Outcomes (1.5 min)

**Intro:** briefly remind the audience what your project is and what it does. Keep it short.

**Metrics:** show, on one slide (a table works well): issues completed, story points delivered, and percentage of the Sprint 3 backlog completed.

If completion was below 100%, explain briefly what was not completed and **why**. If 100%, explain what was key to achieving that.

---

## Section 2: Three Main Features from Sprint 3 (4 min)

Present the **three most significant features** your team worked on in Sprint 3. **One must be your team feature** (the one posted as an issue for Sprints 3&ndash;4).

**Team feature (about 2 min):**

- What the feature does and why it matters to the project's users
- What works at the end of Sprint 3, shown with screenshots of the running feature or a short video clip (no code screenshots)
- A simple diagram of the main components the feature touches and how they interact. A diagram often explains a feature faster than words.
- What does not work yet. Be honest: showing the real state is better than overstating it.

**Two other Sprint 3 features (about 1 min each):**

- What the feature does and why it matters
- Screenshots of the running feature or a short video clip

There is no live demo. Screenshots and videos must be readable from the back of the room (see the guidance below).

---

## Section 3: Requirements and Decisions (2.5 min)

This section is about your **team feature**.

**Requirements:** the feature issue started with draft acceptance criteria and open questions. How did the specification evolve? Cover:

- Which open questions mattered most, and how they were answered (customer decisions, upstream behavior, team decisions)
- How the acceptance criteria changed as a result (one or two concrete examples)

**Breakdown and estimation:** how did your team split the feature into sub-issues and decide their order? How accurate were your estimates, and what did you miss?

**Decisions:** present the **two most significant design or architecture decisions** for the feature. For each one:

1. What was decided
2. What alternatives were considered (at least one real alternative)
3. What drove the choice (reasoning, constraints, tradeoffs)
4. Who made it: one person, or the team after discussion? If an AI tool evaluated options, how did you validate its recommendation?

---

## Section 4: Quality Evidence (2.5 min)

Show evidence from Sprint 3, not claims:

- **Testing:** how your team decided the expected values in its tests (the "source of expected value" in your Test Evidence tables). Give one example where this mattered.
- **Mutation testing:** what the surviving mutants revealed about your tests, with one concrete example of a gap you found and fixed.
- **Code review:** one case where a review caught a real problem (a bug, a missing case, a wrong assumption), and how it was resolved.

---

## Section 5: AI and Tools in Sprint 3 (2 min)

- How your team used AI tools in Sprint 3 (for example, in specs, code, tests, mutation testing, and reviews)
- **One case where AI helped a lot** and **one case where it failed or misled you**, with what you learned from each
- How your team verified AI output

---

## Section 6: Lessons and Sprint 4 Plan (2.5 min)

- What your team learned in Sprint 3, and what you are changing in Sprint 4 as a result (process, planning, AI use, collaboration)
- Your plan to finish the team feature by Dec 15: the remaining work and how it is split
- The main risk to finishing, and what you will do about it

---

## Rubric (100 pts)

| Criterion | What earns full credit |
|---|---|
| **1. Project and Sprint 3 outcomes (10 pts)** | Sprint 3 metrics are accurate and shown on a dedicated, readable slide. Shortfalls are explained honestly. |
| **2. Three main features (20 pts)** | The team feature is explained clearly, with readable visual evidence, a simple diagram of the main components it touches, and an honest account of what does not work yet. Two other Sprint 3 features are explained with visual evidence. |
| **3. Requirements and decisions (15 pts)** | The evolution of the team feature's spec is shown with concrete examples. The breakdown and estimation are explained, including what was missed. Two real decisions are explained with alternatives, rationale, and who decided. |
| **4. Quality evidence (15 pts)** | Testing, mutation testing, and code review are each supported by a concrete example from Sprint 3. Evidence is shown, not claimed. |
| **5. AI and tools (15 pts)** | Sprint 3 AI use is described specifically. One success and one failure are presented with what was learned. Verification practices are addressed. |
| **6. Lessons and Sprint 4 plan (15 pts)** | Lessons are specific to the team's Sprint 3 experience, not generic, and lead to concrete changes. The Sprint 4 plan and main risk are specific and realistic. |
| **7. Delivery (10 pts)** | Presented on time. Slides support the talk; they do not replace it. Any team member can speak to any section. Each section includes a brief, honest reflection on what the team would improve. |

---

## Slide and Presentation Guidance

### What good slides look like

- **Everything on the slide must be readable from the back of the room.** Text, diagram labels, screenshots, and video: if you can't read it easily at arm's length, it is too small. Increase font size, zoom level, or resolution. For screenshots, crop to the relevant area rather than showing the full screen.
- **Videos are short and readable.** Keep each clip under a minute, zoom in on the relevant part of the screen, and narrate it live or add captions. Embed the video in your slides or have it ready to play; test it on the classroom setup before class.
- **One message per slide.** If a slide takes more than 5 seconds to read, it has too much on it. Reduce content (e.g., only a few bullet points) and break the slide into multiple ones.
- **Slides support the talk; they don't replace it.** The presenter adds the meaning and communicates the messages; the slide carries the evidence and supports your speech.
- **Favor visuals over text when evidence is visual.** A screenshot, diagram, or terminal output communicates more than a paragraph describing the same thing. Focused text sentences work well for key messages or takeaways.
- **Consistent fonts, colors, and layouts across the whole deck.** Pick a visual theme and stick to it.
- **No dedicated member listing slide.** Your team name and project are on the title slide. Briefly introduce yourselves verbally at the start.

### What works: positive examples

- Architecture diagrams showing how components connect (instead of listing component names)
- Before/after screenshots showing what changed in the UI
- A screenshot of an issue showing how its acceptance criteria changed
- A test or review comment that caught a real problem, cropped and readable
- Terminal output showing build, test, or mutation testing results (instead of saying "our tests pass")
- A simple chart or table for the sprint trend

### What doesn't work: patterns to avoid

- Directory tree listings or code screenshots as slides
- Listing 10+ issues by name and number: synthesize into themes or show the one that matters
- Vague descriptions: "it was challenging but we got it working": name the specific obstacle and what resolved it
- Architecture slides with no diagram: if describing a structure, draw it
- Generic lessons or risks: "communication is important" or "other coursework" are not lessons or risks

### Discouraged behaviors

Try to avoid the following behavior:

1. **Reading from a piece of paper verbatim.** Help cards and brief notes are fine. Reading every word you planned to say is not.
2. **Reading the slides verbatim while presenting.** The slide is the anchor; the presenter adds to it.
3. **Listing issues or tasks one by one** without synthesis or reflection.
