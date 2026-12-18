<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS352/gh-pages/_pages/Activities/liascript-csunitdesign.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->
# Computer Science Unit Design

A unit is a short series of lessons built around one set of goals. Today we read a sample unit on writing and calling methods in Java, then build the habits that make a unit work: a clear plan, varied activities and code reading before code writing.

**By the end of today you can:**

- Design a unit according to the UbD framework
- Develop a unit of lessons that uses several modalities, such as kinesthetic and POGIL
- Synthesize multiple modalities for Universal Design for Learning

<details><summary>Speaker notes</summary>

We have the UbD template, and we have a menu of activity types. Today they meet in one worked unit. Read it as a model, then adapt your own lightning talk topic into the same shape.

</details>

## How Today Runs

| Part | What your team does |
|---|---|
| Unit plan | Read the UbD template for methods in Java |
| Rubric | Check what the criteria ask for |
| Lesson activities | Compare four activity types |
| PRIMM | Walk through a worked lesson on a buggy loop |
| Reading code | Try a guided code-reading protocol |
| Systems | Meet two resources for systems units |

**Do:** Open your lightning talk topic. You will adapt it into a unit plan at the end.

<details><summary>Speaker notes</summary>

Keep your own topic open next to this one. Each slide has something you can borrow.

</details>

## Stage 1: Desired Results

Unit: Writing and Calling Methods in Java (adapted from the [UbD Template 2.0](https://jaymctighe.com/downloads/UbD_Template_2.docx)).

- **Established goals:** write simple methods that perform specific tasks, and call them to run the code.
- **Transfer:** students independently write and call methods in Java, using parameter passing by value and by reference.
- **Understandings:** methods let us reuse and modularize code, have a specific syntax, run when called, can return values, and take arguments that change their behavior.
- **Essential questions:** How do methods help us organize and reuse code? What are the parts of a method declaration? How do you call a method? How does `return` send values back? What is the difference between pass-by-value and pass-by-reference arguments?
- **Knowledge:** the parts of a declaration (access modifier, return type, name, parameters, body), how to extract code into methods, and whether a parameter is passed by value or by reference.
- **Skills:** writing void and value-returning methods, and calling them correctly.

**Discuss:** Which understanding is the hardest to assess? Why?

**Do:** Write one essential question for your own unit.

<details><summary>Speaker notes</summary>

Notice that each essential question has more than one right level of answer. A first grader and a graduate student could both answer "why use a method?" differently. That is the point.

</details>

## Stage 2 and Stage 3: Evidence and Learning Plan

**Performance tasks:**

- Coding activities: writing methods, calling them, handling returns
- A program that uses custom methods to repeat code
- A simple class with methods that models something, such as a bank account

**Other evidence:** a short-answer quiz, rubrics for activities and the project, teacher observation, worksheets on method parts, and activities that extract logic into methods.

**Learning events:** a lesson on components and syntax, analyzing examples, writing methods with different return types, calling methods, passing arguments, extracting reusable methods, modeling objects, and peer code review.

**Scaffolds:** syntax templates and method signatures, commented examples, pair programming and peer feedback, small tasks before the complex project, and rubrics that state expectations.

**Discuss:** In what ways could this lesson plan be improved to promote inclusivity and the 12 pedagogical principles?

**Do:** Pick one scaffold and name the student it helps most.

<details><summary>Speaker notes</summary>

Stage 2 comes before Stage 3. We decide what counts as evidence, then we choose the activities. If you find yourself choosing an activity first, back up.

</details>

## The Rubric

| Criteria | Weight | Full credit looks like |
|---|---|---|
| Passing by value | 10% | Passes primitive types by value correctly and can explain it |
| Passing by reference | 10% | Passes objects by reference correctly and can explain it |
| Value versus reference | 10% | Distinguishes them with accurate examples |
| Void methods | 10% | Declares and implements them with proper syntax |
| Methods with return values | 10% | Correct return type and `return` statement |
| Parameter list | 5% | Proper types and names, following best practice |
| Calling syntax | 10% | Arguments match the parameter list |
| Return values | 10% | Handles and uses them properly |
| Error handling | 5% | Handles problems such as null references |
| Code style | 10% | Indentation, naming and readability |
| Documentation | 10% | Comments and JavaDoc state each method's purpose |

Each row has three levels: Excellent (3-4 points), Good (2-3 points) and Needs Improvement (0-1 points).

**Discuss:** Which row would you weight more heavily for a first lesson on methods? Which would you drop?

**Do:** Write the "Good" level for one row.

<details><summary>Speaker notes</summary>

A rubric is part of the lesson, because students can use it while they work. Share it before the project, not after.

</details>

## Four Lesson Activities

- **POGIL:** give students a Java program with methods. In small groups they identify declarations, calls, parameters and return values, and then explain on a guided worksheet.
- **CS Unplugged:** two lines of students face each other. One line is the "calling" methods and calls out a name and parameters. The other line acts out the body and returns a value. Swap roles.
- **Pair programming:** one student writes the declaration from a specification while the other writes the body. Then they swap computers and call each other's methods in a test program.
- **Programming task:** a Java program for statistics on a list of numbers, with `getNumbers()`, `findSum()`, `findAverage()`, `findMax()` and `printResults()`, all called from `main()`.

**Discuss:** Which modality does each activity use? Which UDL checkpoint does it serve?

**Do:** Assign one of the four activities to one lesson in your unit.

<details><summary>Speaker notes</summary>

The unplugged activity works for students who learn by moving. The pair activity works for those who learn by talking. The task gives everyone the same final check.

</details>

## A Pair Programming Lesson: 45 to 60 Minutes

**Objective:** reinforce function declarations and bodies by writing and calling functions from specifications, in pairs.

**Materials:** computers with a programming environment, function specifications and a test program template, both prepared by you.

1. **Introduction (5 min):** why functions matter, and the shape of a header and a body.
2. **Pairing up (5 min):** pair students with someone new.
3. **Writing (20 min):** one writes the declaration and one writes the body. They talk through the syntax before coding.
4. **Role switch and review (10 min):** swap roles and give each other feedback.
5. **Test program (10 min):** switch computers, add calls to the partner's functions and troubleshoot.
6. **Discussion (5 min):** what worked, what was hard, and how pairs catch errors.

Optional extension: more specifications as homework.

**Discuss:** What would you change for a class of students who have never paired before?

**Do:** Put your own lesson on a timeline like this.

<details><summary>Speaker notes</summary>

Notice the timings. A lesson with minutes next to each step is much easier to teach than a list. Plan for the first run to take longer.

</details>

## PRIMM: Read Code Before Writing It

PRIMM (Sue Sentance and colleagues; see the [PRIMM portal](https://primmportal.com/)) has five phases:

1. **Predict:** study a program before running it and say what it will do.
2. **Run:** run it and compare. A wrong prediction is the moment of learning, and it is low stakes because students did not write the code.
3. **Investigate:** guided questions, such as tracing variables and annotating lines. This is like the explore-a-model phase of POGIL.
4. **Modify:** make small, scaffolded changes.
5. **Make:** write a new program with the same ideas in a new context.

It separates comprehension (lower Bloom levels) from creation (higher ones). Shared starter code also removes the blank-page problem, so students who have never seen code at home start in the same place as the rest.

**Discuss:** Which phase would be hardest to keep short? Why?

**Do:** Match each phase to a Bloom level.

<details><summary>Speaker notes</summary>

Make your first lesson in any new construct a PRIMM lesson, and make later lessons more open-ended Makes.

</details>

## PRIMM Example: A Buggy Loop

Goal: students will be able to explain and correct an off-by-one error in an accumulator loop. Do not run this yet.

<!-- run: id=cs352-activity-csunitdesign-1 viz=env -->
```python
# This program should add up the numbers 1 through 5
# and print 15. Does it?
total = 0
for i in range(5):
    total = total + i
print("The sum is", total)
```
[Visualize this example](https://billjr99.github.io/Ursinus-CS352/viz/#cs352-activity-csunitdesign-1) <!-- code-viz link -->

- **Predict (5 min, pairs):** "Write down exactly what this program will print."
- **Run (5 min):** run it and compare.
- **Investigate (15 min, pairs):** make a table of `i` and `total` on each pass. What values does `range(5)` produce? Try `print(list(range(5)))`. Which numbers from 1 to 5 were never added, and which extra number was? Explain in one sentence why the answer was not 15.
- **Modify (10 min):** make it print 15. There are at least two fixes. Then sum 1 through `n` for a user-entered `n`, and print a running total on each pass.
- **Make (10 min and homework):** write a new accumulator loop for a different purpose, such as the cost of a shopping list, or how many words in a sentence are longer than four letters.

**Discuss:** What do most students predict, and why?

**Do:** Predict, run, and fill in the trace table.

<details><summary>Speaker notes</summary>

The table is your formative check. The Make program is the summative artifact. An exit ticket asks students to explain an off-by-one error to a friend, and that tests transfer.

</details>

## Guided Reading Protocols for Code

Reading a program is literacy. Elementary guided reading adapts well, and it fits the Predict and Investigate phases.

**Protocol 1: small-group guided reading (15 to 20 min, 3 to 5 students, a program slightly above what they could write).**

1. **Picture walk:** skim the shape. How long is it? What is imported? What functions exist? Each student offers one observation and one prediction.
2. **Whisper trace:** each traces quietly, circles each variable at first use, draws an arrow for each call, and marks "?" on any line they cannot explain.
3. **Strategy check:** the teacher prompts with strategies, not answers: "What does the program know at this line?" "Read that loop again - what changes each time?"
4. **Retell:** the group writes a plain-language paragraph retelling the program, then compares it to the real output.
5. **Extension:** each student poses a "what if we changed..." question.

**Protocol 2: choral read-aloud (5 to 10 min, whole class).** Read a short program aloud as the computer, with the class echoing: "total GETS zero. FOR EACH i IN zero-one-two-three-four: total GETS total plus i." It builds a shared oral vocabulary and gives an auditory way in.

**Discuss:** Which students would these protocols help most?

**Do:** Try Protocol 2 on the loop from the last slide.

<details><summary>Speaker notes</summary>

Schedule Protocol 2 as a warm-up in early lessons and Protocol 1 as a station during Investigate and Modify. Your unit then teaches reading before it assesses writing.

</details>

## Systems Pedagogy

Most K-12 CS units teach programming, but systems (operating systems, networks, architecture) deserve units too. Students cannot always "run" a system to explore it, so the design choices differ.

- [Systems Pedagogy Working Notes](https://docs.google.com/document/d/1tZO0V8_jN6jCslezGtRfCMMsn2_afL7sMDJBXGF3Ets/edit?tab=t.0#heading=h.rt1uaxjz1k7l): strategies for teaching systems topics. Use at UbD Stage 3.
- [Systems Worksheets (hscompsci/sys-worksheets)](https://github.com/hscompsci/sys-worksheets): guided worksheets for high-school systems topics. They play the role of Investigate-phase materials.

**Discuss:** Adapt your lightning talk topic into a unit plan with lessons, using the template. Which Stage 3 strategy would you borrow?

**Do:** Pick one strategy from the notes and adapt it into a lesson on how the internet delivers a web page to a middle-school audience. Or take one worksheet and name its implied Stage 1 goals and the Stage 2 evidence.

<details><summary>Speaker notes</summary>

This is the start of your unit plan. You will bring it back as part of the unit design lab.

</details>

## Further Reading

- [Balanced CS Instruction from the CSTA](https://docs.google.com/document/d/1rW3_m82FV4F2p1RTixIIUK_P-oysMqGDJ4RU9lO_m8s/edit)
- [PRIMM: Predict-Run-Investigate-Modify-Make (Sentance)](https://primmportal.com/)
- [Systems Pedagogy Working Notes](https://docs.google.com/document/d/1tZO0V8_jN6jCslezGtRfCMMsn2_afL7sMDJBXGF3Ets/edit?tab=t.0#heading=h.rt1uaxjz1k7l)
- [Systems Worksheets (hscompsci/sys-worksheets)](https://github.com/hscompsci/sys-worksheets)
