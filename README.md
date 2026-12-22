# Mirror Guard Chat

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
