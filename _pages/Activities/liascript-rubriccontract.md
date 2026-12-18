<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS352/gh-pages/_pages/Activities/liascript-rubriccontract.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->
# Rubrics, Contract Grading and TILT

Students should never have to guess what we want from them. Rubrics, grading contracts and the TILT framework are three ways to say it.

**By the end of today you can:**

- Design a rubric that measures individual learning goals across a spectrum
- Design a grading contract that lets students start at multiple entry points for growth
- Make an assignment transparent with purpose, task and criteria

<details><summary>Speaker notes</summary>

Keep one question in mind all day: what do you actually want from me on this assignment? Each of the three tools answers it differently.

</details>

## Why Use a Rubric?

A rubric gives clear criteria and performance levels for judging work. It makes grading more transparent and consistent, and shows students what is expected. It also lets you give specific feedback, and spot patterns across a class so you can adjust your teaching.

**Discuss:** What is the benefit of using a rubric to evaluate student work? Should a rubric be shared with students before the assessment, and why or why not?

**Do:** Recall a rubric you were graded with. Did it help? Say why.

<details><summary>Speaker notes</summary>

Have teams commit to a position on sharing the rubric early, then see whether the TILT slide changes anyone's mind.

</details>

## Designing a Rubric

- **Align criteria to learning objectives.** For code, that might be functionality, code quality and documentation.
- **Limit the criteria.** Three to five on the essentials; more overwhelms students and slows grading.
- **Describe levels concretely.** "Code includes comments for every function" beats "good documentation."
- **Start with three levels,** such as meets, approaches and below expectations. Use four when you need finer distinctions.
- **Match the expectations to the students.** For beginners, weigh process and effort more.
- **Involve students** in saying what quality work looks like.

**Discuss:** How can Bloom's Taxonomy influence the criteria, classifications and descriptions in a rubric?

<details><summary>Speaker notes</summary>

Point back to the Bloom verbs from last time. Levels written with observable verbs are much easier to grade.

</details>

## A Rubric Example

| Criteria | Excellent | Good | Satisfactory | Needs Improvement | Unsatisfactory |
|---|---|---|---|---|---|
| **Code Structure** | Clear, well-organized, properly indented; no nesting issues | Minor indentation problems; one nesting issue | Minor deficiencies; two nesting issues | Needs significant improvement; three nesting issues | Incoherent or no structure; four or more nesting issues |
| **Functionality** | Meets all requirements; correct output on all test cases | Meets most requirements; fails 1 test case | Meets most requirements; fails 2-3 test cases | Fails several requirements; fails 4-5 test cases | Does not run or fails more than 5 test cases |
| **Documentation** | All functions documented | 90% of functions documented | 75% of functions documented | 50% of functions documented | Unclear or under 50% documented |

You score each criterion within the range for its level, and you can explain why you chose that level.

**Discuss:** How might it help to grade students with the same rubric several times during the year?

**Do:** Design a rubric for a class activity on binary number encodings.

<details><summary>Speaker notes</summary>

Count the criteria in each team's rubric. If there are more than five, ask which one they would drop.

</details>

## Contract Grading

In contract grading, students and the instructor agree on learning outcomes and expectations at the start. Elbow and Danielewicz describe a [unilateral grading contract](https://scholarworks.umass.edu/cgi/viewcontent.cgi?article=1002&context=eng_faculty_pubs) that outlines the required work for each grade. It encourages self-reflection and goal setting, and shifts the focus from points to learning. It also needs careful planning, clear communication and ongoing support.

**Discuss:** How might contract grading improve communication of expectations?

<details><summary>Speaker notes</summary>

Students often chase points. A contract lets them chase the work instead, and that is the whole argument for it.

</details>

## Designing a Contract

- Involve students in writing it.
- Tie every item to a course goal. No busywork.
- Give specific expectations and due dates.
- Break big projects into milestones with check-ins.
- Offer choice of topics where you can.
- Allow resubmission, so the iterative process counts.
- Use tiers (A, B, C) with real differences between them, not just pass or fail.
- Ask for student feedback and revise.

| Criteria | A | B | C |
|---|---|---|---|
| **Teamwork** | All members contribute equally; effective communication | Mostly equal contribution; minor communication issues | Unequal contribution; some communication problems |
| **Presentation** | Clear, engaging, professional; all key points | Minor clarity issues; one key point missed | Lacks clarity; two key points missed |
| **Documentation** | All functions documented | 90% documented | 75% documented |
| **Code Quality** | Structured, readable, no errors | Fewer than 3 minor errors | Fewer than 5 minor errors |
| **Innovation** | Highly innovative; creative use of technology | Some creative elements | Standard solution |

**Do:** Design a grading contract for the binary encoding activity.

<details><summary>Speaker notes</summary>

Ask which row a student could not earn by effort alone. That row is a candidate for revision.

</details>

## TILT: Transparency in Learning and Teaching

[TILT](https://tilthighered.com/), developed by Mary-Ann Winkelmes and colleagues, found that making just two assignments per term transparent led to significant gains in academic confidence, sense of belonging and persistence, especially for first-generation, low-income and underrepresented students. A transparent assignment states three things before students begin:

1. **Purpose:** why you are asking, which skills and knowledge it builds, and how it connects to later work.
2. **Task:** what to do and how, with suggested steps and common pitfalls.
3. **Criteria:** what success looks like, with the rubric or contract and ideally an annotated example.

**Discuss:** How do rubrics, grading contracts and TILT each answer a student's question: "what do you actually want from me on this assignment?"

<details><summary>Speaker notes</summary>

Criteria is where rubrics and contracts live. TILT adds the why and the how that novices cannot infer. The activity pages in this course follow it: goals are the purpose, models and questions are the task, and the rubrics on assignment pages are the criteria.

</details>

## Before and After

**Before (opaque):** "Homework 3. Write a Python program that reads a file of temperatures and prints the average, minimum, and maximum. Due Friday. 10 points."

**After (TILTed):** "Homework 3: Weather Station Statistics."

- **Purpose:** Real programs read data from files. You practice file input, accumulator loops (from Unit 2) and defensive programming, which you will use in your final project.
- **Task:** Open `temps.txt`, read one temperature per line, and print the average, minimum and maximum. Start by printing each line, then convert to numbers, then add the statistics one at a time, testing after each. Watch for forgetting to convert strings to floats, assuming the file is non-empty, and dividing by zero. You may work with a partner.
- **Criteria:** Correct statistics on three test files (6 points), graceful handling of an empty file (2 points), descriptive variable names and a comment per function (2 points). See the rubric and an annotated solution to a similar problem (word counts).

**Discuss:** What did the second version give a student who has never seen our expectations?

<details><summary>Speaker notes</summary>

The assignment is the same and just as rigorous. The difference is who gets to know the insider details.

</details>

## Your Turn: TILT an Assignment

Take an assignment you have written (your UbD performance task, a lab you took, or one of mine) and check it:

- **Purpose:** names the skills and the concepts, and connects to something beyond this assignment.
- **Task:** says how to begin, breaks the work into steps, warns about pitfalls, and says what collaboration is allowed.
- **Criteria:** includes the rubric or contract with the assignment, defines success in observable terms (echo your Bloom verbs), and points to an annotated example.
- **Accessibility:** a student who missed class could understand it from the document alone, with no unexplained jargon or idioms.

**Do:** Swap with a partner. Could you complete the assignment, and predict your grade, from the document alone?

<details><summary>Speaker notes</summary>

The swap is the test. If your partner has to ask you a question, the document is missing something.

</details>

## Reading

- A Unilateral Grading Contract to Improve Learning and Teaching: https://scholarworks.umass.edu/cgi/viewcontent.cgi?article=1002&context=eng_faculty_pubs
- Techniques for Using Specifications Grading in Computer Science: https://dl.acm.org/doi/abs/10.5555/3205191.3205226
- TILT Higher Ed: Transparency in Learning and Teaching: https://tilthighered.com/
