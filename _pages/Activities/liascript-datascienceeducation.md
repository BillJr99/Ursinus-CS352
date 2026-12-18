<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS352/gh-pages/_pages/Activities/liascript-datascienceeducation.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->
# Teaching Data Science

Data literacy is the ability to ask questions of data, explore it, and make honest claims about it. It belongs next to computational thinking in K-12, and it shows up across subjects: census data in social studies, sensor data in science, survey data in health class.

**By the end of today you can:**

- Design dataset-driven lessons in which students ask and answer questions with real data
- Use CODAP and Tuva to prototype a data investigation
- Evaluate data science curricula for fit across grade bands and disciplines

<details><summary>Speaker notes</summary>

As with our other lessons, this one is transparent. The purpose is to prepare you to design a dataset-driven lesson. The task is the CODAP investigation and the curriculum review. The criteria are the three goals. And the investigation has several ways in: a visual tool, a code-based curriculum and a discussion with no computer.

</details>

## How Today Runs

| Part | What your team does |
|---|---|
| Lesson design | Learn four rules for a dataset-driven lesson |
| CODAP | Ask, explore, analyze and communicate |
| Tuva | Compare a second tool |
| Resources | Review curricula to adapt |
| Practice | Sketch a data lesson for a non-CS subject |

**Do:** Open [CODAP](https://codap.concord.org/) in a browser. No account is needed.

<details><summary>Speaker notes</summary>

Students start with a question and pick up the tools as they need them. That is the same guided inquiry we use in POGIL.

</details>

## Design a Dataset-Driven Lesson

Start from a question about data students care about, then teach the tools as the question demands them.

- **Choose data with a story:** local weather, lunch menus, sports statistics or a class survey. Culturally relevant data lets students bring their own expertise.
- **Plan the data moves:** filtering, grouping, summarizing, calculating new attributes and merging. Scaffold only the ones the lesson needs.
- **Design for claims, not charts:** the product is an evidence-backed claim with limitations.
- **Mind the people in the data:** for data about people, ask who collected it, who is missing, and who could be harmed by a careless conclusion.

**Discuss:**

- How is a data investigation lesson different from a programming lesson or a statistics lesson? What belongs to each?
- What makes a dataset a good teaching dataset for a particular grade band?

**Do:** Name a dataset with a story for a grade band of your choice.

<details><summary>Speaker notes</summary>

A claim with a limitation is a great authentic assessment, because it reaches analyze, evaluate and create in Bloom's taxonomy.

</details>

## Hands-On: A Data Investigation in CODAP

Open [CODAP](https://codap.concord.org/). Click "Try CODAP," then open an example document such as *Mammals*. With your team, work through the whole cycle:

1. **Ask:** pose a question the dataset might answer, such as "do larger mammals live longer?"
2. **Explore:** drag attributes onto a graph. Try at least two pairings.
3. **Analyze:** add a movable line or a grouping. What pattern, or lack of one, do you see?
4. **Communicate:** write a one-sentence claim your graph supports, and one limitation of it.

**Discuss:** What did CODAP make easy that a spreadsheet would make hard for a 6th grader, and the reverse?

**Do:** Complete all four steps and write the claim and its limitation.

<details><summary>Speaker notes</summary>

CODAP is free, runs in a browser, needs no login and no programming, and suits grades 5 to 14. For a stretch, import a CSV of your own town's weather history so students investigate their own community.

</details>

## What Moves Did You Make?

**Discuss:**

- Which data moves did your team perform (filtering, grouping, summarizing, calculating, merging)? Where would a novice get stuck?
- How would you scaffold this investigation for a student who has never seen a scatter plot? How does that connect to multiple means of representation in UDL?
- Rewrite your investigation question at each level of Bloom's taxonomy, from recalling a value in the table to creating a new investigation.

**Do:** Label each step of your investigation with its data move. A move you never taught but expect students to perform is a scaffolding gap.

<details><summary>Speaker notes</summary>

Naming the moves gives you verbs you can assess. It also tells you the order to teach them in.

</details>

## Compare: Tuva

Now try the same dataset exploration in [Tuva](https://tuvalabs.com/) if your team has time. Tuva offers hundreds of curated real-world datasets with visualization tools and teacher supports. Tuva Jr targets elementary learners with simpler plots and prompts.

**Discuss:** Compare the two tools. Which would you choose for elementary students (consider Tuva Jr), and which for high school?

**Do:** For your service learning project, pick one Tuva dataset and sketch a three-act lesson (notice and wonder, investigate, claim) for two grade bands.

<details><summary>Speaker notes</summary>

Use Tuva when you want vetted, standards-aligned data with supports instead of finding your own. Tuva Jr is one of the few good options for K-5.

</details>

## Beyond CS and Math

**Discuss:**

- How can data science lessons connect to disciplines beyond CS and math, such as social studies, biology or physical education?
- What equity considerations arise when choosing datasets about people?

**Do:** In pairs, ideally one CS student and one Education student, choose a non-CS subject and sketch a one-lesson investigation. Name the dataset, the driving question, the data moves and the claim.

<details><summary>Speaker notes</summary>

Swap sketches with another pair and give feedback using the 12 pedagogical principles. Which does the lesson show, and which one addition would help most?

</details>

## Curricula to Adapt

Review each with our usual lenses: Bloom's for goals, UbD for unit fit and UDL for scaffolding.

- [Project Based R and Python for Data Science](https://djstokes02.github.io/IntroRPython4DS/): a free project-based text with R and Python side by side. For students ready to move from CODAP to code. Try having advanced students redo a CODAP investigation in code.
- [Data Science Teaching Materials folder](https://drive.google.com/drive/folders/1Y525XUtXPWd_bKSGTkjj2VP4d4Khy20t?_hsmi=369932214): a library to browse after your goals are fixed. Pick one artifact and frame it in the UbD template.
- Data Moves (Harding) (link no longer available): notebooks organized around the moves analysts make on data.

**Discuss:** What belongs in a K-12 data science strand that is not already in the math or CS standards? Where should it live?

**Do:** Choose one resource and name its transfer goal.

<details><summary>Speaker notes</summary>

Do not choose activities first. Stage 3 of UbD comes last. Fix your goals, then browse.

</details>

## Further Reading

- Data Moves (Harding) (link no longer available)
- [Data Science Teaching Materials](https://drive.google.com/drive/folders/1Y525XUtXPWd_bKSGTkjj2VP4d4Khy20t?_hsmi=369932214)
- [Project Based R and Python for Data Science (Stokes)](https://djstokes02.github.io/IntroRPython4DS/)
- [CODAP: Common Online Data Analysis Platform](https://codap.concord.org/)
- [Tuva: Data Literacy for Grades K-12 (and Tuva Jr)](https://tuvalabs.com/)
