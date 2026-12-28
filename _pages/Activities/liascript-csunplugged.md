<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS352/gh-pages/_pages/Activities/liascript-csunplugged.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->
# CS Unplugged

We can teach computing with no computer at all. Today we use movement, cards and string to act out algorithms, and then plan an unplugged activity for your own topic.

**By the end of today you can:**

- Design lessons that explore computing concepts without computing technology
- Name the benefits and strategies of kinesthetic learning
- Run an unplugged activity that builds a protocol step by step

<details><summary>Speaker notes</summary>

Unplugged does not mean unrigorous. Students still reason about the same ideas, and they usually remember them better because they did something physical.

</details>

## How Today Runs

| Part | What your team does |
|---|---|
| Kinesthetics | Compare four benefits and four strategies |
| Examples | Match each activity to a concept |
| Reliable transport | Act out TCP with notes and a router |
| Your topic | Brainstorm and choose one activity |

**Do:** Form teams of four or five. You need one person to be a router later.

<details><summary>Speaker notes</summary>

We will do the reliable transport activity for real, so stay in your teams.

</details>

## Why Kinesthetic Learning?

1. **Engagement:** movement keeps students focused and motivated.
2. **Hands-on experience:** acting out an algorithm or handling objects makes an abstract idea easier to see.
3. **Retention:** using touch and movement as well as sight helps memory.
4. **Active problem solving:** students plan and carry out movements that mirror the steps of a computation, which builds computational thinking.

**Discuss:** Which of these have you felt as a student? Which would be hardest to get in a lecture?

**Do:** Write one concept from this course you could teach by moving.

<details><summary>Speaker notes</summary>

I do not want to oversell the retention claim. The reasonable version is that engaging more senses helps. Look for your own evidence in the activities below.

</details>

## Four Strategies

1. **Role-playing:** students act out an algorithm, such as lining up to run a sorting algorithm.
2. **Physical manipulation:** cards or tokens stand for data or variables, for binary numbers or sorting.
3. **Dance and movement:** a choreography represents a concept, such as moving between points to traverse a graph.
4. **Interactive games:** movement teaches coding, such as programming a "human robot" with instructions to move around a room.

**Discuss:** Which strategy suits a quiet class? Which suits a crowded room?

**Do:** Pick a strategy and name one concept in your lightning talk topic that fits it.

<details><summary>Speaker notes</summary>

Think about the room and the students. A strategy that works with twelve students may fail with thirty. Have a seated version ready.

</details>

## Unplugged Activities to Know

| Concept | What students do |
|---|---|
| Binary numbers | Play games with cards that have bits printed on them, such as [code.org Flippy Do](https://studio.code.org/s/csp1-2022/lessons/4) |
| Sorting networks | Stand in a line holding numbers, and swap places as the algorithm requires |
| Graph coloring | Color vertices with pencils so no neighbors match |
| Minimal spanning trees | Pass messages as computers to find the cheapest connections |
| Routing and deadlock | Model a network with string and wooden blocks |
| Error detection | Send messages across the room and add parity bits |
| Image representation | Use grids of squares to explore color depth and compression |
| Encryption | The ["Kid Crypto"](https://raw.githubusercontent.com/uccser/cs-unplugged-classic/90578e4130f6ee9e53e20d551dec7512ad48296b/static/documents/activities/public-key-encryption/unplugged-18-public_key_encryption_0.pdf) activity in the [CS Unplugged Book](https://raw.githubusercontent.com/uccser/cs-unplugged-classic/90578e4130f6ee9e53e20d551dec7512ad48296b/static/documents/books/english/CSUnplugged_OS_2015_v3.1.pdf) |
| Finite automata | The ["Treasure Hunt"](https://raw.githubusercontent.com/uccser/cs-unplugged-classic/90578e4130f6ee9e53e20d551dec7512ad48296b/static/documents/activities/finite-state-automata/unplugged-11-finite_state_automata-original.pdf) activity: draw a path to treasure with states and transitions |

**Discuss:** Which of these have you already seen in a class? Which concept would you add?

**Do:** Choose one and say what the students should know afterward.

<details><summary>Speaker notes</summary>

For the sorting network, one student is the comparator. They compare the first two students, swap if needed, and go down the line, repeating until a full pass has no swaps. The class has just run an insertion-style sort with their bodies. Resources: the CS Unplugged book and the [NCWIT activities](https://ncwit.org/resource/unplugged/).

</details>

## Act It Out: Reliable Transport and TCP

1. Make groups of network nodes, with one student as the router.
2. Nodes pass notes (packets) through the router. The router sometimes loses or alters a packet on purpose.
3. Run it. What breaks?

**Discuss:** What would the nodes need to add so lost packets are noticed? What would they need so altered packets are noticed?

**Do:** Run the activity, then add sequence numbers, acknowledgments and parity bits one at a time, and rerun with different loss rates.

<details><summary>Speaker notes</summary>

Listen for teams who notice a gap before you point to it. Ask: how did you know a packet was missing? What did the receiver have to say back? Add one scenario at a time (loss only, then alteration only, then both) and vary the rate. At the end, ask teams to name which classroom idea they just rebuilt from scratch.

</details>

## Plan Your Activity

**Discuss:** Brainstorm a series of unplugged activities for your lightning talk topic. Share with your small group, and choose one activity to design and share with the class.

**Do:** Write the concept, the roles, the materials and one question you will ask at the end.

<details><summary>Speaker notes</summary>

Keep the plan to one page. If it takes more than a page to explain, simplify it.

</details>

## Further Reading

- [CS Unplugged Book](https://raw.githubusercontent.com/uccser/cs-unplugged-classic/90578e4130f6ee9e53e20d551dec7512ad48296b/static/documents/books/english/CSUnplugged_OS_2015_v3.1.pdf)
- [CS Unplugged Activities from NCWIT](https://ncwit.org/resource/unplugged/)
