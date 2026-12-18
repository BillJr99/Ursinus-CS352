<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS352/gh-pages/_pages/Activities/liascript-accessibility.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->
# Accessibility in CS Education

Accessible design means every student can use the materials, join the activity and show what they know. Today we look at the tools and habits that get us there.

**By the end of today you can:**

- Design a CS lesson with accessibility in mind, in support of the UDL philosophy
- Check a web page with the WCAG guidelines and the WAVE tool
- Name practices that help students with disabilities and neurodiverse students persist in computing

<details><summary>Speaker notes</summary>

We looked at Universal Design for Learning last time. Today is the practical side: what do we actually check, and what do we actually do, before a student ever asks for an accommodation?

</details>

## How Today Runs

| Part | What your team does |
|---|---|
| WCAG | Learn the four principles and three quick fixes |
| WAVE | Scan a page and read the report |
| Practices | Compare three readings on supporting students |
| Models | Discuss two diagrams with your team |
| Wrap-up | Pair a technical check with a teaching strategy |

**Do:** Sit with your team and pick a page from your service learning lesson, or any course page, to scan later.

<details><summary>Speaker notes</summary>

Keep one real page in mind all day. Everything we learn is easier to see on something you built.

</details>

## WCAG: Four Principles

The Web Content Accessibility Guidelines (WCAG), written by the W3C, say content should be **perceivable**, **operable**, **understandable** and **robust** for everyone, including people with disabilities. The full document is at [https://www.w3.org/TR/WCAG21/](https://www.w3.org/TR/WCAG21/).

**Discuss:** Think of a page that was hard for you to use. Which of the four words describes the problem?

**Do:** Write one example for each principle.

<details><summary>Speaker notes</summary>

Perceivable means you can sense it. Operable means you can work it without a mouse, say. Understandable means the words and the layout make sense. Robust means it still works with a screen reader or a different browser. Most of us have hit at least one of these by accident, on a slow phone or in bright sun.

</details>

## Three Quick Fixes

Give images a text description:

```
<img src="image.jpg" alt="Description of the image">
```

Name controls so a screen reader can announce them:

```
<button onClick="doSomething()" aria-label="Perform action">Click Me</button>
```

Label every form field:

```
<label for="name">Name:</label>
<input type="text" id="name" name="name" required>
```

**Discuss:** Why does a screen reader need the `aria-label` when the button already says "Click Me"?

**Do:** Find one image or form field on your chosen page that is missing one of these fixes.

<details><summary>Speaker notes</summary>

Each fix costs a few seconds. The `for` and `id` pair is what ties the label to the field, so a screen reader says "Name" when the student lands on it. Ask the room what the button's visible text would sound like if it were only an icon.

</details>

## The WAVE Tool

WAVE draws errors, alerts and features right on top of a page and gives a report.

1. Go to [https://wave.webaim.org/](https://wave.webaim.org/).
2. Enter the URL of the page to check.
3. Read the report: errors, alerts and features.
4. Fix what it found, then scan again.

**Discuss:** What can a scan tell us, and what can it not tell us?

**Do:** Scan your chosen page and fix one error.

<details><summary>Speaker notes</summary>

A scan audits the artifact. It cannot tell you whether the lesson works for a student who cannot get into the activity. Hold that thought until the last slide.

</details>

## Design for Variety: UDL

The EdWeek article [How to Design Computer Science for Students with Disabilities](https://www.edweek.org/teaching-learning/how-to-design-computer-science-for-students-with-disabilities/2018/10) builds on UDL. Offer:

- **Multiple means of representation:** text, audio and video
- **Multiple means of action and expression:** written, spoken or visual answers
- **Multiple means of engagement:** several ways to get students interested

**Discuss:** Pick one lab you have done. Where did it offer only one way to take in the material or to respond?

**Do:** Add one second option to that lab.

<details><summary>Speaker notes</summary>

Notice that the second option helps more students than the one it was written for. That is the argument for designing ahead of need.

</details>

## Persistence in CS Courses

Plasman studied whether CS career and technical education courses help students with learning disabilities keep going. Strategies from the study:

- Give clear, consistent language support
- Scaffold complex concepts
- Use hands-on, project-based work

Reading: [Plasman, Promoting persistence](https://www.researchgate.net/publication/358630604_Promoting_persistence_Can_computer_science_career_and_technical_education_courses_support_educational_advancement_for_students_with_learning_disabilities).

**Discuss:** Which of the three would be easiest to add to a one-hour lesson? Which would take the most planning?

**Do:** Write one sentence of consistent vocabulary support for a lesson you know.

<details><summary>Speaker notes</summary>

Consistent language matters more than it sounds. If I say "variable," "name" and "label" for the same thing in one hour, I have created three ideas.

</details>

## Ecosystems of Belonging

[Building Ecosystems of Belonging for Neurodiverse Students](https://par.nsf.gov/servlets/purl/10356929) looks at instructor practices and training needs. Practices it supports:

- Clear expectations and communication channels
- Organized, structured materials
- Flexible assessments and assignments

**Discuss:** Which of these does this course already do? Which could it do more of?

**Do:** Write one clear expectation for a lab in your own words.

<details><summary>Speaker notes</summary>

Structure is not rigidity. A predictable layout frees up attention for the actual content. Flexible assessment means the same goal, more than one way to show it.

</details>

## Model: Promoting Accessibility

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 800 600">
<!-- Title -->
<text x="400" y="30" text-anchor="middle" font-size="20" font-weight="bold">Computing for Neurodiverse Students and Students with Disabilities</text>
<!-- Inclusive Design Section -->
<rect x="50" y="60" width="300" height="100" fill="#e6f7ff"/>
<text x="200" y="80" text-anchor="middle" font-weight="bold">Inclusive Design</text>
<text x="200" y="100" text-anchor="middle" font-size="12">
<tspan x="200" dy="15">Applying universal design principles</tspan>
<tspan x="200" dy="15">to create accessible computing environments.</tspan>
</text>
<!-- Assistive Technologies Section -->
<rect x="450" y="60" width="300" height="100" fill="#ffebcc"/>
<text x="600" y="80" text-anchor="middle" font-weight="bold">Assistive Technologies</text>
<text x="600" y="100" text-anchor="middle" font-size="12">
<tspan x="600" dy="15">Integration of tools like screen readers,</tspan>
<tspan x="600" dy="15">alternative input devices, etc.</tspan>
</text>
<!-- Collaboration Section -->
<rect x="50" y="180" width="300" height="100" fill="#d9f7be"/>
<text x="200" y="200" text-anchor="middle" font-weight="bold">Collaboration</text>
<text x="200" y="220" text-anchor="middle" font-size="12">
<tspan x="200" dy="15">Collaboration between special education</tspan>
<tspan x="200" dy="15">professionals and computing educators.</tspan>
</text>
<!-- Barriers & Solutions Section -->
<rect x="450" y="180" width="300" height="100" fill="#ffd1e8"/>
<text x="600" y="200" text-anchor="middle" font-weight="bold">Barriers & Solutions</text>
<text x="600" y="220" text-anchor="middle" font-size="12">
<tspan x="600" dy="15">Identifying and addressing common barriers</tspan>
<tspan x="600" dy="15">faced by neurodiverse students.</tspan>
</text>
</svg>

**Discuss:**

- How can inclusive design principles be applied to create accessible computing environments for neurodiverse students and students with disabilities?
- What are some common barriers faced by neurodiverse students in computing education, and how can educators address these barriers?
- How can assistive technologies be integrated into the computing curriculum to support students with disabilities?
- What role do empathy and understanding play in creating an inclusive computing classroom? Can you provide examples of strategies that promote empathy?
- How can collaboration between special education professionals and computing educators enhance the learning experience for students with diverse needs?

**Do:** Pick one question and answer it in two sentences for your team.

<details><summary>Speaker notes</summary>

These are open questions. I would rather hear a specific classroom example than a definition.

</details>

## Model: Career Pathways to Computing

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1000 700">
<!-- Title -->
<text x="500" y="30" text-anchor="middle" font-size="20" font-weight="bold">Career Pathways to Computing</text>
<!-- Education & Training Section -->
<rect x="50" y="60" width="300" height="120" fill="#e6f7ff"/>
<text x="200" y="90" text-anchor="middle" font-weight="bold">Education & Training</text>
<text x="200" y="110" text-anchor="middle" font-size="12">
<tspan x="200" dy="15">Aligning curricula with industry demands</tspan>
<tspan x="200" dy="15">and fostering growth mindset.</tspan>
</text>
<!-- Diversity & Inclusion Section -->
<rect x="370" y="60" width="300" height="120" fill="#ffebcc"/>
<text x="520" y="90" text-anchor="middle" font-weight="bold">Diversity & Inclusion</text>
<text x="520" y="110" text-anchor="middle" font-size="12">
<tspan x="520" dy="15">Promoting diversity in computing careers</tspan>
<tspan x="520" dy="15">for underrepresented groups.</tspan>
</text>
<!-- Internships & Mentorships Section -->
<rect x="50" y="200" width="300" height="120" fill="#d9f7be"/>
<text x="200" y="230" text-anchor="middle" font-weight="bold">Internships & Mentorships</text>
<text x="200" y="250" text-anchor="middle" font-size="12">
<tspan x="200" dy="15">Role of practical experience in expanding</tspan>
<tspan x="200" dy="15">career pathways.</tspan>
</text>
<!-- Industry Trends Section -->
<rect x="370" y="200" width="300" height="120" fill="#ffd1e8"/>
<text x="520" y="230" text-anchor="middle" font-weight="bold">Industry Trends</text>
<text x="520" y="250" text-anchor="middle" font-size="12">
<tspan x="520" dy="15">Understanding current trends and</tspan>
<tspan x="520" dy="15">future directions in computing.</tspan>
</text>
<!-- Ethical Considerations Section -->
<rect x="50" y="340" width="300" height="120" fill="#ffe7e7"/>
<text x="200" y="370" text-anchor="middle" font-weight="bold">Ethical Considerations</text>
<text x="200" y="390" text-anchor="middle" font-size="12">
<tspan x="200" dy="15">Instilling a sense of responsibility and</tspan>
<tspan x="200" dy="15">ethics in computing professionals.</tspan>
</text>
</svg>

**Discuss:**

- What are the current trends in computing careers, and how can educational institutions align their curricula to meet industry demands?
- How can educators promote diversity and inclusion in computing careers, especially for underrepresented groups such as women, minorities, and individuals with disabilities?
- What role do internships, mentorships, and industry partnerships play in expanding career pathways to computing?
- How can educational institutions foster a growth mindset and resilience in students to prepare them for the rapidly changing landscape of computing careers?
- What are some ethical considerations in computing careers, and how can educators instill a sense of responsibility and ethics in future computing professionals?

**Do:** Pick one question and answer it in two sentences for your team.

<details><summary>Speaker notes</summary>

Same approach as the last slide. Use your service learning lesson as the example if you can.

</details>

## Design Ahead of Need

Two resources move the work earlier:

- [Anticipating Learner Variability](https://www.ithaca.edu/center-faculty-excellence/teaching-learning-strategies/accessibility-and-universal-design-learning/anticipating-learner-variability) (Ithaca College): learner variability is predictable, so design before a request arrives. WAVE audits the artifact. This guide audits the lesson design.
- [Inclusive CS Teaching](https://sites.google.com/view/inclusivecsteaching/home?authuser=0&pli=1): concrete strategies for CS classrooms, useful when a student can perceive the materials but cannot enter the activity.

**Discuss:** WCAG makes content perceivable, operable, understandable and robust. UDL and inclusive teaching do that for learning. Give one example where a lesson could pass a WAVE scan and still exclude a learner. Which strategy above would catch it?

**Do:** Before you deploy your service learning lesson, run both audits and note what each caught that the other missed. Pair one inclusive strategy with one WCAG guideline.

<details><summary>Speaker notes</summary>

Technical accessibility and inclusive teaching are two layers of the same lesson. Neither replaces the other.

</details>

## Further Reading

- [How to Design Computer Science for Students with Disabilities](https://www.edweek.org/teaching-learning/how-to-design-computer-science-for-students-with-disabilities/2018/10)
- [Plasman. Promoting persistence: Can computer science career and technical education courses support educational advancement for students with learning disabilities?](https://www.researchgate.net/publication/358630604_Promoting_persistence_Can_computer_science_career_and_technical_education_courses_support_educational_advancement_for_students_with_learning_disabilities)
- [Building Ecosystems of Belonging for Neurodiverse Students](https://par.nsf.gov/servlets/purl/10356929)
- [WAVE Toolkit](https://wave.webaim.org/)
- [Ithaca College Center for Faculty Excellence: Anticipating Learner Variability](https://www.ithaca.edu/center-faculty-excellence/teaching-learning-strategies/accessibility-and-universal-design-learning/anticipating-learner-variability)
- [Inclusive CS Teaching](https://sites.google.com/view/inclusivecsteaching/home?authuser=0&pli=1)
