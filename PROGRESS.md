# PROGRESS (read this first)

## Who and what
- Owner: Digant08 (GitHub), IIT Roorkee student, college open-project "Voice Cloning" (mentor: Krishan Kant Bansal, repo kkBansal1503/Voice-Cloning_TL)
- Project: Voice Cloning & Speech Synthesis Studio = DSP basics + zero-shot voice cloning + web UI
- Mentor advice: start with zero-shot voice cloning. He also shared a 4-speaker dataset (optional, link in WhatsApp group, not needed).

## Rules for Claude (the assistant)
1. The owner is a complete beginner at GitHub and Colab. He wants only a short overview of concepts. Claude does the heavy work (code, notebook, README).
2. Every instruction must be exact click-by-click, one step at a time (tap this, go here, type this). Use the GitHub website only, no git commands.
3. After each step say what the screen should look like, and add a "Stuck?" line with common problems and fixes. He avoids screenshots (they use up his Claude limit); for errors he pastes text.
4. Give complete pieces of work at once, not tiny fixes.
5. Confirm main decisions with him before going ahead.
6. After every milestone, give him the updated PROGRESS.md text and the click steps to replace the file.

## Decisions
- Model: XTTS-v2 (voice from ~6 s sample, English/Hindi). Verify current install steps before using (the Coqui project changed hands).
- Where it runs: Google Colab free GPU, one notebook, run with Runtime > Run all
- DSP part: one script plotting waveform, FFT, spectrogram, mel-spectrogram of his voice sample, with 1-line explanations
- UI: Gradio, original vs cloned waveform and spectrogram side by side
- Only his own voice (or with consent) is cloned

## GitHub workflow (from Contribute.md in the mentor's repo)
- His fork: github.com/Digant08/Voice-Cloning_TL, working branch: Digant08
- First PR goes against main of the mentor's repo.
- After the mentor creates branch "Digant08" in HIS repo, all later PRs go against that branch, never main.
- Later work: new branch named Digant08-<topic> created from upstream/Digant08, PR base = Digant08.

## Done
- [x] Forked the repo
- [x] Created branch Digant08
- [x] README.md written
- [x] requirements.txt added
- [x] PROGRESS.md added

## Current step
- Open first PR (base: kkBansal1503/Voice-Cloning_TL main, compare: Digant08). Update this line when opened.

## Next steps
1. Wait for the mentor to create branch Digant08 in his repo
2. Week 1 DSP script (waveform, FFT, spectrogram)
3. Colab notebook with XTTS-v2 cloning
4. Gradio UI
5. Final README with screenshots, PR against branch Digant08

## Problems and fixes so far
- none yet
