# Homework 2: Media Agent — current run setup

The [Homework 02 notebook](homework-02-jain-stories.ipynb) now reuses the Sana Endpoint created with the CLI command for `homework-1-sana`. It does not create or delete an Endpoint. Q1 starts the existing Endpoint and stops it in the `finally` block after image generation. The endpoint token, URL, ID and project ID are stored in the private Module 2 `.env` file with restricted permissions.

The Endpoint created for this run uses an L40S. The course's Q1 notebook used a spot H100, so this run is useful for the tool workflow but is not a hardware-identical result. The generated Leo image was saved under ignored `out/quickstart/`.

## Run without a bucket

1. Ensure `02-multi-agent-media-workflows/code/.env` has `NEBIUS_API_KEY`, `NEBIUS_PROJECT_ID`, `IMAGE_ENDPOINT_ID`, `IMAGE_ENDPOINT`, and `IMAGE_TOKEN`. Do not share or commit `.env`.
2. Open the notebook from this repository and run cells from top to bottom.
3. Q1 starts and stops the existing Endpoint. Q2–Q3 and the Jain Stories Job-generation cells skip automatically when `BUCKET` is blank.
4. Q4–Q6 use the included judge fixtures and Token Factory. They need `NEBIUS_API_KEY`, but no Endpoint or bucket.

Without a bucket, Q2–Q3 and the custom Jain Stories Job, labels, pass rate, and cost cannot run. To run those parts, configure a Module 1 Object Storage bucket, AWS CLI access for it, and `BUCKET` in `.env`.

## Generated asset

The direct Sana check produced `out/quickstart/qwen_20261214-191040_5jj.png` from the Leo birthday brief. Sana is a stochastic model; this sample included a lion riding a red bicycle, so review whether it fits your intended card before sharing it.


## Recorded Homework 2 answers

| Question | Result |
|---|---|
| Q1 | 3 calls. The agent started Sana, generated one image, and stopped the Endpoint. |
| Q2 | 4 images. The tool rejected the six-prompt request and the agent retried with four. |
| Q3 | $0.0317 per image, closest to $0.03, using 220.8 seconds of notebook-style elapsed time and the homework's $2.07/hour rate. |
| Q4 | 2 of 3 images passed with the shorter brief. |
| Q5 | 15 of 15 verdicts matched the references. |
| Q6 | 2 reviews and no video. |

The Q2–Q3 run used the notebook's agent and spot H100 Job configuration. The completed worker logs confirmed four PNGs in Object Storage. The run was executed separately from the notebook and verified through logs because local S3 downloads were unavailable. To reproduce the download and gallery steps, configure AWS CLI access to your bucket.
