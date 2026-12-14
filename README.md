UPDATE: We haven't been able to update the meeting notes anymore. Most work involves brainstorming details about game mechanics, world-building, etc., which is not easily captured in notes

# About Pralay
Pralay is a strategy-based video game focused on climate change awareness. The game is acts as a science communication tool to inspire behavioural changes regarding climate change. To achieve this, Pralay will combine engaging storytelling, innovative gameplay, and strategic decision-making.
# Pralay's Website

The website is built on [Hugo](https://gohugo.io/getting-started/quick-start/), a static site generator and uses [Blowfish Theme](https://blowfish.page/) (it's really cool). The website is a living document with all our meeting notes, game design notes, crazy ideas, failures, and challenges we face.

# [For Team] How to add meeting notes to the website
Static Site Generators separate content from style.
To update the website, you can either use GitHub's web editor or open web version of Visual Studio Code by typing `.` from home page of the Repository. 
- navigate the `climate-game-website/content/notes`
- create a new folder for the note with the date as the folder name (for example `2024-09-13`)
- Within the created folder, create a new `index.md` file
- Add the Frontmatter
```
---
title: "2024-09-13 ELM Day 01"
date: 2024-09-05
description: "ELM Day 01"

cascade:
  showEdit: false
  showSummary: false
  hideFeatureImage: true
---
```
- Follow the frontmatter up with content.

For reference, check [this](https://github.com/ham-saat-saat-hai/climate-game-website/blob/main/content/notes/2024-09-13/index.md?plain=1) meeting notes out.
