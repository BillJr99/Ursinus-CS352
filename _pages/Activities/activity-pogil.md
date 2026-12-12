---
layout: activity
permalink: /Activities/POGIL
title: "CS352: Computer Science Pedagogy - Learning by Discovery: Process Oriented Guided Inquiry Learning in Computer Science (CS-POGIL)"


info:
  goals:
    - To use the POGIL method to teach computing concepts in a way that thoughtfully engages students in small groups
  guidingquestions:
    - "What is the core tenet of POGIL?"    
    - "Take on POGIL roles and follow the example lesson at the bottom of this page."
    - "How does the model provide insight about how to answer each of the guided questions?"
    - "Create a POGIL lesson for converting binary numbers to decimal."
  additional_reading:
    - title: "Hello World Magazine (Raspberry Pi Foundation)"
      link: "https://www.raspberrypi.org/hello-world/"
    - title: "Image Compression Activity Materials"
      link: "https://drive.google.com/drive/folders/1KhJsf9mWc-33scob4hzFV_9pUQ7EW2G-"
  models:
    - model: |
        <div align="center">
        Refer to this class activity called <a href="https://www.billmongan.com/Ursinus-CS173/DrawingCanvas">Pixel Pandemonium</a>, developed by Jeffrey L. Popyack and William M. Mongan.  Assign role cards to each member of your group to discuss and answer the following questions, and prepare to share them with the class.
        <br>
        <iframe src="https://web.archive.org/web/20240813015155/https://www.pogil.org/uploads/attachments/cj54ar2v7005flbx4u5cngrsm-pogillaminatedrolecards-final.pdf" width="100%" height="500px"></iframe>
        </div>
      title: Exploring Compression via Pixel Pandemonium
      questions:
        - "Share the total number of bytes (integers) used to encode the uncompressed and compressed versions of this image.  What is the compression ratio?"
        - "Which image tiles feature the best compression?  What do they have in common?"
        - "Which image tiles feature the worst compression, and why?"
        - "Is this compression lossless?  In other words, can the original data be re-created exactly from only the compressed encoding?"
        - "Do you think it is always necessary to have lossy compression for images and sound?  When might they?  What are some applications that require lossless compression?"
        - "Suppose you had to use the same color in each row and/or column of this image.  What arrangement would provide the best compression, and which would yield the worst?"
        
tags:
  - pogil

---

## Learning by Discovery: Process Oriented Guided Inquiry Learning in Computer Science (CS-POGIL)

Process Oriented Guided Inquiry Learning (POGIL) is an educational approach that promotes active learning and concept development through guided inquiry in small groups. CS-POGIL specifically applies this method to Computer Science education, providing students with opportunities to learn by discovering concepts and solving problems collaboratively.

This report aims to provide an overview of CS-POGIL, including its principles, benefits, and implementation strategies. Key references, including CS-POGIL materials and additional scholarly articles, will be summarized and cited throughout the report.

### CS-POGIL: An Overview

CS-POGIL, short for Computer Science-Process Oriented Guided Inquiry Learning, is an instructional strategy that utilizes active learning and collaborative group work to engage students in the learning process. It is based on the principles of POGIL, which emphasizes the use of guided inquiry activities to develop critical thinking and problem-solving skills in students.

CS-POGIL creates an environment where students actively explore, analyze, and construct their understanding of computer science concepts. By working in groups, students have the opportunity to exchange ideas, ask questions, and learn from each other's perspectives. This not only enhances their learning experience but also promotes teamwork and communication skills.

### CS-POGIL Roles and Role Cards

The CS-POGIL Roles and Role Cards resource provides guidelines for implementing CS-POGIL activities in the classroom. It introduces a set of predefined roles that students can assume during group work to facilitate collaboration and maximize engagement. 
The roles include:

1. Facilitator / Manager
2. Recorder
3. Spokesperson / Presenter
4. Process observer / Strategy Analyst / Reflector

The facilitator encourages group participation and ensures that everyone is actively engaged in the learning process. The recorder takes notes and records the group's findings. The spokesperson presents the group's ideas, solutions, and conclusions to the rest of the class. The process observer observes and assesses the group dynamics and interactions.

The use of role cards helps students understand and fulfill their respective roles effectively. The specific responsibilities and expectations associated with each role are outlined in the CS-POGIL Roles and Role Cards resource.  Roles should be rotated regularly among the group members.

## Sample Lesson Plan: Understanding Data Compression through POGIL

### Objective:
Students will understand the concept of data compression, its types (lossy and lossless), and its applications in computing.

### Duration:
90 minutes

### Materials:
- Pre-prepared POGIL activity sheets
- Computers with compression software (e.g., WinRAR, 7-Zip)
- Sample files for compression (text, image, audio)

### Pre-Class Preparation:
- Divide students into groups of 4.
- Prepare POGIL activity sheets with guided inquiry questions.
- Ensure that the necessary software and files are available on the computers.

### Lesson Structure:

#### Introduction (10 minutes)
- Introduce the concept of data compression.
- Explain the importance of data compression in computing.
- Briefly describe the POGIL method and the collaborative nature of the activity.

#### Activity 1: Exploring Compression (30 minutes)
- **Task**: Students will compress a text file using different compression algorithms.
- **Guided Questions**:
  - What is the original size of the file?
  - What is the size after compression?
  - What is the compression ratio?
  - How does the choice of algorithm affect the compression ratio?
- **Discussion**: Facilitate a class discussion on the observations.

#### Activity 2: Lossy vs. Lossless Compression (30 minutes)
- **Task**: Students will compress an image file using both lossy and lossless compression methods.
- **Guided Questions**:
  - What are the differences between the original and compressed images?
  - How does lossy compression affect the quality?
  - What are the applications of lossy and lossless compression?
- **Discussion**: Facilitate a class discussion on the differences between lossy and lossless compression.

#### Activity 3: Ethical Considerations (10 minutes)
- **Task**: Students will discuss the ethical considerations of data compression, especially in the context of media and information dissemination.
- **Guided Questions**:
  - What are the ethical implications of using lossy compression in journalism or medical imaging?
  - How can data compression be used responsibly?
- **Discussion**: Facilitate a class discussion on the ethical considerations.

#### Conclusion (10 minutes)
- Summarize the key concepts learned.
- Discuss real-world applications of data compression.
- Assign a reflective essay or project on implementing a simple compression algorithm.

### Assessment:
- Formative assessment through observation during activities.
- Summative assessment through a reflective essay or project.

### Reflection:
Encourage students to reflect on the process of inquiry and collaboration. Discuss how the POGIL method facilitated their understanding of data compression.

## Building Your Active-Learning Toolkit

Guided inquiry is one member of a larger family of classroom protocols and techniques, and part of becoming a CS teacher is collecting a personal toolkit of them.  Two collections to draw from as you design your own POGIL-style lessons:

* **[Hello World Magazine](https://www.raspberrypi.org/hello-world/)**: the Raspberry Pi Foundation's free magazine for computing educators.  Beyond the two "Big Book" compilations we use as course texts, each regular issue is full of short, classroom-tested protocols and techniques (pedagogy explainers, lesson walk-throughs, and "insider" tips from practicing teachers) - think of it as a running professional-learning community in print.  *When to use it*: as ongoing professional reading once this course ends; it is one of the easiest ways to keep your active-learning repertoire growing.  *Usage idea*: browse a recent issue and extract one classroom technique you have never tried; write it up in one paragraph (what it is, when to use it, how you would run it in a CS lesson) and add it to your teaching portfolio - then repeat each time an issue arrives.

* **[Image Compression Activity Materials](https://drive.google.com/drive/folders/1KhJsf9mWc-33scob4hzFV_9pUQ7EW2G-)**: a folder of supporting materials for the image compression exploration behind the Pixel Pandemonium model above, including handouts you can adapt for a paper-based version of the activity.  *When to use it*: when you want to run the compression inquiry in a classroom without one-to-one devices, or as a kinesthetic companion to the digital canvas.  *Usage idea*: convert the handouts into a POGIL activity sheet by adding role assignments and the guided question sequence from the model above, then pilot it with your group in class.
