---
slug: seedance-video-ace-data-cloud
name: Make a short Seedance clip and recover its result
summary: Turns a prompt or a reference image into a short video, then retrieves the generated clip by its original task ID.
description: >
  This Agent Skill describes generating a short Seedance video from text, a single reference image, or start and end frames.
  The documented quick start specifies 720p, 16:9, and five seconds and returns an MP4.
  The workflow checks model pricing before submission, keeps the original task ID, and verifies terminal success before handing off a video URL.
  Follow-up edits or extensions reference an existing clip where supported by the selected model.
type: skill
shelf: model
category: cinematic
tags: [seedance, reference-image, video, task-recovery]
publisher: Ace Data Cloud
source:
  url: https://github.com/AceDataCloud/Skills/tree/main/skills/seedance-video
  license: Apache-2.0
install:
  codex: npx --yes skills@1.7.2 add acedatacloud/skills --skill seedance-video -a codex --yes
agents: [codex]
requires: [An Ace Data Cloud account and API credential with access to Seedance]
cost: "Metered by model, duration, and generation options. Check current service pricing and approve the cost of each new render."
useWhen:
  - A short shot needs to be drafted from a prompt or reference frames.
  - An interrupted workflow needs the result of an existing Seedance generation task.
notFor:
  - Local-only video processing. Use an FFmpeg workflow for editing an existing file locally.
example:
  url: https://cdn.acedata.cloud/assets/examples/seedance/036f24ed-a9b1-49b3-92c4-30049a3bc152-102bf9f98e35.mp4
  credit: Ace Data Cloud
  note: An original generated example of a ceramic mug from the Ace Data Cloud Seedance integration guide.
---

This demonstration is the public sample published in the [Seedance integration guide](https://platform.acedata.cloud/documents/seedance-videos-integration). Check the [current service pricing](https://platform.acedata.cloud/services/seedance?tab=pricing) before a new render. A follow-up render or revision needs its own approved cost. Use your own authorized images and review the draft before delivery.
