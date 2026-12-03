---
hide:
  - navigation
---

# Final Exam: Format and Study Guide

## The exam

The final exam is on **Wednesday, December 9, 2026, 9:00 AM&ndash;12:00 PM in the usual classroom**. It is cumulative and covers the whole semester.

- **Closed book:** no notes, slides, laptops, phones, or other electronics.
- **Estimated completion time:** about 2 hours, but you will have 3 hours to complete the final.
- **Question types:** multiple choice, matching terms to situations, and short written answers.
- **Reading documents:** some questions give you documents to read (for example, an issue, code, tests, or a report) and ask you to judge them.
- **Applying course concepts:** most questions describe a situation you have not seen and ask you to apply course concepts to it. Understanding a definition is needed, but you also need to use it.
- **Your own work:** some questions ask about work you did in the project, particularly in Sprints 3 and 4.
- **When a question asks what you would do or check,** describe the activity or check itself. "Ask the AI" alone earns no credit.

Questions about the topics or the exam? Post them in the **final_exam** channel on [Zulip](https://csci-435-se.zulipchat.com/) so everyone sees the answer. For personal matters (accommodations, conflicts, your grades), message the instructor directly on Zulip or email [oscarch@wm.edu](mailto:oscarch@wm.edu).

## How to study

Make sure you understand the concepts from the slides, then practice applying them to new situations. Spreading your study over a few days works better than one long night.

1. **Redo the in-class exercises without looking at the answers.** The slide decks have exercises like "Need or solution?" and "Which mutant survives?". Cover the answer, write yours, then check. These are the closest practice to the exam.
2. **Review the issues you worked on in Sprints 3 and 4:** the code changes, tests, mutation testing results, pull requests, and reviews. Be ready to explain what you did and why. You will not have your repository during the exam.
3. **Review your quiz answers and the feedback on your coursework,** once they are released.
4. **Practice reading project documents critically.** Open a pull request from your team. Check it as a reviewer would: does every acceptance criterion have a real test? Where do the expected values come from? What do the coverage and mutation results show, and what do they not show?
5. **Go through the topic list below.** For each topic, explain it out loud or on paper in your own words, with one example. If you can't, reread that part of the slides.
6. **Review the three reading assignments.** Reread your Blackboard answers and the main points of each reading.

You may study in groups. Quizzing each other on the exercises and sample questions works well. Review your own project work yourself, since only you can explain it.

If you study with an AI tool, use it to quiz you, then answer without help. Having it summarize the slides is not the same as practicing.

## Topics to study

The exam can draw on any topic below. The list is long because the exam is cumulative. You don't need to memorize every detail: focus on understanding each idea and being able to apply it. Check off each topic once you can explain it in your own words with one example. Page numbers refer to the PDF of each slide deck.

### [Software Processes & Incremental Change](assets/slides/2_Processes_incremental_change.pdf)

- [ ] Essential properties of software; essential vs. accidental difficulties (pp. 3&ndash;21)
- [ ] Paradigms and processes: waterfall, iterative development, Agile, XP, Scrum (pp. 22&ndash;61)
- [ ] Software lifespan and the staged model (pp. 62&ndash;80)
- [ ] Incremental change: phases of software change, concept location, impact analysis and the iterative marking algorithm (pp. 81&ndash;123)

### [Agentic Software Engineering](assets/slides/3_agentic_software_engineering.pdf)

- [ ] How agents work: LLMs, the context window, the agent loop, the harness, interaction modes, autonomy levels (pp. 4&ndash;20)
- [ ] What to delegate, agent limitations, cognitive surrender, the three debts (pp. 21&ndash;27)
- [ ] Practical patterns: explore &rarr; plan &rarr; implement &rarr; commit, scoped tasks, the verification loop, instructions files, spec-driven development (pp. 28&ndash;36)

### [Team Coordination, Project & Issue Management](assets/slides/4_project_coordination_mgmt.pdf)

- [ ] Team coordination: Scrum roles, Brooks's law, working agreements, meetings, communication, Conway's law (pp. 5&ndash;26)
- [ ] Planning: user stories, INVEST, estimation, velocity, backlog, sprint planning, burndown charts (pp. 28&ndash;49)
- [ ] Issue management: good issue reports, triage, severity vs. priority (pp. 50&ndash;62)

### [Requirements Engineering](assets/slides/5_requirements_engineering.pdf)

- [ ] What a requirement is: need vs. mechanism, functional vs. non-functional, making them measurable, constraints (pp. 6&ndash;18)
- [ ] Elicitation: techniques and asking good questions (pp. 20&ndash;36)
- [ ] Specification: qualities of a good requirement, ambiguity, Given / When / Then, use cases, EARS (pp. 37&ndash;44)
- [ ] Validation: requirements reviews, acceptance criteria to checks, prototypes (pp. 45&ndash;53)
- [ ] AI-assisted requirements work, Therac-25, traceability (pp. 54&ndash;69)

### [Software Architecture and Design](assets/slides/6_architecture_design.pdf)

- [ ] Architecture and design: views, C4, UML, quality attributes and trade-offs (pp. 4&ndash;20)
- [ ] Design principles: coupling, cohesion, interfaces, information hiding, DRY, SOLID (pp. 21&ndash;42)
- [ ] From quality attributes to design decisions: performance, reliability and idempotency, recoverability and staged rollout, consistency vs. availability, security, interoperability (pp. 43&ndash;82)
- [ ] Architectural styles and design decision records (pp. 83&ndash;96)
- [ ] Agents and design erosion (pp. 97&ndash;101)

### [Software Testing](assets/slides/7_testing.pdf)

- [ ] Test basics: fault, error, failure; test levels (pp. 7&ndash;10)
- [ ] Designing tests: equivalence classes, boundary values, coverage and its limits (pp. 12&ndash;31)
- [ ] Judging tests: test oracles, weak vs. strong checks, mutation testing (pp. 32&ndash;57)
- [ ] Test doubles and integration testing (pp. 58&ndash;68)
- [ ] Keeping a suite healthy: flaky tests, regression testing, testing the riskiest parts first, test strategy (pp. 69&ndash;86)

## Reading assignments

The exam covers the three reading assignments you answered on Blackboard. Know each reading's main ideas well enough to apply them to a new situation. Other readings on the schedule are not on the exam.

1. Thummala et al. (2026), ["Catching Bugs Before They Land: JiTTesting's Human-on-the-Loop Approach at Full Scale"](https://engineering.fb.com/2026/10/29/security/catching-bugs-before-they-land-jittestings-human-on-the-loop-approach-at-full-scale/)
2. Anthropic (2026), ["Demystifying evals for AI agents"](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents): the sections listed on Blackboard
3. Osmani (2026), ["Code Review in the Age of AI"](https://addyosmani.com/blog/code-review-in-the-age-of-ai/), and Altas (2026), ["The End Is Nigh for Code Review"](https://semgrep.dev/blog/2026/end-is-nigh-for-code-review/)

## Sample questions

These show the kinds of questions on the exam. They are not taken from it. Try them closed book before you open the answers.

### S1. Multiple choice

A notes app has a public API endpoint, `POST /api/notes`, that takes `{ title, body }`. Which change is most likely to break existing clients?

- (a) Add an optional `tags` field to the request.
- (b) Add a `createdAt` field to the response.
- (c) Rename `body` to `content` in the request.
- (d) Add a new endpoint, `GET /api/notes/count`.

??? success "Show answer"
    **(c).** Renaming a field changes the signature, so clients that still send `body` break. Adding an optional field, a response field, or a new endpoint extends the API and is usually safe (Architecture deck, p. 80).

### S2. Matching

Match each situation to one term. Not every term is used.

**Terms:** A. killswitch &middot; B. fast rollback &middot; C. postmortem &middot; D. retry on failure &middot; E. quarantine &middot; F. expected failure

1. A new recommendations feature starts causing errors. The team turns it off within a minute by changing a config value, without deploying.
2. After an outage, the team writes up what happened and what they will fix, without blaming anyone.
3. A test fails now and then and keeps blocking merges. The team moves it to a separate, non-blocking job and gives it an owner and a deadline.
4. A test fails because of a known bug the team can't fix yet. They mark the test so that they are told when the bug is fixed.

??? success "Show answer"
    **1 &rarr; A, 2 &rarr; C, 3 &rarr; E, 4 &rarr; F.** Fast rollback (B) undoes a whole deploy; retry on failure (D) reruns a failing test automatically (Architecture deck, p. 57; Testing deck, pp. 76&ndash;77).

### S3. Short answer

A team's backlog has this story: "As a user, I want the whole app rebuilt with a new database and offline mode, so that it works better."

- (a) Name two INVEST criteria this story fails, and explain why in one sentence each.
- (b) Rewrite it as one smaller story that meets INVEST.

??? success "Show answer"
    - **(a)** Any two, with a reason. *Small:* a rebuild with a new database and offline mode does not fit in one sprint. *Testable:* "works better" gives no way to decide when it is done. *Estimable:* too vague to size. *Valuable* is weak too: "works better" doesn't say what the user gains.
    - **(b)** For example: "As a user, I want to view my saved notes while offline, so that I can read them on a flight." The rewrite should be one user-facing need, small enough for a sprint, and checkable. It should not name a technology like the database.

### S4. Reading documents

Read the two documents, then answer.

*Document 1: CI log for a pull request*

```text
FAIL  notifications.test.ts > shows a message after saving
      Expected: "Saved"   Received: ""
Retrying (1/2)...
PASS  notifications.test.ts > shows a message after saving (passed on retry)
```

*Document 2: the test*

```ts
1  test("shows a message after saving", async () => {
2    clickSave();      // sends the note to the server, then shows "Saved"
3    await sleep(500); // waits half a second
4    expect(messageText()).toBe("Saved");
5  });
```

- (a) Nothing in the code changed between the two runs. Why does this test sometimes fail? Cite the documents.
- (b) How would you fix the test?
- (c) The team's CI retries failing tests twice, so the build stays green. Is that enough? Explain.

??? success "Show answer"
    - **(a)** The test waits a fixed 500 ms (Document 2, line 3). When the server takes longer than that, the message hasn't appeared yet, so the check sees "" (Document 1). On the retry the server was fast enough. This is a flaky test caused by an async wait.
    - **(b)** Wait for the condition instead of a fixed time: for example, wait until the message reads "Saved", with a timeout. Replacing the server with a test double that answers right away also works for this test.
    - **(c)** No. Retries keep the build green but hide the problem, and they can also hide real timing bugs. Report "passed on retry" as flaky, and fix tests that keep needing retries (Testing deck, pp. 72 and 77).
