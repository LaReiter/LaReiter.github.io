---
layout: post
title: "Agent Skill: Orchestrator"
image: "/assets/projects/orchestrator-thumbnail.png"
excerpt: My own Claude (Agent) Skill that allows for structured planning and building. 
date: 2026-12-04
lang: en
ai: true
---

Todays frontier AI models are exceptional at coding and building software. They are also not that bad at conceptualizing. 

But using these models, as a human, is not without cost. Perhaps we are not exercising our brain as we should. We let the AI do the thinking. And once they have reasoned how to best answer our question, we are typically flooded with fancy solutions and massive information that we either can't understand fully or don't want to passively absorb.

I made this skill, called the **Orchestrator**, to bring back human thinking. More or less.

The skill is meant for projects where you either want to make a plan, or have a plan already, and want to build some product.

Instead of texting with your model, back and forth, mostly absorbing information from a decoder transformer model that you only half understand, this skill flips the roles and let the model quiz you: what is your goal, and what are YOUR thoughts in achieving this goal. 

Once the model has clarified the intent of the user (the goal), it will then seperate the goal into (possibly) parallel tasks and evaluate how many and which resources to allocate, specifically: how many agents to use, what roles to assign, which submodel to use for each agent and at what performance level. 

In conclusion, this skill allow the human to allocate time into productive thinking (what do I want to achieve and how could I do this), rather than deciphering waves of information from a model. The model will quiz the user to ensure alignment, assist with the planning and build the product. Simple as that.

You can find the skill <a href="https://github.com/LaReiter/Orchestrator-Skill" target="_blank">here</a>.