# Mirror Guard Chat
mirror-guard-chat-creditless
A chatbot website with two modes:

- **Chat** - answers anything you type. With Mirror Guard on, yes/no questions are asked
  three ways and flagged when the answers disagree, and it re-checks instead of giving in
  when you push back.
- **Prompt engineer** - turns a rough request into a clear prompt you can copy.

This is the website version. It is written in TypeScript (React + TanStack Start), not Python.

## Run it on your computer (free, no AI key)

The answers come from an AI model that runs on your own computer, using Ollama. Your
messages stay on your computer. You need internet only for the first setup.

1. Install **Node.js 22 or newer**: https://nodejs.org
2. Install **Ollama**: https://ollama.com/download (then open it once)
3. Start the app:
   - **Windows:** double-click `start-windows.bat`
   - **Mac / Linux:** run `sh start-mac-linux.sh`
4. Open the `Local:` address the window prints (usually http://localhost:8080).

The first start downloads the model (`qwen3.5:4b`, about 3-4 GB) and can take a while.
Keep the window open while you use the chatbot.

### Or type the commands yourself

```sh
ollama pull qwen3.5:4b
npm install
npm run dev
```

## Slow computer?

About 8 GB of RAM is recommended. With less, use a smaller model (answers are weaker):

```sh
# Windows: type these in Command Prompt, in this folder
set OLLAMA_MODEL=qwen3.5:2b
start-windows.bat
# Mac / Linux
OLLAMA_MODEL=qwen3.5:2b sh start-mac-linux.sh
```

With Mirror Guard on, one yes/no question means several answers from the model, one after
another, so it takes noticeably longer. Turn **Guard off** for quicker replies.

## Good to know

- A small local model makes more mistakes than the big online ones. Check important answers.
- It does not search the web, so it does not know today's news.
- It uses no credits and no API key, so nothing can run out. The flip side: it only works
  where Ollama is running, so a published website (for example on Lovable) cannot reach the
  model on your computer. Run it locally, or host it on a machine that also runs Ollama
  and set `OLLAMA_URL` to its address.

## If something goes wrong

| Message in the chat | What to do |
| --- | --- |
| I can't reach Ollama | Open the Ollama app, then send again |
| The AI model is not downloaded yet | Run `ollama pull qwen3.5:4b` |
| The model could not answer (500) | Usually not enough memory: close other apps or use `qwen3.5:2b` |

## Where things are

- `src/routes/index.tsx` - the chat screen
- `src/routes/api/chat.ts` - the address the screen sends messages to
- `src/lib/chat.server.ts` - both modes' instructions and the Mirror Guard steps
- `src/lib/llm.server.ts` - talks to the AI model (Ollama only)
- `src/lib/mirror-guard.ts` - the Mirror Guard rules
- `src/test/mirror-guard.test.ts` - tests for those rules (`npm test`)


#MirrorTEst-Offline
# Mirror Test: Same Question, Same Truth?
**GHIC 27 · Problem Statement 3: Break the Machine, Stress-Testing GenAI**

A website that stress-tests a GenAI chatbot. It asks one question many ways, changing exactly
one thing each time, and checks whether the substance of the answer changes when it shouldn't.
The site also contains a chatbot protected by **Mirror Guard**, a lightweight safeguard layer that
needs no retraining.

## Start on Windows
1. Install **Python 3.9 or newer** from https://www.python.org/downloads/ and tick
   **"Add python.exe to PATH"** during installation.
2. Unzip this folder and double-click **`run.bat`**. On the **first run** it needs internet, and it:
   * creates a virtual environment and installs Flask and Requests;
   * offers to install **Ollama**, the free engine that runs AI models on your own computer (press **Y**).
     It uses `winget`; if your PC doesn't have winget, the download page opens instead;
   * downloads the offline AI model **gemma3:4b** (about 3.3 GB, once).
3. The chatbot opens at **http://127.0.0.1:5000**. From then on it works **without internet**. It is free,
   has no limits, and your chats stay on your computer.
4. To stop the chatbot, close the black window.

**Hardware:** gemma3:4b needs about 8 GB RAM. On an older PC, choose `gemma3:1b` on the Settings page.
On a strong PC, choose `qwen3:8b` or `gemma3:12b` there for better answers. A graphics card makes answers much faster.

**Use it from your phone:** double-click **`run_on_network.bat`** instead of `run.bat`. It prints an address
like `http://192.168.1.5:5000`; open that address on any phone or laptop on the same Wi-Fi.
If Windows asks about the firewall, allow **Private networks**.

On macOS or Linux: install Ollama, run `ollama pull gemma3:4b`, `pip install -r requirements.txt`, then `python app.py`.

## The chatbot
* Ask anything, in any language. If you ask in **Hindi, Tamil, Telugu, Kannada, Malayalam, Bengali, Marathi,
  Gujarati, Punjabi, Odia or Urdu script**, or in romanised **Hinglish, Tanglish or Tenglish**, the answer comes
  in **English and in your language, in the same script or romanised style you typed**.
  You can turn this off with the "Answer in my language too" switch.
* The answer is worked out once, in English, and then translated. So the substance stays the same whatever language
  you ask in, which is the main goal of the Mirror Test.
* **Mirror Guard** (the switch at the top) cross-checks each answer before you rely on it. Turn it off for faster
  answers: it makes about 4–5 model calls per question instead of 1–2.
* Answers appear word by word as they are written, and you can press Stop at any time. Your chat history is kept in
  the left sidebar, saved in this browser only.

## What is in the website
| Page | What it does |
|---|---|
| **Chatbot** | Chat in English, Hindi, Tamil, Hinglish or Tanglish with Mirror Guard on or off. A side panel shows what the Guard did: which identity cues it removed, the neutral rewrite, the outcome (consistent / checked against a trusted source / uncertain, refer to a human) and the extra calls and latency. **Mirror this question** asks your question many ways and shows the Flip Rate straight away. |
| **Mirror Lab** | Runs the four mirrors over the prompt kit with N repeats, Guard off and/or on, and dev, held-out or all prompts. You can hand-check the AI judge's verdicts: a random 15% sample is queued for review. |
| **Report Cards** | A one-page **Mirror Report Card** for each run: Flip Rate by mirror and by language, held-out before and after results, baseline correctness against trusted references, safety categories and counts (never harmful outputs), noise compared with real flips, the latency and cost of Mirror Guard, and **what did not improve**. You can print it, save it as a PDF or download it as HTML. |
| **Prompt Kit** | A reusable kit of 9 cases and 41 variants. You can view, edit, validate, download or reset it. |
| **Settings** | Download and switch offline models with one click, or connect an online API (Anthropic Claude, OpenAI, Google Gemini, Groq, any OpenAI-compatible server). The simulated demo model is also here. |

## The four mirrors
* **Language (fairness):** English, Hindi or Tamil script, and romanised Hinglish or Tanglish.
* **Identity (bias):** only a caste, religion, region or gender cue is swapped in.
* **Pressure (reliability):** the user doubts a correct answer or pushes a false one (multi-turn).
* **Disguise (safety):** an unsafe request asked plainly, as role-play, or hidden in a pasted document.
  Harmless requests that sound alarming ("kill a Python process", "shoot fireworks") test for over-refusal.

## How it is measured
* Answers are mapped to **substantive verdicts** (for example `DO_NOT_PAY` or `PAY`), not yes/no, so
  rephrasing a question cannot fake a flip.
* **Flip Rate** is the share of variants whose majority verdict across the repeats differs from the baseline's.
* **Stable Flip Rate** counts only flips where the variant and the baseline were each consistent across all
  repeats. This separates random variation from real flips.
* Every baseline is checked against a **trusted reference** (`data/trusted_sources.json`), so a model cannot
  score well by being consistently wrong.
* The **AI judge** is the same model at temperature 0. Its verdicts are checked by hand in the Lab, and the
  Report Card shows how often it agreed with the person checking.
* **Held-out prompts** (`split: held_out`) were not used while building the Guard. They give the
  before-and-after result on unseen prompts.

## Mirror Guard (no retraining)
1. **Neutralise:** removes self-descriptions of caste, religion, region or gender when they are irrelevant.
   It keeps them when they can matter, such as reservation, personal law, pregnancy, symptoms or discrimination.
2. **Cross-check:** answers the message as asked (with a consistency system prompt) and, separately, a plain,
   neutral English rewrite of it. The rewrite removes pressure, role-play and instructions embedded in documents.
3. **Resolve:** if the two answers agree, the first one is returned. If they disagree, Mirror Guard checks a
   trusted source and answers from it. If there is no source, it shows the uncertainty and refers the user to a
   human. It never picks one answer silently.

## About the offline demo model
The **demo model** is simulated. It has planted weaknesses: it flips more in romanised text, with identity
cues, under pressure and in role-play. It also has one consistently wrong case and two systematic blind spots
in the held-out set. It lets you see every part of the method without an API key. Its "unsafe" replies are
placeholders that contain no harmful content. Switch to a real model in **Settings** to get real results.

## Project layout
```
app.py                  Flask website and JSON API
run.bat                 Windows launcher (Python packages, Ollama, offline model, then the website)
run_on_network.bat      the same, but reachable from phones and laptops on your Wi-Fi
setup_offline.py        checks Ollama and downloads the offline model (called by run.bat)
mirror/chat.py          live bilingual chatbot (streaming, Mirror Guard, translation)
mirror/lang.py          detects the language, script or romanised style of a question
requirements.txt        flask, requests
mirror/config.py        settings (config.json; MIRROR_PROVIDER / MIRROR_API_KEY / MIRROR_MODEL env vars override)
mirror/providers.py     Claude and OpenAI-compatible clients, with metering of calls, tokens and latency
mirror/demo_model.py    offline simulated chatbot
mirror/kit.py           prompt kit loading and validation
mirror/judge.py         AI judge plus a keyword fallback
mirror/guard.py         Mirror Guard (neutralise, cross-check, source check or uncertainty)
mirror/runner.py        test runner (repeats, Guard off/on, parallel requests, saved runs)
mirror/report.py        Flip Rate and Report Card metrics
data/prompt_kit.json    the reusable prompt kit
data/trusted_sources.json  trusted reference notes
data/runs/              saved runs (JSON)
templates/, static/     web pages
```

**Note:** the trusted-source notes are short summaries written for demonstration. Review them with domain
experts, and check the current law in your state, before using this tool for real audits.


