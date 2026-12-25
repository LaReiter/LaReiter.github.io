---
layout: post
title: "Rubiks Cube Solver"
image: "/assets/projects/rubiks-thumbnail.png"
image_alt: "Images and description of a software tool for solving the Rubiks cube."
excerpt: "Given a two photos of your Rubiks Cube, this tool provides a step-by-step solution guide."
date: 2026-12-25
lang: en
ai: true
---

Since the birth of ChatGPT in November 2022, the capabilities of AI models (at least to the public eye) have increased rapidly. Today, we are not talking about large language models (LLMs) but about agents, informally LLMs with tools.

<style>
  .solver-gif { text-align: center; }
  .solver-gif img { width: 260px; }
  @media (min-width: 40em) {
    .solver-gif { float: right; margin: 0 0 1em 1.5em; }
  }
</style>

<figure class="solver-gif">
  <img src="/assets/projects/solver-gif.gif" alt="Animation of the Rubiks Cube solver in use">
</figure>

We have seen agents do both impressive and eerie things. In late 2026 alone, famous millenium problems have been supposedly solved by these AI models, including the Navier Stokes existence and smoothness problem, and the Riemann Hypothesis. 

By the time of writing (december 2026), Anthropic launched two new models (Opus 5.6 and Sonnet 5.6). As always, I wanted to test their capabilities. One my projects was this Rubiks Cube Solver. Given an unsolved Rubik's cube, can we create a tool, that guides step-by-step towards a solution. And can we make it user friendly.

Using my orchestrator skill, some structured prompts and the capabilities of these frontier reasoning models (Opus 5.6 and Sonnet 5.6), this turned out to be a easy and fun task.

The tool is available <a href="https://github.com/LaReiter/Rubik-s-Solver" target="_blank">on my Github</a>.

<figure style="text-align: center; clear: both;">
  <div style="display: grid; grid-template-columns: 1fr 1fr; gap: 10px; align-items: center;">
    <img src="/assets/projects/rubiks-unsolved.jpeg" alt="Photo of the unsolved Rubiks Cube" style="width: 100%; height: auto;">
    <img src="/assets/projects/solver-unsolved.png" alt="The unsolved cube in the solver, with an arrow showing the first move" style="width: 100%; height: auto;">
  </div>
</figure>

<figure style="text-align: center;">
  <div style="display: grid; grid-template-columns: 1fr 1fr; gap: 10px; align-items: center;">
    <img src="/assets/projects/rubiks-solved.jpeg" alt="Photo of the solved Rubiks Cube" style="width: 100%; height: auto;">
    <img src="/assets/projects/solver-solved.png" alt="The solved cube in the solver" style="width: 100%; height: auto;">
  </div>
</figure>

