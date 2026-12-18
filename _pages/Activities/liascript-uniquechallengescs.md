<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS352/gh-pages/_pages/Activities/liascript-uniquechallengescs.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->
# Unique Challenges in CS Education

Computing has its own classroom challenges: unforgiving syntax, a huge spread of prior experience, and creative work with many right answers. Good practice from education still applies, but we have to adapt it.

**By the end of today you can:**

- Explain how best practices in education apply to a computer science classroom
- Differentiate instruction and offer multiple entry points into a computing topic
- Provide scaffolding that gradually fades as the learner progresses
- Make a computing classroom more inclusive through pedagogy and partnership

<details><summary>Speaker notes</summary>

Today is a toolbox day. Keep your lightning talk in mind, because you will revise it with something from here.

</details>

## Differentiation

Differentiated instruction tailors pace, materials and assessment to individual students. The creative nature of computing makes it especially useful, because students can enter the same topic in different ways. The article [Achieving a Differentiated Computer Science Classroom](https://www.techsmart.codes/achieving-a-differentiated-computer-science-classroom-an-approach-to-promote-equity/) names the challenges: strict, unforgiving coding, a wide range of coding ability, and students with different educational needs.

**Discuss:** Why is differentiation more urgent when code either runs or does not run?

<details><summary>Speaker notes</summary>

A wrong answer in an essay can still earn partial credit. A missing semicolon earns a wall of red text. That is why the entry point matters.

</details>

## Example: Differentiating Binary Numbers

- **Novices:** encode a name or message with two symbols, such as dots and dashes. Then connect it to 1s and 0s.
- **Some experience:** a short overview, then practice converting between binary and decimal. Add harder problems like binary addition.
- **Very experienced:** teach binary to other students with a presentation or video.
- **Everyone:** coins, coding playing cards, or color-coding 0s and 1s. Pair students to peer teach.

**Do:** Pick algorithms, programming or data structures and write one entry point for a novice and one for an advanced student.

<details><summary>Speaker notes</summary>

Some ideas for the other topics. For algorithms: flowchart templates with steps filled in, or beads and tiles for sequence and repetition. For programming: drag-and-drop snippets, or pair programming where partners explain code to each other. For data structures: diagrams first, or a library shelf as an analogy.

</details>

## Depth of Knowledge Scaffolding

The article avoids tracking students into groups. It uses a whole-class approach with five levels of scaffolding, based on Norman Webb's Depth of Knowledge. Everyone studies the same topic at different depths of support and challenge.

At Scaffolding Level 1, students get starter code with detailed comments. Combined with a code-writing helper called Code Assist, this lets them practice recalling code without memorizing syntax.

**Discuss:** What barrier does precise syntax create, and what would you do about it?

<details><summary>Speaker notes</summary>

The goal is the same concept for everyone, with the typing taken off the plate for those who need it.

</details>

## What Is Scaffolding?

Scaffolding is temporary support that lets students do what they could not do alone, removed gradually as they gain skill. It rests on Vygotsky's Zone of Proximal Development: tasks too hard alone but doable with guidance from a teacher or more capable peer. For beginners, it keeps attention on concepts, not syntax, and builds confidence.

**Do:** Name a time a scaffold helped you learn to program. When did it come off?

<details><summary>Speaker notes</summary>

The fading is the point. A scaffold that never comes off is a crutch.

</details>

## Example: Partial Code

Partial code shows the structure without overwhelming students, and invites them to think about the rest.

```python
def greet(name):
    # TODO: Complete this function to print 'Hello, {name}!'
    pass
```

**Do:** Write one more starter function for a topic you teach. Leave one TODO.

<details><summary>Speaker notes</summary>

Keep the TODO small enough that a beginner can finish it in a minute.

</details>

## Example: Scaffolding a Sort

More support for a first-time group:

```python
def partition(arr, low, high):
    # TODO: Choose a pivot element
    # TODO: Rearrange the elements around the pivot
    # TODO: Return the pivot index
    pass

def quicksort(arr, low, high):
    if low < high:
        # TODO: Call the partition function
        # TODO: Recursively call quicksort on left and right subarrays
    return arr
```

- **Partition:** choose a pivot (for example the last element); put smaller elements left and larger right; return the pivot index.
- **Quicksort:** call partition, then recurse on the left and right subarrays.
- **Testing:** try `[3, 6, 8, 10, 1, 2, 1]`.

For an intermediate group, give less:

```python
def partition(arr, low, high):
    # TODO: Implement the partitioning logic
    return pivot_index

def quicksort(arr, low, high):
    # TODO: Implement the recursive calls
    return arr
```

**Discuss:** How would you adjust the scaffolding up or down for a student who is ahead?

<details><summary>Speaker notes</summary>

Other supports for sorting: pseudocode to translate, a flow chart, one step at a time (merge two sorted lists before the full recursive sort), a worked trace on a small input, a program with bugs to fix, pairing, and code review at check-ins. Give just enough to get started.

</details>

## Inclusive CS Teaching

[Inclusive CS Teaching](https://sites.google.com/view/inclusivecsteaching/home?authuser=0&pli=1) supports students from underrepresented groups, with practical advice such as inclusive language, real-world applications, and student choice. Inclusive Computer Science Pedagogy acknowledges and builds on students' diverse identities. Its sections:

1. **Accessibility:** reading in the content area, UDL, English learners, AccessCSforAll.
2. **Classroom culture:** growth mindset, engagement, community, belonging.
3. **Direct instruction:** guide-on-the-side, flipped classrooms, questioning, online and hybrid teaching.
4. **Structured collaboration:** pair programming, POGIL, project-based and cooperative learning, brainwriting, peer instruction.
5. **Equity:** active recruiting, stereotype threat, unconscious bias and microaggressions, low-SES students, supporting women in CS.
6. **Careers in CS.**

**Do:** Choose the section you know least about and skim it for one idea.

<details><summary>Speaker notes</summary>

Treat this as a reference you come back to, not something to cover in one sitting.

</details>

## Guide to Inclusive Computer Science Education

The [Guide to Inclusive Computer Science Education](https://wpassets.ncwit.org/wp-content/uploads/2019/05/14213356/microsoftguidetoinclusivecomputerscienceeducation.pdf), from Microsoft with TEALS, CSforAll, NCWIT, CSTA and code.org, notes that 58% of new STEM jobs are in computing, yet girls, students of color, students with disabilities and rural students are underrepresented in learning opportunities. Its recommendations:

- **Access:** CS in elementary school and required in middle and high school; selection that does not assume interests or ability; clear prerequisites; models like TEALS co-teaching; inclusion of students with visual impairments or special education needs.
- **Diversity:** enlist administrators, counselors, families and students; invite diverse role models; show that CS careers are creative.
- **Learning space:** diverse visuals, real-world applications, displayed student projects, room design for collaboration, physical accessibility, reliable technology.
- **Instruction:** emphasize multiple solutions, support risk-taking, resist handing out answers, and reward effort.
- **Materials:** teach CS as cumulative; align metrics to curriculum; hands-on learning; feature diverse cultures; avoid stereotypes; build on students' cultural assets; follow UDL; use accessible tools such as Quorum, CodeJumper and Blocks4All; scaffold and fade.

**Do:** Choose one inclusivity recommendation and revise your lightning talk to incorporate it.

<details><summary>Speaker notes</summary>

Be specific in the revision. Say which slide changes, and how.

</details>

## CSTA: 12 Pedagogical Principles

<img src="https://lh4.googleusercontent.com/7W5OL13lmW7y9RnSBPZm726UZ27JHAJ36X45cbi0XwYX-IVAObBYJJZrNTM_B2XNsiDEOHm7ws7nccVUgiNwjVSKO76P9xTU2VGsAXJlrjunpAAjo1O_8GDtOPLIhvjWq3u5wVT2" alt="12 Pedagogical Principles from CSTA">

From [Reflecting on Computer Science Pedagogy](https://csteachers.org/Stories/reflecting-on-computer-science-pedagogy) (also [Promoting Effective Computing Pedagogy](https://teachcomputing.org/pedagogy)):

1. **Lead with concepts:** glossaries, concept maps, regular recall.
2. **Work together:** pair programming, peer instruction, structured group tasks.
3. **Get hands-on:** physical computing and making.
4. **Unplug, unpack, repack:** unpack complex terms in unplugged contexts, then repack, using semantic waves.
5. **Model everything:** worked examples and live coding, such as debugging.
6. **Foster program comprehension:** debugging, tracing, Parson's Problems.
7. **Create projects:** design and evaluate against criteria.
8. **Add variety:** from highly structured to exploratory tasks.
9. **Challenge misconceptions:** formative questions, concept maps, peer instruction, quizzes.
10. **Make concrete:** examples, analogies, stories, links to other subjects.
11. **Structure lessons:** PRIMM (Predict, Run, Investigate, Modify, Make) and Use-Modify-Create.
12. **Read and explore code first:** reading builds the ability to write.

**Do:** Choose one principle and revise your lightning talk to incorporate it. Then, for your take-home question, provide multiple entry points, scaffolding or differentiation across learner experiences.

<details><summary>Speaker notes</summary>

Pick a principle you did not already use. Revising with something new teaches more than polishing something familiar.

</details>

## Reading

- Achieving a Differentiated Computer Science Classroom: https://www.techsmart.codes/achieving-a-differentiated-computer-science-classroom-an-approach-to-promote-equity/
- Guide to Inclusive Computer Science Education: https://wpassets.ncwit.org/wp-content/uploads/2019/05/14213356/microsoftguidetoinclusivecomputerscienceeducation.pdf
- Inclusive CS Teaching: https://sites.google.com/view/inclusivecsteaching/home?authuser=0&pli=1
- Promoting Effective Computing Pedagogy from the National Centre for Computing Education: https://teachcomputing.org/pedagogy
- CSTA: Reflecting on Computer Science Pedagogy - 12 Pedagogical Principles: https://csteachers.org/Stories/reflecting-on-computer-science-pedagogy
