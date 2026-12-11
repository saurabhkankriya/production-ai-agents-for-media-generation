# Small Choices, Jain Stories

## 1. Problem and user

Families, teachers and readers new to Jainism need approachable ways to discuss its principles. In my experience, Jain values have largely been passed on through family and community storytelling. I want to carry that tradition into digital media so it can reach people beyond those settings. Each input brief produces an original short story, a watercolor illustration and a narrated audio clip. For example, Mira helps her classmates notice a snail on a rainy path and walk around it, opening a conversation about ahimsa.

## 2. Input records

Create a synthetic CSV with 100 story briefs and columns `id`, `principle`, `audience_age`, `language`, `character`, `setting`, `dilemma`, `teaching_note` and `source_reference`. Begin with English narration. Vary the settings and choices across the five principles in the homework prototype and review teaching notes before generation.

## 3. GPU media models

| Role | Model ID and proposed revision | Modality | Target GPU and preset | Licence |
|---|---|---|---|---|
| Illustration | `Efficient-Large-Model/Sana_1600M_1024px_diffusers` (`ac0da2ff…`) | Image | L40S, `1gpu-8vcpu-32gb` | [Apache-2.0](https://huggingface.co/Efficient-Large-Model/Sana_1600M_1024px_diffusers/blob/main/LICENSE) |
| Narration | `hexgrad/Kokoro-82M` (`f3ff3571…`) | Speech | L40S, `1gpu-8vcpu-32gb` | [Apache-2.0](https://huggingface.co/hexgrad/Kokoro-82M) |

Revision prefixes come from the course proposal example. Resolve and pin full revisions before the capstone run.

## 4. Pipeline and quality checks

The planner turns each brief into story text, an illustration prompt and a narration script. An agent submits illustration and speech through two GPU tools as asynchronous Nebius Jobs, persists job IDs and per-record status, and writes accepted assets to S3-compatible storage. On restart, it resumes pending work from persisted state.

1. A judge checks that the story's resolution reflects the supplied teaching note, and that the image depicts the character and decisive action. Compare verdicts with a human-labeled reference set.
2. Check that the clip decodes and that its transcript matches the approved narration. Include pronunciation of Jain terms in the human review set.

Trace generation and retries per record. Report success rate, p95 latency and cost per accepted story against run targets after calibrating on a pilot.

## 5. Initial budget estimate

Using the [course example](../../projects/proposal-template.md) for an L40S at $1.5484/hour, the fixed overhead is approximately $0.1140 for one illustration worker run and $0.1042 for one narration run. The example generation times give about $0.00190 per image (4.42 seconds) and $0.00081 per clip (1.88 seconds). With one worker run per modality and 120 generations of each for 100 stories plus 20% retry capacity, estimated GPU compute is **$0.54**. Longer narration and additional worker starts can increase the total. Update the estimate with the Homework 1 image benchmark, a narration pilot, and the rate for the selected GPU and region. [Nebius pricing](https://nebius.com/prices)
