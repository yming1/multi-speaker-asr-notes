# Open questions about overlapping speech and ASR

This document lists the main questions that keep coming up when ASR fails in overlapping speech.

---

## 1. The basic failure

When two or more people talk at the same time, ASR often:
- follows only one speaker
- misses words from others
- repeats phrases
- mixes context between speakers

This does not happen when speakers take turns.

The boundary is clear:  
the system breaks when speech overlaps in time.

---

## 2. Why separation makes things worse

Speech separation was tested using SpeechBrain.

After separation:
- the audio sounds clear to human ears
- each speaker seems understandable

But when this audio is sent to Whisper:
- recognition gets worse
- many words are missing
- meaning becomes unstable

Questions that come up:
- Is the separated audio too unnatural for the model?
- Does separation change timing or frequency details Whisper relies on?
- Are these models trained mostly on natural mixtures, not separated signals?

---

## 3. "Sounds clear" vs "can be recognized"

A repeated observation is this gap:

**Audio that sounds clear to people is not always audio that ASR can recognize.**

This suggests the problem is not:
- noise level
- volume
- missing information

It may be about:
- sound details the model relies on
- patterns the model expects from real speech
- assumptions in how audio is fed into the model

What exactly does Whisper expect to see?

---

## 4. Limits of tuning

A lot of tuning was done in Whisper and WhisperX:
- VAD behavior
- alignment settings
- chunk size and overlap

This helps in single-speaker audio.

In overlapping speech:
- tuning has very limited effect
- the same failures keep appearing

This suggests the issue is not just a bad setting.

---

## 5. Errors get worse over time

When people talk at the same time, small early errors often grow:
- the meaning slowly shifts
- the same words repeat
- later parts get much worse

Questions:
- Does the model react too strongly to early mistakes?
- Once things go wrong, can it recover at all?

---

## 6. Are we solving the wrong problem?

I try to:
1. separate speakers first
2. then run ASR on each stream

But this approach keeps failing here.

Open questions:
- Should overlap be removed at all?
- Should ASR handle overlap directly?
- Is there a better approach than "separate then transcribe"?

---

## Closing note

This document reflects the current state of exploration.

It records:
- where the system breaks
- which approaches did not help
- which parts still feel unclear

These observations guide what to look at next.
