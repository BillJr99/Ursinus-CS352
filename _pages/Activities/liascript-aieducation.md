<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS352/gh-pages/_pages/Activities/liascript-aieducation.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->
# Teaching AI in K-12

AI is part of every K-12 student's day, from recommendations to voice assistants to chatbots. Teaching *about* AI (how it works, what it can and cannot do, and how it affects people) is becoming as basic as teaching programming.

**By the end of today you can:**

- Explain the AI4K12 "Five Big Ideas in AI" as a frame for K-12 AI lessons
- Design an unplugged or tool-based AI activity for a target grade band
- Evaluate AI teaching tools and curricula for pedagogical fit, equity and accessibility

<details><summary>Speaker notes</summary>

This page is transparent in the TILT sense we saw with [rubrics and contract grading](https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS352/gh-pages/_pages/Activities/liascript-rubriccontract.md): the purpose is to prepare you to design an AI lesson, the task is the activities today, and the criteria are the three goals above. Ask: where do you see each of the three on this slide?

</details>

## How Today Runs

| Part | What your team does |
|---|---|
| Five Big Ideas | Match each idea to technology students already use |
| Machine Learning for Kids | Collect, train, test and reflect |
| Unplugged | Compress an image by hand |
| Curricula | Evaluate one ready-made resource |
| Educator preparation | Suggest one change to this course |

**Do:** Move to your team and pick a grade band: K-2, 3-5, 6-8 or 9-12.

<details><summary>Speaker notes</summary>

Keep your grade band in mind all period. Every tool today either fits it or does not, and that is the real judgment.

</details>

## The Five Big Ideas

The [AI4K12 initiative](https://ai4k12.org/) (AAAI and CSTA) gives national guidelines for K-12 AI. It has grade-band charts (K-2, 3-5, 6-8, 9-12) for each idea.

<div align="center">
<iframe title="AI4K12 Five Big Ideas in AI poster (PDF)" src="https://ai4k12.org/wp-content/uploads/AI4K12_Five_Big_Ideas_Poster_v2.pdf" width="100%" height="500px"></iframe>
<br>
<a href="https://ai4k12.org/wp-content/uploads/AI4K12_Five_Big_Ideas_Poster_v2.pdf">Open the poster as a PDF</a><br>
The AI4K12 initiative organizes all of K-12 AI education around Five Big Ideas: (1) Perception, (2) Representation and Reasoning, (3) Learning, (4) Natural Interaction, and (5) Societal Impact.
</div>

1. **Perception:** computers perceive the world using sensors.
2. **Representation and Reasoning:** agents keep representations of the world and reason with them.
3. **Learning:** computers can learn from data.
4. **Natural Interaction:** agents need many kinds of knowledge to interact naturally with people.
5. **Societal Impact:** AI can affect society in good and bad ways.

**Discuss:**

- For each of the Five Big Ideas, name one everyday technology a K-12 student already uses that illustrates it.
- The Big Ideas are deliberately not tied to any programming language or tool. Why might the AI4K12 working group have made that choice, and how does it echo the Understanding by Design approach we studied earlier?

**Do:** Choose one Big Idea and one grade band, and read that cell of the progression chart.

<details><summary>Speaker notes</summary>

Connect this to Understanding by Design Stage 1: ask which part of the framework the Big Ideas play. Listen for "established goals." Follow up: what would you highlight on the chart before writing a lesson?

</details>

## What Can a Grade Band Do?

**Discuss:**

- Using the grade band charts for your Big Idea, what should a student at that level be able to do?
- What would be developmentally inappropriate to expect?
- Where does "Societal Impact" show up in the other four Big Ideas? Should ethics be a separate lesson or woven throughout? Defend your position.

**Do:** Write one "can do" and one "too much" statement for your cell.

<details><summary>Speaker notes</summary>

Ask for a position on the ethics question, not a summary. Follow up: what does each choice cost?

</details>

## Machine Learning for Kids

[Machine Learning for Kids](https://machinelearningforkids.co.uk/#!/projects) is a free web tool by Dale Lane. Students train text, image, number and sound classifiers, then use the models in Scratch, Python or App Inventor. It suits roughly grade 3 and up, and it ships with worksheets and lesson plans.

Train your own model - no programming experience required! Follow this flow with your team:

1. **Collect:** Create a project to recognize text as "compliments" or "insults." As a team, write 10-15 training examples of each.
2. **Train:** Train the model on your examples.
3. **Test:** Try phrases that were NOT in your training data, including sarcasm, slang and neutral statements.
4. **Reflect:** Where is the model confidently wrong? What is missing from your training data?

**Discuss:** Train a text or image classifier. Where did your model succeed and fail, and how would you turn that failure into a teachable moment?

**Do:** Run all four steps and write down the three phrases that fooled your model.

<details><summary>Speaker notes</summary>

Run this as a whole-class activity first (about 15 minutes). Ask teams which Big Ideas they touched. If time allows, ask what a pair could build in Scratch with the trained model.

</details>

## What the Model Learned

**Discuss:**

- What happened when you tested a sarcastic phrase or a phrase in another language? What does this reveal about how the model "learned"?
- How do the size and diversity of your training data affect the model? How would you help a 5th grader discover this without telling them?
- This activity follows a discovery arc much like POGIL: explore a model, answer guided questions, construct the concept. Which POGIL roles would you assign, and what would each do?
- What data privacy considerations should a teacher address before students supply training examples in class?
- How is teaching a machine learning lesson different from teaching a traditional programming lesson? What misconceptions might students bring to each?

**Do:** Assign the four POGIL roles to the four steps on the last slide.

<details><summary>Speaker notes</summary>

Listen for misconceptions teams name. Follow up: where did your confidently wrong model make one visible?

</details>

## Unplugged: Image Compression

This [folder of image compression materials](https://drive.google.com/drive/folders/1KhJsf9mWc-33scob4hzFV_9pUQ7EW2G-) supports a hands-on activity. Students encode, compress and rebuild an image by hand. See also our [Pixel Pandemonium POGIL activity](https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS352/gh-pages/_pages/Activities/liascript-pogil.md).

It is an on-ramp to Big Idea 2 (Representation) before machine learning. Students cannot reason about what a model "sees" until they know an image is numbers, and that representations can lose information.

**Discuss:** If a lossy image still looks fine to you, could an AI trained on compressed images make mistakes a human would not notice?

**Discuss:** Which of the Five Big Ideas could you teach without a computer at all?

**Do:** Sketch an unplugged activity for one of the Five Big Ideas, with no computer.

<details><summary>Speaker notes</summary>

Allow about 5 minutes for sketches. Ask a few teams to share. Follow up: what changes if the same activity runs with a computer?

</details>

## Curricula and Guides to Adapt

Review each with the lens from earlier this semester: goals against Bloom, scaffolding against UDL, examples against culturally relevant pedagogy.

- [ISTE/GM Hands-On AI Projects for the Classroom (Elementary)](https://d3btwko586hcvj.cloudfront.net/uploads/pdf/file/522/ISTEGM_AIGuides_Elementary_EN-1706651202.pdf): worked, standards-aligned projects with handouts.
- [MIT Teaching Systems Lab AI + Ethics Guidebook](http://tsl.mit.edu/ai-guidebook): middle-school guidebook that pairs AI concepts with ethics activities.
- [AI for Kids slide deck](https://docs.google.com/presentation/d/1AJ5sfkMVzl_JNnnVeTOnEZD__fe8b7LN_2sPTpFLH44/mobilepresent#slide=id.g2e0877b7850_0_356): an introduction for young learners.
- AI for Literacy (link no longer available): AI taught through reading and language.

**Discuss:** What ethical questions should accompany any K-12 AI lesson, and at what grade band would you introduce each?

**Do:** Pick one resource. Map it to the Five Big Ideas and name one UDL support it has, or lacks.

<details><summary>Speaker notes</summary>

Ask each team which resource they picked and why. Prompts: which fits a fully worked project? Which suits a short ethics closer (the MIT ethical matrix compares stakeholders against values)? Which gives a first lesson multiple means of representation? How could the literacy materials pair with a text classifier?

</details>

## AI in Educator Preparation

Teacher preparation must now cover three things: teaching AI content, using AI tools responsibly in planning and assessment, and setting classroom policies for student AI use.

**Discuss:** Which of the three did your own K-12 experience prepare your teachers for?

**Do:** Bring one concrete suggestion for this course, or for a teacher preparation program, to share with the class.

<details><summary>Speaker notes</summary>

Collect the suggestions. This course is a candidate for changes too.

</details>

## Further Reading

- [AI4K12: The Five Big Ideas in Artificial Intelligence](https://ai4k12.org/)
- [MIT Teaching Systems Lab: An Ethics of Artificial Intelligence Curriculum Guidebook](http://tsl.mit.edu/ai-guidebook)
- [Machine Learning for Kids: Worksheets and Projects](https://machinelearningforkids.co.uk/#!/projects)
- [ISTE/GM Hands-On AI Projects for the Classroom (Elementary)](https://d3btwko586hcvj.cloudfront.net/uploads/pdf/file/522/ISTEGM_AIGuides_Elementary_EN-1706651202.pdf)
- [AI for Kids Slide Deck](https://docs.google.com/presentation/d/1AJ5sfkMVzl_JNnnVeTOnEZD__fe8b7LN_2sPTpFLH44/mobilepresent#slide=id.g2e0877b7850_0_356)
- AI for Literacy (link no longer available)
- [Image Compression Activity Materials](https://drive.google.com/drive/folders/1KhJsf9mWc-33scob4hzFV_9pUQ7EW2G-)
