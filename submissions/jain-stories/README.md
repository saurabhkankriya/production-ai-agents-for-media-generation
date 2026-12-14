# Small Choices, Jain Stories

I grew up with Jain teachings shared largely through family and community, with limited use of electronic media in my experience. I want to make those teachings accessible to a wider audience through original illustrated short stories. Each story follows Mira through an everyday choice and introduces a Jain principle through what she does.

## Homework 1

Open [the Sana notebook](homework-01-jain-stories.ipynb) in the course environment and follow its setup, generation and cost steps. It produces ten images in one Endpoint run, with two scenes each for ahimsa (nonviolence), satya (truthfulness), asteya (non-stealing), aparigraha (non-attachment) and anekantavada (many-sidedness).

After running it, use the measured results to answer the [official homework questions](../../cohorts/2026/homework/01-consistent-media-generation-on-serverless-gpus/homework.md). Submit the answers through the [course form](https://datatalks.club/courses/production-ai-agents-generative-media/2026/homework/module1). The instructions also ask for a Learning in Public post link. Review the generated images and notebook output before sharing. The notebook saves local PNGs and metrics under Git-ignored `runs/` folders.

The course's seed and consistency experiments, share card, DevLab alternative and Santa cost notebook are practice material. The published homework questions ask for the 1,000-asset projection. Lesson 05's per-call API breakeven analysis is further practice.

## Homework 2

Run [Homework 02 — Media Agent](homework-02-jain-stories.ipynb) from top to bottom. It reuses the `homework-1-sana` Endpoint, stopping it after Q1, and skips bucket-backed Jobs when `BUCKET` is blank. The [runbook](homework-02-runbook.md) explains which questions are available without a bucket. Keep the endpoint token and Token Factory key in the private `.env` beside the course code.

## Capstone

The [proposal](capstone-proposal.md) outlines an illustrated and narrated story factory. The Homework 1 images are its first illustration benchmark.
