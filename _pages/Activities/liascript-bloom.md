<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS352/gh-pages/_pages/Activities/liascript-bloom.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->
# Bloom's Taxonomy

Learning goals live or die by their verbs. The verb decides what evidence of learning you can collect, and so what you can assess.

**By the end of today you can:**

- Explain the hierarchy in Bloom's Taxonomy
- Design lessons that engage students at several levels of it
- Write goals with observable verbs at each level

<details><summary>Speaker notes</summary>

A quick transparency note, in the TILT spirit. The purpose is to make you fluent in choosing verbs you can assess. The task is the verb sort and goal writing. The criteria are that each goal names an observable behavior and that your team can defend where each verb sits.

</details>

## How Today Runs

| Part | What your team does |
|---|---|
| The six levels | Match each level to a CS example |
| Sort the verbs | Place 18 verbs into levels, and argue |
| Worked example | Read one goal per level for binary encoding |
| Your goals | Write six goals for a topic of your choice |
| Wrap-up | Choose levels for the first and last lesson of a unit |

**Do:** Form teams of three or four.

<details><summary>Speaker notes</summary>

This works well as a think-pair-share or a POGIL-style exercise. Do not peek at the verb table until your team has committed to its sort.

</details>

## The Six Levels

<a href="https://www.flickr.com/photos/vandycft/29428436431" title="Bloom&#x27;s Taxonomy"><img src="https://live.staticflickr.com/8231/29428436431_c12484fd8c_b.jpg" width="960" height="540" alt="Bloom&#x27;s Taxonomy"/></a>

Bloom's Taxonomy ranks learning objectives by the cognitive skill they need. Reading: [Bloom's Taxonomy](https://cft.vanderbilt.edu/guides-sub-pages/blooms-taxonomy/) from Vanderbilt (image: Vanderbilt Center for Teaching, on [Flickr](https://www.flickr.com/photos/vandycft/29428436431)).

**Discuss:** Consider a lesson on Bloom's Taxonomy. What are examples of questions at each layer that would demonstrate competence with the framework?

**Do:** Name the six levels from the bottom up without looking.

<details><summary>Speaker notes</summary>

Listen for teams that get the order from memory and those that reason it out. Follow up: does the top level mean "best"? Come back to that on the next slides.

</details>

## Remember, Understand, Apply

| Level | Ability | CS example |
|---|---|---|
| Remember | Recall or recognize facts and basic concepts | Memorize the syntax of Python or Java |
| Understand | Explain ideas or concepts | Explain how Quick Sort works |
| Apply | Use information in new situations | Implement a linked list in a new project |

**Discuss:** What does an assessment of each look like? What would a student hand in?

**Do:** Write one more CS example for each level.

<details><summary>Speaker notes</summary>

Ask teams to say what a student would hand in for each level. Follow up: is any of these three a bad level to assess?

</details>

## Analyze, Evaluate, Create

| Level | Ability | CS example |
|---|---|---|
| Analyze | Draw connections among ideas | Compare the time and space complexity of algorithms |
| Evaluate | Justify a decision or course of action | Decide which algorithm suits a task, and defend it |
| Create | Produce new or original work | Design a software system or a novel algorithm |

**Discuss:** Is it better to focus only on one layer of Bloom? Why or why not?

Varying the level of Bloom's Taxonomy in authentic assessment:

1. **Diverse skill development:** target skills from basic recall to creative synthesis.
2. **Holistic understanding:** students understand, apply, analyze, evaluate and create, not only memorize.
3. **Customized learning paths:** instruction and assessment can differ for diverse needs and styles.
4. **Enhanced engagement:** different cognitive levels keep learning stimulating and challenging.
5. **Preparation for real-world challenges:** it mimics the many-sided problems students will meet in their careers.

**Do:** Pick a lab from this course and decide which level it mostly asks for.

<details><summary>Speaker notes</summary>

Ask teams to defend one position on mixing levels. Listen for reasons that name a student, not just a level. Follow up: what would you lose by assessing only the top level?

</details>

## Example Verbs by Level

| Remember | Understand | Apply | Analyze | Evaluate | Create |
|---|---|---|---|---|---|
| Define | Explain | Implement | Compare | Assess | Design |
| List | Describe | Use | Contrast | Critique | Build |
| Name | Interpret | Demonstrate | Distinguish | Judge | Construct |
| Recall | Summarize | Perform | Examine | Justify | Produce |
| Recognize | Paraphrase | Solve | Investigate | Argue | Invent |
| Repeat | Classify | Execute | Differentiate | Appraise | Formulate |
| State | Compare | Construct | Break down | Evaluate | Compose |
| | | | | Validate | Synthesize |

**Arguable: depends on the task.** `Compare` appears under both Understand and Analyze, and `Construct` under both Apply and Create; either level can be right, so read the task before you place them.

**Discuss:** Why might learning goals that say students will "understand" be less effective than these verbs? What are good alternatives, and why?

**Do:** Do not use this table yet. Cover it, and go on to the next slide.

<details><summary>Speaker notes</summary>

This table is your reference for the rest of the course. Ask teams to keep it covered until they commit to their sort.

</details>

## Part 1: Sort the Verbs

Sort these verbs into the six levels. Some are arguable, and that is the point. When your team debates one, record why: often the level depends on the task and not on the verb.

> trace &nbsp;•&nbsp; debug &nbsp;•&nbsp; define &nbsp;•&nbsp; refactor &nbsp;•&nbsp; predict &nbsp;•&nbsp; implement &nbsp;•&nbsp; justify &nbsp;•&nbsp; list &nbsp;•&nbsp; compare &nbsp;•&nbsp; design &nbsp;•&nbsp; summarize &nbsp;•&nbsp; test &nbsp;•&nbsp; identify &nbsp;•&nbsp; critique &nbsp;•&nbsp; modify &nbsp;•&nbsp; explain &nbsp;•&nbsp; compose &nbsp;•&nbsp; classify

**Discuss:**

1. Which verbs did your team place instantly, and which caused debate?
2. Pick one debated verb, such as *debug*. Write two classroom tasks that use it at different Bloom levels. What features of the task, not the verb, set the level?
3. Which verbs would be nearly impossible to assess? Where would you place "understand" or "appreciate," and what does that tell you about using them in goals?

**Do:** Commit to your placements, then check them against the table two slides back.

<details><summary>Speaker notes</summary>

Walk around and listen for the arguments. Ask teams to read their reason for one debated verb aloud. Follow up: what changes if the task changes but the verb stays?

</details>

## Part 2: A Worked Example

A middle-school lesson on **binary number encoding**, one goal per level:

| Bloom Level | Verb | Lesson Goal |
|---|---|---|
| Remember | List | Students will be able to **list** the place values of the first eight binary digits. |
| Understand | Explain | Students will be able to **explain** why 8 bits can represent exactly 256 distinct values. |
| Apply | Convert (implement) | Students will be able to **convert** any decimal number from 0-255 into binary. |
| Analyze | Compare | Students will be able to **compare** binary and decimal representations to determine which quantities cause carrying in each. |
| Evaluate | Justify | Students will be able to **justify** a choice of number of bits for a given application (e.g., storing ages vs. world population). |
| Create | Design | Students will be able to **design** their own encoding scheme for a non-numeric domain (e.g., colors or emojis) and document its capacity. |

Notice three properties of each goal. They are your quality criteria:

- It begins "Students will be able to..." followed by an **observable verb**. You could watch or read something and check it.
- The verb's Bloom level matches the **cognitive work** the task actually demands, not just the word chosen.
- The goal implies its own **assessment**: each row tells you what evidence to collect.

**Discuss:** Consider a unit on binary number encoding. What would be a good example of an assessment question or activity that matches each layer?

**Do:** For each row, say what evidence you would collect.

<details><summary>Speaker notes</summary>

Ask teams to read their evidence column aloud. Listen for evidence a student could actually hand in or demonstrate.

</details>

## Part 3: Your Turn

Choose a CS topic your team knows (loops, variables, the internet, sorting, events in Scratch) or, better, the topic of your lightning talk or UbD lesson plan. Using your sorted verbs, write one goal at each of the six levels, in the same table format.

Then trade tables with another team and audit each other's work:

1. Is the verb observable?
2. Does the task truly sit at the claimed level, or is a create-sounding verb attached to a remember-level task?

**Discuss:** Complete the verb sort and goal-writing activity with your team, and prepare to defend your placements.

**Do:** Write the six goals, trade tables and mark each goal pass or revise.

<details><summary>Speaker notes</summary>

Expect the middle levels to be the hardest. If a goal says "create" but the student only fills in a template, say so kindly. The fix is almost always a different verb or a different task.

</details>

## Wrap-Up

**Discuss:**

- Which levels were hardest to write goals for, and why?
- A complete unit rarely needs six goals per lesson. Which levels would you target in the first lesson of your unit, and which in the last? How does this connect to backwards design (UbD)?

**Do:** Keep your verb sort. It becomes a planning tool when you write goals for your UbD Lesson Plan and unit design labs.

<details><summary>Speaker notes</summary>

Ask for a defended answer for the first and last lesson of a real unit. Follow up: if backwards design starts at the end, which goal do you write first?

</details>

## Further Reading

- [Bloom's Taxonomy](https://cft.vanderbilt.edu/guides-sub-pages/blooms-taxonomy/)
- [Feedback in Practice - Research for Teachers](https://web.archive.org/web/20230603081710/https://tanginstitute.andover.edu/files/Feedback-in-Practice.pdf)
- [Feedback in Practice - Research for Teachers](https://web.archive.org/web/20230603081710/https://tanginstitute.andover.edu/files/Feedback-in-Practice.pdf)
