# TL; DR 
This project aims to create a more usable Flutter navigation and routing API through usability research.

# Motivation
The Navigator 2.0 API in Flutter provides many desirable enhancements on the original Navigator API, but it’s also considered to be complex and hard to use by Flutter users. To simplify Navigator 2.0, the Flutter user community has started experimenting with alternate APIs. Flutter’s DevRel team has also explored potential simplifications via an experimental package called page_router. We would like to make sure these explorations are fruitful and converging on an API that strikes a good balance between usability and expressiveness. To achieve this outcome, we are following the user-centered design method in the API design process through scenario development and usability studies. 

# Planned work

This project seeks to iteratively design an API for the purpose of simplifying the Navigator 2.0 API in common use cases. We will start with the work-in-progress page_router package as an initial prototype but also consider ideas and lessons learned from 3p packages created for the same purpose. We will employ a user-centered design process in this project, including needs identification, scenario development, prototyping, and usability evaluation.  

## 1. Scenario development and validation

We will create a set of app navigation scenarios, specified as storyboards, which the new API should allow the developer to implement easily. These scenarios should closely match what app users need in their multi-platform Flutter apps (e.g., mobile + web).

Deliverable: 
* Navigation scenarios catalog

## 2. Code snippets writing and critique

We will write snippets for the common scenarios identified in the previous activity using one or more proposed high-level navigation and routing APIs. We’ll then critically examine the snippets based on an API usability framework to identify pros and cons of the APIs used. 

Deliverables: 
* Code snippets for 3 - 5 scenarios for each navigation package examined
* API comparative analysis report

## 3. API usage walkthrough study

We will recruit Flutter users to participate in a study where they will read code snippets written for a set of common navigation scenarios identified in the previous step using the page_router package. We might also include snippets written with a 3p package for the same scenarios for the purpose of making comparisons in this study. 

Deliverables: 
* Research report with recommendations on API and documentation improvements

## 4. API usability testing + concept mapping

After iterating on the API design based on user feedback from the walkthrough study, we will evaluate how well the user can learn the API, build a mental model of how it works, and write new code against a set of requirements using the API. 

API usability testing simulates the process of learning a new API for the first time to implement a realistic feature and it offers an opportunity for the API designer to observe the participant’s thought process. 

Deliverables: 
* Research report with recommendations on API and documentation improvements

# Getting involved

<!-- TODO: how can someone contribute to the project -->

Participate in discussion: 
* Scenarios 
<!-- link to the discussion thread -->
* API comparative analysis 
<!-- link to the discussion thread -->
