# Matteo Orlandin

**Media software engineering · Generative AI integration · Technical AI evaluation**

I build native audio tools, video editing systems and generative media applications. My work connects signal processing, model integration and application behaviour: the processing engine, the interface, the lifecycle of a job and the checks on what reaches the user.

As an **Outlier Super Reviewer**, I review STEM reasoning and computer use evaluation tasks, including **CUA V3** ground truths, rubrics, verifiers and agent outputs. I also build verification tools that track input identity, check evidence and detect invalid revisions.

I am also the artist, vocalist and producer behind **Moorla**. That creative practice is where much of my engineering begins. I developed an **original algorithm for music timed editing and compositing**, used with RealVisXL in my audiovisual processing workflow, and built native tools around musical timelines and media processing.

## Work you can see

| Generative video and original visual processing | Native audio software |
| --- | --- |
| <a href="https://github.com/Moorlaa/synomorph-showcase/blob/main/docs/selected-frames.md"><img src="https://raw.githubusercontent.com/Moorlaa/synomorph-showcase/main/media/planet-before.jpg" alt="Source footage generated through Synomorph" width="400"></a><br>**Before processing**<br><a href="https://github.com/Moorlaa/synomorph-showcase/blob/main/docs/selected-frames.md"><img src="https://raw.githubusercontent.com/Moorlaa/synomorph-showcase/main/media/selected-planet-img2img.jpg" alt="Result after proprietary img2img and finishing" width="400"></a><br>**After processing and finishing** | <a href="https://github.com/Moorlaa/audio-tools/blob/main/projects/ringclip.md"><img src="https://raw.githubusercontent.com/Moorlaa/audio-tools/db4075bf65f42c3d07a7425ef4f8c174055d623e/assets/ringclip.png" alt="RingClip audio processing interface" width="400"></a> |
| Source footage generated through Synomorph, followed by my proprietary img2img and musical finishing with RealVisXL. [Source/result record](https://github.com/Moorlaa/synomorph-showcase/blob/main/docs/selected-frames.md) and [continuous audiovisual examples](https://github.com/Moorlaa/moorla-visual-tools/blob/main/docs/kaggle-video-excerpts.md). | **RingClip.** Actual interface, DSP design and compiled VST3 host checks. |

## Selected systems

| Project | My contribution | Public evidence and access |
| --- | --- | --- |
| [Audio tools](https://github.com/Moorlaa/audio-tools) | Ten apps and plug in products spanning editable transcription, clipping, vocal processing and transient shaping. Native interfaces, DSP and host integration. | [Case studies](https://github.com/Moorlaa/audio-tools/tree/main/projects) and [verification](https://github.com/Moorlaa/audio-tools/blob/main/VERIFICATION.md). Documentation and interfaces; source and builds private. |
| [Moorla visual tools](https://github.com/Moorlaa/moorla-visual-tools) | Native editing workflows, media preparation, reusable musical timelines, GPU composition and checked export. | [Native video architecture](https://github.com/Moorlaa/moorla-visual-tools/blob/main/docs/moorla-kaggle.md), [excerpts](https://github.com/Moorlaa/moorla-visual-tools/blob/main/docs/kaggle-video-excerpts.md) and [validation](https://github.com/Moorlaa/moorla-visual-tools/blob/main/docs/validation.md). Documentation and selected media; source private. |
| [Synomorph](https://github.com/Moorlaa/synomorph-showcase) | Creative workflow design, local prompt direction, asynchronous generation service integration and private music driven editing and image processing. | [Architecture](https://github.com/Moorlaa/synomorph-showcase/blob/main/architecture.md), [selected output](https://github.com/Moorlaa/synomorph-showcase/blob/main/docs/selected-excerpts.md) and [renderer checks](https://github.com/Moorlaa/synomorph-showcase/blob/main/TESTING.md). Documentation and selected media; source private. |
| [QC Control & Reviewer](https://github.com/Moorlaa/evaluation-tooling-showcase) | Custom runtime integration, evidence validation and controlled repair across revisions, preserving scope and source provenance. | [Verification record](https://github.com/Moorlaa/evaluation-tooling-showcase/blob/main/VERIFICATION.md). Documentation; runtime and evaluation material private. |
| [Agent reliability lab](https://github.com/Moorlaa/agent-reliability-lab) | Synthetic work samples for approval bound operations, process retry recovery, numerical grading and byte level delivery checks. | [Contracts and verification](https://github.com/Moorlaa/agent-reliability-lab/blob/main/VERIFICATION.md) and [CI](https://github.com/Moorlaa/agent-reliability-lab/actions/workflows/checks.yml). Public source with disclosed AI assistance. |
| [Serenify](https://github.com/Moorlaa/serenifyapp) | Model integration, positive reframing flow and assistant behaviour configuration within a student team application. | [My contribution and team credits](https://github.com/Moorlaa/serenifyapp#my-contribution), [hosted interface](https://music-therapy-app-246ba.web.app/) and public source. |

## Three engineering problems behind the interfaces

**Keeping audio processing aligned.** In [PILC](https://github.com/Moorlaa/audio-tools/blob/main/projects/pilc.md), oversampling and optional neural processing introduce latency. I align dry/wet, bypass and A/B paths, prepare processing state before rendering and keep host latency notification outside the audio callback.

**Protecting edits while inference runs.** [CantaMIDI](https://github.com/Moorlaa/audio-tools/blob/main/projects/cantamidi.md) integrates local pitch inference into a native editor. Completed jobs are checked against the active take. Detected notes, manual corrections and musical projection remain distinct, so changing the key or timing preserves the user's pitch edits.

**Making a video timeline survive export.** My native video workflow coordinates song frames, source frames and audio samples. Excerpts retain their position in the parent timeline; cache identity includes the source, interval and relevant configuration. Export checks inspect decoded audio and source frame correspondence, connecting the editing plan to the delivered file.

Recent [local MPS/Metal profiling](https://github.com/Moorlaa/moorla-visual-tools/blob/main/docs/apple-silicon-profiling.md) records SDXL image-to-image latency, with its method and limitations. These local image observations are separate from text-to-video performance and cloud economics.

## Evaluation and evidence

Professional evaluation material stays confidential. QC Control & Reviewer documents my own integration around external evaluation definitions. The reliability lab is a separate synthetic work sample, with executable contracts, fault injection and local process tests.

Verification records identify dates, executed paths, fixtures and untested boundaries. Media renderer checks, model inference experiments and compiled plug in host tests are reported separately, so each result can be read in its actual scope.

## Background and contact

Python, TypeScript/React, Node.js, Swift/SwiftUI, C++/JUCE, Metal, PyTorch/Diffusers, CUDA/MPS and FFmpeg.

BSc in Energy Engineering, Politecnico di Torino. MSc studies in Music and Acoustic Engineering (LM-32 Computer Engineering) at Politecnico di Milano, in progress.

Available for contract work in media software development, audio/DSP, model and service integration, AI evaluation and evaluation tooling.

[LinkedIn](https://www.linkedin.com/in/matteo-orlandin-12414329a/)

