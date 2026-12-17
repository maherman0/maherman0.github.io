---
layout: essay
type: essay
title: "Why You Are Writing Dumb Questions"
# All dates must be YYYY-MM-DD format!
date: 2026-09-10
published: true
labels:
  - Questions
  - Answers
  - StackOverflow
---

<img class="img-fluid rounded mx-auto d-block mb-4" width="300px" src="../img/image.png" alt="Illustration for Why You Are Writing Dumb Questions">

## What Is a SMART Question?

Have you ever heard the saying that there are no dumb questions? Well, in programming there are many ways a question can be bad. Have you ever walked up to a group of people and started joining their conversation just to realize you have no idea what they are talking about? The same applies to coding. We want to provide as much information and context as possible about our code, so other developers can pinpoint the problem and provide a better solution. When writing code, we try to learn from our previous mistakes and build good habits, so constructive feedback can put a developer on the right path toward better habits and better code. None of this is possible without context that shows where someone can help.

## What Makes a SMART Question?

Are your questions SMART? When writing a SMART question, we want to consider whether readers have enough information about the situation to give an answer. To do this, you should include what you have already tried, so no one suggests the same idea again. You also need a specific title and description that are unique to your problem, so someone who has never seen your problem before knows what it is about. You don't want to make someone look through your entire project, so include just enough of the code to show the problem. Then explain what you are trying to do with the code.

## SMART vs. Not SMART Questions

<a href="../img/Img1.png" target="_blank">
  <img class="img-fluid rounded mx-auto d-block my-4" width="600px" src="../img/Img1.png" alt="Stack Overflow question about Python's mutable default argument">
</a>

Is this a SMART question? Yes, of course it is. Why? The asker provided the section of code that needed to be looked at with nothing extra, which was great. The asker then showed the expected and actual output, which led to the important question of why this happened. All of these check off the list for a SMART question, and it is no surprise that the asker got an answer that solved the issue.

[Least Astonishment and the Mutable Default Argument](https://stackoverflow.com/questions/1132941/least-astonishment-and-the-mutable-default-argument)

Now let's look at an example of a question that falls short.

<a href="../img/Img2.png" target="_blank">
  <img class="img-fluid rounded mx-auto d-block my-4" width="600px" src="../img/Img2.png" alt="Question description and web app source code">
</a>

<a href="../img/Img3.png" target="_blank">
  <img class="img-fluid rounded mx-auto d-block my-4" width="600px" src="../img/Img3.png" alt="Download button function and question tags">
</a>

The description here is actually clear about the symptom, but the code does not let anyone reproduce the problem. The function at the center of the issue, `get_data()`, lives inside an imported `utils` module that is never shown, so no one can run this and see the empty file for themselves. The example also is not minimal. Seven input fields for first name, last name, street, apartment, city, state, and zip have nothing to do with a Zip archive coming back empty, which forces a reader to scan the whole program to figure out what matters. The asker also never says what they already tried or how far the data actually gets before disappearing. Cutting this down to the download logic alone would have made it far easier to answer, and might have surfaced the bug on its own.

[Why does my py-shiny web app download an empty file?](https://stackoverflow.com/questions/80002466/why-does-my-py-shiny-web-app-download-an-empty-file)

## Conclusion

I think that everyone can write a SMART question, but it takes some adapting and practice, because it isn't the same as asking a question in an email. The people answering have lives too, and we can help them and ourselves by writing SMARTER questions.
