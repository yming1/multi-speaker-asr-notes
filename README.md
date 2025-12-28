# Why ASR breaks when people talk at the same time

## The main issue

While using Whisper based ASR to generate subtitles, I noticed one very clear pattern:

**When one people speaks, the results are mostly fine.  
But when two or more people speak at the same time, the system breaks very quickly.**

This happens again and again.  It is not a rare case.

I tried many things that seem reasonable:
- speaker diarization (pyannote)
- speech separation (SpeechBrain)
- audio cleaning and enhancement
- lots of tuning in Whisper WhisperX and fast Whisper

None of these really fixed the problem.  
Some of them even made the output worse.

This repo is not about a finished solution.  
It is about trying to understand **why the system fails in this case**.

---

## Why I care about this

In clean audio, or in conversations where people speak one by one, Whisper works well enough.

But real conversations are messy:
- people interrupt
- people talk over each other
- short overlaps happen all the time

When overlap appears:
- the system often locks onto only one speaker
- words are missed or repeated
- meaning jumps around
- subtitles quickly become unusable

Instead of adding more fixes on top, I wanted to step back and ask:

**What assumption breaks when speech overlaps in time?**

---

## How the system is set up

The system was built with two simple goals:
- save resources
- make it easy to scale later

It has three main parts:

### Frontend
- Static web frontend using Cloudflare
- Files hosted on GitHub
- No heavy work done here

### VPS
- Gets requests from the frontend
- Downloads files
- Uses ffmpeg to extract audio
- Only does light work

### GPU workers
- Separate machines with GPUs (RTX 4090 24G and Tesla P4 8G)
- Run in Docker
- Check the VPS every 5 seconds for new tasks
- Run ASR and upload subtitle results

Heavy work stays on the GPU machines.  
The VPS stays simple.

---

## Making sure the setup is stable

Before looking at overlapping speech, I tried to make the system as stable as possible in easy cases.

This included:
- running large-v3 model on both RTX 4090(24GB) and Tesla P4(8GB)
- moving VAD to CPU so it does not affect GPU ASR
- testing different audio chunk sizes

The final setup uses:
- chunks of about 60 seconds
- a small overlap between chunks

These choices were made to balance processing speed, memory limits, and subtitle.

---

## One clear boundary

One thing is very clear:

- **Many speakers, but one at a time** → mostly works  
- **Many speakers at the same time** → breaks fast  

So the problem is not:
- how many speakers there are
- switching between speakers
- long audio by itself

It is specifically about **time overlap in speech**.

---

## Where things stand now

- This is an exploration, not a product
- Overlapping speech is still not solved here
- Failed results are treated as useful information

More details and open questions are in `open_questions.md`.

---

## Final note

This repo is not here to show a perfect system.

It is here to show:
- where things break
- what simple ideas did not work
- what questions are still open

Understanding these failures feels more important than forcing a quick fix.
