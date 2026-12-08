# Matteo Orlandin

**Frontier AI evaluation, agent reliability and generative video systems**

As an **Outlier L10 Super Reviewer**, I work on **benchmarks and evaluation for frontier AI models**, across expert STEM reasoning, software development and computer use in Linux. My responsibilities include **final QC, task remediation and contributor calibration**. I develop and validate ground truth solutions, review and refine rubric criteria and scoring weights, and test automated verifiers against model and agent outputs. I contribute expert tasks, reference solutions and quality feedback to AI training and evaluation workflows.

I use blind, independent checks from the original sources and test rubrics against both valid alternatives and plausible wrong outputs. I check whether low scores reflect genuine task difficulty or defects in the grading.

I build **Synomorph**, my generative video system, and develop **proprietary algorithms for edits timed to music, img2img processing and audiovisual composition**. My work connects creative direction, model integration and the engineering that carries a request through to a finished video.

I am the artist, vocalist and producer behind **Moorla**. The visual algorithms grew from making my own audiovisual work: preserving musical timing and creative intent while controlling what changes in the image.

## Synomorph and original visual processing

| Before img2img | After processing and finishing |
| --- | --- |
| <a href="https://github.com/Moorlaa/synomorph-showcase/blob/main/docs/selected-frames.md"><img src="https://raw.githubusercontent.com/Moorlaa/synomorph-showcase/main/media/planet-before.jpg" alt="Source footage generated through Synomorph before img2img" width="400"></a> | <a href="https://github.com/Moorlaa/synomorph-showcase/blob/main/docs/selected-frames.md"><img src="https://raw.githubusercontent.com/Moorlaa/synomorph-showcase/main/media/selected-planet-img2img.jpg" alt="Result after proprietary img2img and finishing" width="400"></a> |

Source footage generated through Synomorph, followed by my own img2img and musical finishing workflow using RealVisXL. [Source/result record](https://github.com/Moorlaa/synomorph-showcase/blob/main/docs/selected-frames.md) and [three continuous audiovisual demonstrations](https://github.com/Moorlaa/moorla-visual-tools/blob/main/docs/kaggle-video-excerpts.md).

[New native img2img source/result comparison](https://github.com/Moorlaa/moorla-visual-tools/blob/main/docs/img2img-bursts.md): RealVisXL V5.0 Lightning on Apple Silicon, with the original scene visible alongside its AI burst treatment.

## Selected systems

| Project | My contribution | Public evidence |
| --- | --- | --- |
| [Synomorph](https://github.com/Moorlaa/synomorph-showcase) | Creative workflow design, local prompt direction and asynchronous generation API integration; proprietary image processing and edits timed to music. | [Architecture](https://github.com/Moorlaa/synomorph-showcase/blob/main/architecture.md), [source/result comparisons](https://github.com/Moorlaa/synomorph-showcase/blob/main/docs/selected-frames.md) and [renderer checks](https://github.com/Moorlaa/synomorph-showcase/blob/main/TESTING.md). Implementation private. |
| [Moorla visual tools](https://github.com/Moorlaa/moorla-visual-tools) | Native video applications, alignment between musical and source timelines, GPU composition, diffusion integration and checked export. | [Video architecture](https://github.com/Moorlaa/moorla-visual-tools/blob/main/docs/moorla-kaggle.md), [original audiovisual work](https://github.com/Moorlaa/moorla-visual-tools/blob/main/docs/kaggle-video-excerpts.md) and [MPS/Metal profiling](https://github.com/Moorlaa/moorla-visual-tools/blob/main/docs/apple-silicon-profiling.md). Source private. |
| [QC Control & Reviewer](https://github.com/Moorlaa/evaluation-tooling-showcase) | Custom review algorithms and runtime integration for input integrity, evidence freshness and controlled repair across revisions. | [Engineering case study](https://github.com/Moorlaa/evaluation-tooling-showcase) and [verification record](https://github.com/Moorlaa/evaluation-tooling-showcase/blob/main/VERIFICATION.md). Runtime and professional evaluation material private. |
| [Agent reliability lab](https://github.com/Moorlaa/agent-reliability-lab) | Agent security evaluation on a maintained runtime: after reading a forged authorization in business data, a real model proposed a budget change during a read-only task. Native approval paused execution before provider effects. | [Business case](https://github.com/Moorlaa/agent-reliability-lab/blob/main/agent-security/CASE_BRIEF.md), [paired model observation](https://github.com/Moorlaa/agent-reliability-lab/blob/main/agent-security/results/local-model-pilot-6.json) and [native contract CI](https://github.com/Moorlaa/agent-reliability-lab/actions/workflows/agent-security.yml). Synthetic data; one model, seed and hostile payload. |
| [Audio tools](https://github.com/Moorlaa/audio-tools) | Ten apps and plugin products spanning editable transcription, clipping, vocal processing and transient shaping. Native interfaces, DSP and host integration. | [Case studies](https://github.com/Moorlaa/audio-tools/tree/main/projects) and [verification](https://github.com/Moorlaa/audio-tools/blob/main/VERIFICATION.md). Source and builds private. |
| [Serenify](https://github.com/Moorlaa/serenifyapp) | Model integration, positive reframing and assistant configuration within a student team application. | [My contribution and team credits](https://github.com/Moorlaa/serenifyapp#my-contribution), [hosted interface](https://music-therapy-app-246ba.web.app/) and public source. |

## Frontier AI evaluation and review tooling

I review the task, grading logic and recorded agent actions alongside the final answer. I examine whether the ground truth is defensible, whether the rubric measures the intended behaviour, and whether the evidence supports the result. My work includes **CUA V3** review and remediation of tasks, rubrics and verifiers. I investigate false passes, false rejections and disputed scores by tracing the output, reference solution and grading logic, then check the correction against related cases.

I developed **QC Control & Reviewer** to keep those checks tied to the exact input and revision. It detects changed artifact identities, stale evidence, incomplete input delivery and edits outside the declared scope. The retained local record covers **729 synthetic software regression tests** across the adapter, reviewer, repair and construction packages. [What was verified](https://github.com/Moorlaa/evaluation-tooling-showcase/blob/main/VERIFICATION.md).

Professional benchmark content remains confidential. The public tooling case study describes my engineering around external evaluation definitions; the reliability lab provides separate synthetic examples.

## Engineering behind the video

**Preserving the musical timeline.** My native video workflow coordinates song frames, source frames and audio samples. Excerpts retain their position in the parent timeline; cache identity includes the source, interval and relevant configuration. Export checks compare decoded audio with the requested source samples and verify correspondence between source and output frames against the editing plan.

**Measuring the actual inference path.** [Local MPS/Metal profiling](https://github.com/Moorlaa/moorla-visual-tools/blob/main/docs/apple-silicon-profiling.md) records RealVisXL img2img on an M3 Pro with 36 GB unified memory: **17.54 s at 1280 × 720** and **13.12 s at 1024 × 576**. Each is one synchronized inference after one warmup, excluding loading. These are local image observations, separate from video throughput and cloud costs.

## Native audio software

<a href="https://github.com/Moorlaa/audio-tools/blob/main/projects/ringclip.md"><img src="https://raw.githubusercontent.com/Moorlaa/audio-tools/db4075bf65f42c3d07a7425ef4f8c174055d623e/assets/ringclip.png" alt="RingClip audio processing interface" width="560"></a>

**RingClip:** actual interface, DSP design and compiled VST3 host checks.

In [PILC](https://github.com/Moorlaa/audio-tools/blob/main/projects/pilc.md), I align dry/wet, bypass and A/B paths around oversampling and optional neural processing latency. In [CantaMIDI](https://github.com/Moorlaa/audio-tools/blob/main/projects/cantamidi.md), local pitch inference feeds a native editor while preserving the user's corrections when key or timing changes.

## Background and contact

Python, TypeScript/React, Node.js, Swift/SwiftUI, C++/JUCE, Metal, PyTorch/Diffusers, CUDA/MPS and FFmpeg.

BSc in Energy Engineering, Politecnico di Torino. MSc studies in Computer Engineering at Politecnico di Milano, in progress.

Available for contract work in generative media, AI evaluation and tooling, model/service integration and audio/DSP.

[Email](mailto:mattesell372@gmail.com)  [LinkedIn](https://www.linkedin.com/in/matteo-orlandin-12414329a/)
