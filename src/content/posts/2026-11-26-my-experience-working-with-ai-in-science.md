---
title: My experience working with AI in science
date: 2026-11-26
author: Linyang Sun
---
We cannot avoid using AI in our science projects, just as we could not avoid PCR when it first came out. However, the limitation of AI is that we cannot fully trust it the way we trust PCR. With PCR, if there is no band, the problem must be on my side, not the PCR machine. AI keeps improving, and I hope we will be able to trust it more in the future. But for now, the question is right in front of us: how can we collaborate with AI more efficiently and accurately, especially in science? You don't want your paper to be retracted 10 years later. I have listed my experiences below to help people who are struggling with AI.

**1. Tools are important.** I would even say that the importance of tools is underestimated. Tools give AI more power. If you work on an HPC cluster, you could try working in VS Code. You can install an AI extension, for example Codex or Claude Code. Then you can use these agents to do basically everything with your data, for example testing parameters, submitting batch jobs, and running the analysis.

**2. Write good rules.** If you want AI to work more autonomously, you have to set boundaries for it. For example: what it is allowed to do, where to find the software, which files it must not delete, how it should write code, etc. Usually you write these rules in a Markdown file, which can be reused across multiple projects and different models. Every time you use a model, it will follow the rules you set in that file.

**3. Plan before you act.** Imagine you are supervising a student and you just tell him, "Do the science!" He probably won't be able to graduate. So, the