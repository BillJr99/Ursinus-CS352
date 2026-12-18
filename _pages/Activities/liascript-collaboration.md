<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS352/gh-pages/_pages/Activities/liascript-collaboration.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->
# Collaboration in the CS Classroom

Two partner techniques show up all over CS teaching: pair programming and think-pair-share. We will try both, look at what the research found, and plan where they fit in your unit.

**By the end of today you can:**

- Design activities that put students in partnerships in healthy and equitable ways
- Run pair programming with a driver and a navigator
- Run a think-pair-share (TPS) and say what it tells the instructor

<details><summary>Speaker notes</summary>

We do both of these in this course already, so you have been a student in them. Today we look at them as a teacher. Ask: when did you last do each?

</details>

## Pair Programming

Two students share one computer.

- The **driver** writes the code.
- The **navigator** guides and reviews each line.

**Discuss:** What does the navigator catch that the driver misses? What should partners do when they disagree?

**Do:** Pair up. Pick a short task, such as reversing a list, and swap roles halfway.

<details><summary>Speaker notes</summary>

Make the swap explicit by calling it at the halfway mark. Listen for what each role felt like. Follow up: what happens to equity if nobody swaps?

</details>

## What Pairing Costs and Gives

Cockburn and Williams ([The Costs and Benefits of Pair Programming](https://web.archive.org/web/20241111155004/https://collaboration.csc.ncsu.edu/laurie/Papers/XPSardinia.PDF)) used interviews and controlled experiments, in school and in industry.

- A controlled experiment found pairs took about 15% more time and produced about 15% fewer defects. The saved defects cost less than the extra time.
- Most students and professionals enjoyed pairing more than working alone.
- Pairs wrote fewer lines of code, which suggests better designs.
- Partners review each other's work continuously, which catches mistakes early.
- Pairs solved problems faster by "pair relaying": dividing work and sharing insights.
- Partners teach each other constantly, and students learned faster.
- Communication and teamwork improved, and system knowledge spread between partners.

**Discuss:** Which of these would convince a skeptical principal? Which would convince a skeptical student?

**Do:** Choose the one benefit you would most want in your classroom.

<details><summary>Speaker notes</summary>

Ask for one benefit per team and the audience it would persuade. Remind teams to read the paper for the setup before they quote a figure.

</details>

## Think-Pair-Share

TPS has three phases.

1. **Think:** each student works alone on a question and writes down their ideas.
2. **Pair:** partners discuss, test each other's assumptions and refine their answers.
3. **Share:** pairs report to the whole class, so more perspectives are heard.

Benefits:

- **Enhanced engagement:** active participation and collaboration.
- **Diverse perspectives:** pairs bring different views, which builds a richer understanding.
- **Formative assessment:** the Share phase shows the instructor what students understand and where to clarify.

**Discuss:** What does the instructor learn in the Share phase that a quiz would not show?

**Do:** Try it now. Question: "What should the navigator do when the driver is stuck?" Think for one minute, pair, then share.

<details><summary>Speaker notes</summary>

Protect the Think phase: hold the pairing until the minute is up. Afterward, ask a few pairs what they learned from the Share phase that a quiz would miss.

</details>

## What the TPS Study Found

[Think-pair-share in a large CS1 class: Does learning really happen?](https://www.researchgate.net/publication/266656934_Think-pair-share_in_a_large_CS1_class_Does_learning_really_happen) (Kothiyal, Murthy and Iyer) studied a CS1 class of over 300 students.

- A quasi-experimental comparison found the TPS group scored significantly higher on a post-test than a lecture group.
- Most students said TPS improved their understanding and engagement.
- It gave the instructor prompt feedback on difficulties, even in a large class.
- The challenges were pairing students up and the noise of pair talk. Overall it was easy to run.

**Discuss:** Which of the challenges would worry you most? How would you handle it?

**Do:** Write one rule that would cut down the noise in a large room.

<details><summary>Speaker notes</summary>

Keep the claim as modest as the study: one course, a quasi-experiment, not random assignment. Ask: what would you want to know before you trusted it?

</details>

## A TPS Example: Sorting

Problem: "Sort the given list of integers using the bubble sort algorithm."

1. Think: students work out their approach alone.
2. Pair: they compare approaches and brainstorm.
3. Share: pairs report, and the instructor leads a talk on the different sorting algorithms and their efficiency.

**Discuss:** How might we incorporate TPS and pair programming into a unit design in computing, and in particular into your lightning talk topic?

**Do:** Write the problem statement you would use for a TPS in your lightning talk topic.

<details><summary>Speaker notes</summary>

Ask what makes a good TPS prompt. Follow up: how could this one be reworded to have more than one defensible answer?

</details>

## Further Reading

- [Cockburn, et al: The Costs and Benefits of Pair Programming](https://web.archive.org/web/20241111155004/https://collaboration.csc.ncsu.edu/laurie/Papers/XPSardinia.PDF)
- [Think-pair-share in a large CS1 class: Does learning really happen?](https://www.researchgate.net/publication/266656934_Think-pair-share_in_a_large_CS1_class_Does_learning_really_happen)
