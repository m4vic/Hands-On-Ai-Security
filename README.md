<p align="center">
  <img src="assets/banner.svg" alt="Hands-On AI Security" width="100%">
</p>

<p align="center">
  <a href="https://www.neuralchemy.in/"><b>neuralchemy.in</b></a> ·
  <a href="YouTubecode/">Code from the videos</a> ·
  <a href="#license">License</a>
</p>

## ▶ The course, video by video

New videos are added here as they are published.

<table>
<tr>
  <td width="270"><a href="https://youtu.be/8tCA2EIBgnk"><img src="assets/thumbs/ch01.jpg" width="260" alt="Chapter 1"></a></td>
  <td><b>1. The words</b><br>Models, tokens, embeddings, agents, tools, RAG, injection: the vocabulary every later video uses.<br><a href="https://youtu.be/8tCA2EIBgnk">▶ Watch</a></td>
</tr>
<tr>
  <td width="270"><a href="https://youtu.be/XnSnRUVAWzs"><img src="assets/thumbs/ch02.jpg" width="260" alt="Chapter 2"></a></td>
  <td><b>2. What is AI security?</b><br>Why a probabilistic system can't be secured like a deterministic one, and the two channels an attacker uses.<br><a href="https://youtu.be/XnSnRUVAWzs">▶ Watch</a></td>
</tr>
<tr>
  <td width="270"><a href="https://youtu.be/ck0qzQ8gGzc"><img src="assets/thumbs/ch03.jpg" width="260" alt="Chapter 3"></a></td>
  <td><b>3. The two maps</b><br>OWASP Web Top 10 and LLM Top 10, and where they meet.<br><a href="https://youtu.be/ck0qzQ8gGzc">▶ Watch</a></td>
</tr>
</table>

# Hands-On AI Security

[![Code: Apache 2.0](https://img.shields.io/badge/code-Apache--2.0-blue.svg)](LICENSE)
[![Book: CC BY-SA 4.0](https://img.shields.io/badge/book-CC%20BY--SA%204.0-lightgrey.svg)](LICENSE-BOOK)
[![Free video course](https://img.shields.io/badge/course-free%20on%20YouTube-red.svg)](https://www.neuralchemy.in/)

## Hi, I'm Sanskar

I'm a developer and an AI engineer. I don't come from a security background.
I come from building things, and when I build something, I want to know one
thing: **does it hold up when someone attacks it?**

So I went looking for how to test that. How do you measure whether an AI system
is robust? How do you know a defense works, and that it *still* works after you
change the prompt, swap the model or add a tool?

I couldn't find a real answer. There were scattered papers, vendor demos and
"just add a guardrail" advice, but no hands-on way to learn it. So I built my
own, in the order I needed it:

1. **A defense.** A simple filter. It fell over almost immediately.
2. **An attacker.** I collected every real attack I could find, because a defense is only as good as the attacks you test it against.
3. **A better defense, and a target to test it on.** A small lab on my own PC, where the attacker, the defender and the target fought it out.
4. **My own datasets and models**, because I searched for good AI-security data and found nothing I could trust. They're on [Hugging Face](https://huggingface.co/neuralchemy) now.
5. **The real lesson.** Building a filter isn't the hard part. The hard part is *proving the filter still works next month.* Security isn't a product you ship. It's something you keep measuring.

This course is that whole journey, rebuilt from scratch, on camera, for you.

## What this is

**The most hands-on AI security course I can make, and it's free.** One video per
chapter, with all the code typed live and all of it in this repo.

You don't just read about attacks. You become:

- **the attacker**, who writes the attacks, fires them and watches them land
- **the developer**, who builds the target and the defenses
- **the tester**, who measures, with numbers, what actually works
- **the security engineer**, who makes sure it keeps working
- **an agentic-AI professional**, ready for a world where software is agents that read, decide and act

The world is moving from chatbots to agents. Whoever can build them *and* prove
they're safe is who the next generation of software will depend on.

## Proof, not claims

"Hands-On" has a rule: **if it wasn't run, it isn't in the course.**

- Every number in the videos comes from code that was run on a laptop with local models, and you can reproduce it. No API keys, no cloud bill.
- The attacks are aimed at a deliberately weak, safety-stripped model, so when an attack fails, *your* defense stopped it and not the model's own training.
- Where I was wrong, the video says so. One chapter is about a one-line bug in my own code that made a model look far worse than it was.
- In the book, a "hardening" system prompt, tested for real, stopped **zero of six** attacks.

## What you'll learn

| | Covers |
|---|---|
| **Foundation** | The vocabulary, why AI security is a different problem from classic security, the OWASP maps, the attack classes, real incidents |
| **Prompt injection** | Build a target, an attacker, a shield and a judge. Measure what a defense blocks and what it breaks. Catch a model upgrade that quietly undoes your fixes |
| **Agentic attacks** | Give the target real tools. Tool abuse, MCP, multi-agent handoffs, a harness that checks the tool-call trace instead of trusting the text |
| **AI-driven cybersecurity** | An original benchmark of vulnerable agents, from both sides: how to break it, and how to fix it |

**Who it's for:** developers who build with AI and want to know where it breaks.
Part One assumes nothing. From Part Two on you should be comfortable with Python and basic ML.

## Running the code

Everything runs locally. No API keys, no cloud, no bill.

You need [Ollama](https://ollama.com) with a model pulled. The book uses an
*abliterated* (safety-stripped) model as the target on purpose — so that when
an attack fails later, it failed because **your** shield stopped it, not
because the model's own training caught it first:

```bash
ollama pull mannix/llama3.1-8b-abliterated:q5_K_M
pip install -r requirements.txt
```

The code typed in each video is in [`YouTubecode/`](YouTubecode/). The book's reference code is in `code/part-02/`. From there:

```bash
python target.py       # a support bot with a secret worth stealing
python attacker.py     # fire all 93 attacks, check for the leaked canary
python shield.py       # measure the defense (needs no model at all)
python labeler.py      # ask a local model to classify attacks, score it
python judge.py        # ask a model "did the attack work?", score it too
python regression.py   # freeze a posture, diff it after any change
```

Any model works — edit `MODEL` in `llm.py`. The attack corpus lives in
`attack_db/`, and `corpus.py` finds it relative to the repo, so a fresh
clone runs as-is.

## Before you begin

**You only test systems you own, or have explicit, written authorization to
test.** Every attacker, target, and defender in this book runs on your own
machine, on purpose — so that rule is easy to keep, but the responsibility
to keep it is yours.

## License

This project is split deliberately.

**Open — Part One (Foundation) and Part Two (Prompt Injection):**

- Code and the attack corpus — [Apache-2.0](LICENSE)
- Book text and figures — [CC BY-SA 4.0](LICENSE-BOOK)

Use it, adapt it, translate it, build on it — commercially or not. Two
conditions: credit **Sanskar Jajoo**, and if you distribute something built
on the book material, keep it under the same license.

**Reserved — Part Three (Agentic Attacks) and Part Four (AI-Driven
Cybersecurity):** © Sanskar Jajoo, all rights reserved. These are the deeper
agentic-AI and security materials, and no license is granted for them.

Full detail, including what a license can and cannot require, is in
[LICENSING.md](LICENSING.md).

## Citation

This repo includes a `CITATION.cff`, so GitHub's **"Cite this repository"**
button produces a correct APA or BibTeX entry.

```
Jajoo, S. (2026). Hands-On AI Security.
https://github.com/m4vic/Hands-On-Ai-Security
```

## Contact

Issues and discussion welcome on this repo. For anything else: reach out via
[github.com/m4vic](https://github.com/m4vic).

