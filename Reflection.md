AI Assistance Declaration: I used Gemini (November 28, 2026) for outlining reflection topics and checking Markdown formatting. Prompts used: "Help structure a reflection on AI-assisted R documentation workflows, iterative prompting, and ethical AI attribution." I verified outputs by reviewing against the BDA400 assignment rubric. All final calculations are done by myself. I am responsible for the accuracy and originality of this work.

# Assignment 1 Reflection: AI-Assisted R Documentation

## 1. Strengths and Weaknesses of AI-Assisted Documentation Workflows
Using generative AI significantly accelerated the initial drafting phase of creating project documentation. Instead of starting from a blank page, AI quickly generated standard section headers (`Overview`, `Installation`, `Example Usage`) and properly fenced R code blocks. However, a key weakness is that AI defaults to generic placeholders and occasionally invents file paths, package dependencies, or author details that do not match the actual project. Human oversight was required to ensure the documentation accurately reflected my specific synthetic R script.

## 2. Impact of Iterative Prompting and Manual Validation
Starting with a broad seed prompt gave a general outline, while follow-up refinement prompts narrowed the tone and enforced strict Markdown hierarchy. The most critical step was manual validation: previewing the files in GitHub's Markdown renderer and knitting the `.Rmd` file in Posit Cloud revealed small formatting details—such as ensuring blank lines appeared before code blocks and verifying that R chunk options (`message=FALSE, warning=FALSE`) suppressed unnecessary console clutter.

## 3. Ethical Practices in AI Collaboration
To maintain academic integrity and transparency, I followed three core ethical practices:
* **Data Privacy:** Only synthetic, randomly generated data was used—no real or sensitive personal information was ever entered into an AI prompt.
* **Full Attribution:** I included the required AI Assistance Declaration at the top of every file, a disclosure section in the `README.md`, and a full prompt log in `Appendix.md`.
* **Verification:** Every code snippet and Markdown tag was independently executed and visually inspected rather than copied blindly.
