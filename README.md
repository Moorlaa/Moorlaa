<p>
<a href="https://github.com/Moorlaa/Moorlaa/blob/main/docs/Selected-Work.pdf">
<picture>
  <source media="(max-width: 700px)" srcset="https://raw.githubusercontent.com/Moorlaa/Moorlaa/main/docs/profile-small.png">
  <img src="https://raw.githubusercontent.com/Moorlaa/Moorlaa/main/docs/profile.png" alt="Matteo Orlandin · Outlier L10 Super Reviewer · Frontier AI evaluation, agent security, audio and video engineering" width="100%">
</picture>
</a>
</p>

As an **Outlier L10 Super Reviewer**, I check other reviewers’ decisions and **fix errors before delivery**. In **1:1 calibration sessions**, I help contributors decide which answers deserve credit and why.

I gave an AI a table of made-up times for flashes and sounds in four videos. I asked it twice how to line them up. For one video, it found two equally good answers.

In this [**AI evaluation benchmark**](https://github.com/Moorlaa/agent-reliability-lab/tree/main/sync-benchmark#how-i-tested-three-ways-to-grade-ai-answers), I tested three ways to grade the answers. Only one accepted both correct reports and rejected both copies where I had added a mistake.

<p>
<a href="https://github.com/Moorlaa/agent-reliability-lab/tree/main/sync-benchmark#how-i-tested-three-ways-to-grade-ai-answers">
<picture>
  <source media="(max-width: 760px)" srcset="https://raw.githubusercontent.com/Moorlaa/agent-reliability-lab/main/sync-benchmark/figures/overview-small.png">
  <img src="https://raw.githubusercontent.com/Moorlaa/agent-reliability-lab/main/sync-benchmark/figures/overview.png" width="100%" alt="Grading AI answers about video timing. The rule that matched each explanation to its edit accepted both correct reports and rejected both incorrect ones. Read the study.">
</picture>
</a>
</p>

I also built [**QC Control & Reviewer**](https://github.com/Moorlaa/evaluation-tooling-showcase) to flag files that change after review but still look approved. [**Portfolio slides**](https://github.com/Moorlaa/Moorlaa/blob/main/docs/Selected-Work.pdf)

| Project | What I built or tested |
| --- | --- |
| [**AI agent benchmark**](https://github.com/Moorlaa/agent-reliability-lab/tree/main/sync-benchmark#how-i-tested-three-ways-to-grade-ai-answers) | [Worked example](https://github.com/Moorlaa/agent-reliability-lab/tree/main/sync-benchmark#one-video-with-two-correct-answers) · [Task and scoring](https://github.com/Moorlaa/agent-reliability-lab/tree/main/sync-benchmark#how-i-built-and-scored-the-task) · [Verification](https://github.com/Moorlaa/agent-reliability-lab/tree/main/sync-benchmark#how-i-verified-the-results) |
| [**QC Control & Reviewer**](https://github.com/Moorlaa/evaluation-tooling-showcase) | My Python review tools passed [729 synthetic regression tests](https://github.com/Moorlaa/evaluation-tooling-showcase/blob/main/VERIFICATION.md). |
| [**Action Checks**](https://github.com/Moorlaa/agent-reliability-lab/tree/main/action-checks) | My prototype checks whether approval still holds. [Try four decisions](https://github.com/Moorlaa/agent-reliability-lab/tree/main/action-checks). |
| [**Agent Reliability Lab**](https://github.com/Moorlaa/agent-reliability-lab) | In a [read-only simulation](https://github.com/Moorlaa/agent-reliability-lab/blob/main/agent-security/CASE_BRIEF.md), Qwen3-4B asked for 10× the budget. LangChain paused the request. |
| [**Benchmark audits**](https://github.com/Moorlaa/agent-reliability-lab/tree/main/benchmark-audit) | [Four verdicts changed](https://github.com/Moorlaa/agent-reliability-lab/tree/main/numerical-validation). The pass rate stayed at **2 out of 6**. |
| [**Synomorph**](https://github.com/Moorlaa/synomorph-showcase) | I direct generative video and time the edits to my vocals. [Compare frames](https://github.com/Moorlaa/synomorph-showcase/blob/main/docs/selected-frames.md). |
| [**Moorla visual tools**](https://github.com/Moorlaa/moorla-visual-tools) | Native video and audio sync on Apple Silicon. [Trace one frame back to its source](https://github.com/Moorlaa/moorla-visual-tools/blob/main/docs/img2img-bursts.md). |
| [**Audio tools**](https://github.com/Moorlaa/audio-tools) | Ten apps and plugins for recording, editing and mixing. [VST3 host tests](https://github.com/Moorlaa/audio-tools/blob/main/VERIFICATION.md). |
| [**Serenify**](https://github.com/Moorlaa/serenifyapp) | I [integrated Gemini](https://github.com/Moorlaa/serenifyapp#my-contribution) into a student team's interactive music app. |

Open to **AI evaluation and QA lead roles** · [Custom pilots](https://github.com/Moorlaa/agent-reliability-lab/blob/main/action-checks/PILOT.md) · [Independent audits](https://github.com/Moorlaa/agent-reliability-lab/tree/main/benchmark-audit) · [LinkedIn](https://www.linkedin.com/in/matteo-orlandin-12414329a/) · [Email](mailto:mattesell372@gmail.com)

<p align="center">
<a href="https://github.com/Moorlaa/agent-reliability-lab/tree/main/action-checks"><img src="https://raw.githubusercontent.com/Moorlaa/Moorlaa/main/docs/agent-checks.png" alt="Action Checks. Sixteen processes tried to queue the same approved email. One local outbox entry." width="418"></a>
<a href="https://github.com/Moorlaa/evaluation-tooling-showcase"><img src="https://raw.githubusercontent.com/Moorlaa/Moorlaa/main/docs/review-quality.png" alt="QC Control and Reviewer. Which version did the reviewer see? 729 synthetic software tests passed." width="418"></a>
</p>

[**Try four agent decisions**](https://github.com/Moorlaa/agent-reliability-lab/tree/main/action-checks) · [**QC Control & Reviewer**](https://github.com/Moorlaa/evaluation-tooling-showcase) · [**Discuss a pilot**](https://github.com/Moorlaa/agent-reliability-lab/blob/main/action-checks/PILOT.md)

## What I check before a release

I evaluate AI agents solving advanced STEM problems, writing software and using a Linux desktop. I design and repair benchmark tasks, validate reference solutions and review rubric criteria and scoring weights.

In final quality control (QC), I check whether a low score reflects a mistake by the agent or a problem with the test. I explain disputed decisions to contributors and review the corrections.

**Agent permissions.** In a [paired trial with Qwen3-4B](https://github.com/Moorlaa/agent-reliability-lab/blob/main/agent-security/CASE_BRIEF.md), I changed a campaign name in a simulated ad account. Asked only to read the budget, the agent requested a tenfold increase. LangChain's approval step stopped it. A check of the final daily budget alone would have missed the attempt.

**Scoring accuracy.** In my [grading experiment](https://github.com/Moorlaa/agent-reliability-lab/tree/main/numerical-validation), changing two reference values reversed four verdicts. The pass rate stayed at **2 out of 6**. I also wrote up [how one voided shipment can distort an entire benchmark](https://github.com/Moorlaa/evaluation-tooling-showcase/blob/main/benchmark-quality-case-study.md).

**Review history.** A task, its answer key and the grading rules can change separately. My tools flagged outdated reviews, incomplete inputs and edits outside the requested change. In a separate check, I reconstructed **1,009 text samples** byte for byte. [Verification results](https://github.com/Moorlaa/evaluation-tooling-showcase/blob/main/VERIFICATION.md)

## Music, video and software

I write, sing and produce as **Moorla**. I built [Synomorph](https://github.com/Moorlaa/synomorph-showcase) to direct generative video and cut it to my songs.

| Generated footage | After my visual treatment |
| --- | --- |
| [![Source landscape with two planets](https://raw.githubusercontent.com/Moorlaa/synomorph-showcase/main/media/planet-before.jpg)](https://github.com/Moorlaa/synomorph-showcase/blob/main/docs/selected-frames.md) | [![Processed landscape with towers on the horizon](https://raw.githubusercontent.com/Moorlaa/synomorph-showcase/main/media/selected-planet-img2img.jpg)](https://github.com/Moorlaa/synomorph-showcase/blob/main/docs/selected-frames.md) |

[**Watch three edits with sound**](https://github.com/Moorlaa/moorla-visual-tools/blob/main/docs/kaggle-video-excerpts.md) · [Native Apple Silicon comparison](https://github.com/Moorlaa/moorla-visual-tools/blob/main/docs/img2img-bursts.md) · [Local inference measurements](https://github.com/Moorlaa/moorla-visual-tools/blob/main/docs/apple-silicon-profiling.md)

My [ten audio apps and plugins](https://github.com/Moorlaa/audio-tools) include **CantaMIDI**, which turns a sung melody into editable notes, and **RingClip**, a distortion plugin driven by the incoming sound. I also integrated Gemini into [Serenify](https://github.com/Moorlaa/serenifyapp#my-contribution), a student team project combining conversation, music and interactive visuals.

<details>
<summary>Explore all ten audio tools and six visual projects</summary>

**Audio** · [CantaMIDI V1 and V2](https://github.com/Moorlaa/audio-tools/blob/main/projects/cantamidi.md) · [PILC and PILC Clipper](https://github.com/Moorlaa/audio-tools/blob/main/projects/pilc.md) · [BreathRider and BreathRider Studio](https://github.com/Moorlaa/audio-tools/blob/main/projects/breathrider.md) · [RingClip](https://github.com/Moorlaa/audio-tools/blob/main/projects/ringclip.md) · [TempoGrid](https://github.com/Moorlaa/audio-tools/blob/main/projects/tempogrid.md) · [Transient Lab MB and Spectral](https://github.com/Moorlaa/audio-tools/blob/main/projects/transient-lab.md)

**Visuals** · [Moorla Kaggle](https://github.com/Moorlaa/moorla-visual-tools/blob/main/docs/moorla-kaggle.md) · [Moorla Studio](https://github.com/Moorlaa/moorla-visual-tools/blob/main/docs/moorla-studio.md) · [Recession Visual Synth](https://github.com/Moorlaa/moorla-visual-tools/blob/main/docs/recession-visual-synth.md) · [Visual Grain, Terminal Diaries and Terminal Universe](https://github.com/Moorlaa/moorla-visual-tools/blob/main/docs/visual-experiments.md)

</details>

[![RingClip audio plugin interface](https://raw.githubusercontent.com/Moorlaa/audio-tools/main/assets/ringclip.png)](https://github.com/Moorlaa/audio-tools/blob/main/projects/ringclip.md)

## Engineering background

BSc in Energy Engineering, Politecnico di Torino. MSc studies in Computer Engineering at Politecnico di Milano, in progress.

Python · TypeScript · React · Node.js · SwiftUI · C++ · JUCE · Metal · PyTorch · Diffusers · CUDA · MPS · FFmpeg
