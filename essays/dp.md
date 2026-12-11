---
layout: essay
type: essay
title: "Cooking Up Code: Design Patterns"
# All dates must be YYYY-MM-DD format!
date: 2026-12-10
published: true
labels:
  - Software Engineering
  - Design Patterns
---

## Cooking Without a Recipe

Design patterns are some of the most important tools for building a full-stack application like the one my team has been building over the past month. I like to think of it as being in a kitchen, trying to cook a new recipe. I have never made this dish before, but I still run into the same problems that every cook runs into over and over again. Chefs handle those problems with techniques such as braising or marinating, and they adapt each technique to whatever they are making. Software engineers do the same thing. Design patterns are named techniques that solve problems that keep coming up in code, and we adapt them to whatever program we are writing.

## A Few Techniques

A singleton makes sure there is only one shared instance of something, such as a single database connection that the whole app reuses. A factory creates objects without the caller needing to know their exact type. An adapter lets two incompatible interfaces work together, and a decorator adds new behavior to code without changing the code itself.

## In Our Kitchen: Fuel for Thought

In our Fuel for Thought project, we used several of these techniques. One was an adapter. Our Find food page uses Leaflet to draw the map, and the nearby places come from Geoapify, Yelp, or OpenStreetMap. Each of those services sends its data in a different format, so we wrote a small adapter for each one that turns its results into the same format our map uses. We also used an observer on our sign-in page. When a student signs in, the form announces that the sign-in changed, and the nav bar, which is listening for that event, updates to show the student's name and profile picture.

## Conclusion

Although people may overlook the power of design patterns, they saved me many times and helped make our application more functional and reliable for the students who use it.

---

*AI disclosure: I used Claude (Anthropic) to brainstorm the kitchen comparison, to check which design patterns appear in our project's code, and to fix grammar and wording. The writing is my own.*
