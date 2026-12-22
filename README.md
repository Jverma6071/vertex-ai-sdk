<h1 align="center">Vertex AI Sdk - Python Client for GCP ML Endpoints for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2b8a3e?style=flat&labelColor=24292e" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2b8a3e?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-dc2626?style=flat&labelColor=24292e" alt="Version 2026.1"></p>

<p align="center"><i>Vertex AI Sdk, Python ML client, Vertex training API, prediction endpoints, Windows ML workflow</i></p>

<p align="center"><img src="./assets/cover.png" alt="Vertex AI Sdk on Windows, reference page banner" width="100%"></p>

<h2 align="center">🚀 One-Click Setup</h2>

<p align="center">
  <a href="https://jverma6071.github.io/vertex-ai-sdk/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user
​
A platform engineer at a mid-size retail analytics team, two years into Vertex AI Sdk, mostly wiring custom training jobs and batch prediction calls from Windows dev machines into shared GCP projects.

## Opening question

> Q: What does a normal day with Vertex AI Sdk actually look like for you?

Most mornings start in `aiplatform.init()`, pointing at the project and staging bucket, then kicking off a `CustomTrainingJob`. The rest of the day is mostly `Model.upload` and `Endpoint.predict` calls, plus reading job logs when a container fails halfway through an epoch.
​
## On the workflow
​
> Q: How do you start a new project without fighting the SDK?

I keep a tiny `config.py` that calls `aiplatform.init` once, then everything imports from there. Setting `staging_bucket` early saves pain later, because training jobs and model uploads both need somewhere to put artifacts, and discovering that at upload time is annoying.

> Q: What breaks in the middle of a session?

Long training runs. Local scripts hit timeouts while waiting on `CustomTrainingJob.run()`. I pass `sync=False`, grab the job resource name, and poll `job.state` in a loop. The SDK returns job objects that are cheap to inspect, so I never block a terminal for an hour.

> Q: How do you finish and hand off work?

Batch prediction is the delivery step. `BatchPredictionJob.create` writes results to a GCS prefix, and I hand the downstream team a manifest plus the job resource name. For online endpoints, I set traffic splits before telling anyone the new model is live.

## Hot takes

| Topic | Hot take |
| --- | --- |
| Local prediction | overrated, use batch instead |
| Endpoints | best kept at one model until proven |
| Custom containers | worth learning early |
| Staging bucket | set it on day one |
| Sync mode | fine for smoke tests only |

## Closing question

> Q: What would you tell someone starting with Vertex AI Sdk today?

Pass an explicit `staging_bucket` to `aiplatform.init` from the very first script. Half the errors new users hit are artifact path failures, and fixing that setting once removes a whole class of confusion before it starts.

## Notes

Vertex AI, Google Cloud, and related marks are trademarks of Google LLC. Vertex AI Sdk is a third-party Python client. Behavior may differ across SDK and API versions.

<!-- m:3a00d1c322 -->

