À VOIX HAUTE — the site as a standalone package
================================================

WHAT THIS IS
A French-learning site, A1 to C2, built around speaking: a cheatsheet of clickable
sentences, vocabulary, conjugation, topic dossiers, spoken games, and practice rooms
for DELF, DALF, TEF and TCF. It is entirely static: no server, no accounts.

TWO WAYS TO RUN IT
1. On a web host (best). Upload this whole folder to any static host that serves
   https (GitHub Pages, Netlify, Cloudflare Pages, a university web space) and open
   index.html.
2. From a computer. Open the single file "A voix haute.html", which holds the whole
   site, by double-clicking it. (index.html in this folder also opened from the disk
   in Chrome when tested; the single file is the safer choice for other browsers.)

WHAT WORKS BY ITSELF
Pages, dossiers, vocabulary, conjugation, games, the notebook (kept in the browser),
the local analysis of tenses and structure, and reading aloud with the browser's
French voice.

DICTATION
The site uses the browser's own speech recognition (Chrome, Edge and Safari have it;
in a browser without it, answers are typed). The browser sends the sound to its own
speech service. A page on https remembers the microphone permission; a page opened
from a file may ask again each time.

THE TUTOR: analyses, corrections, jury questions, new sentences
The tutor is written by an AI. Each visitor chooses the link in Réglages > Tuteur.

1. By hand, through any assistant (the default; nothing to set up).
   The page writes the request. The visitor pastes it into the assistant they already
   use — Claude, ChatGPT, Gemini, Grok, Le Chat, Copilot or any other — and pastes the
   answer back. The page turns it into the usual clickable cards. No key, no linked
   account: they are signed in as themselves on the assistant's own site or app.

2. A direct connection, so answers arrive in the page by themselves.
   - The visitor's own API key for Claude (Anthropic), ChatGPT's models (OpenAI),
     Gemini (Google) or Grok (xAI).
   - OpenRouter: one account for many models (Claude, GPT, Gemini, Grok, Mistral…).
     On an https host it can be linked with a sign-in button instead of a pasted key.
   - Mistral, listed but not verified for calls that come from a web page.
   - A model running on the visitor's own computer (Ollama, LM Studio).
   A service can at times refuse calls that come from a web page (OpenAI has had
   such outages). The page then says so and points to OpenRouter or to link 1.

3. No tutor.

There is no "Sign in with Claude" button, and none for ChatGPT: Anthropic does not let
third-party sites offer a claude.ai sign-in, and OpenAI's "Sign in with ChatGPT" is for
approved partner apps and locally run open-source apps. The site also exists inside
Claude as an artifact, shared separately by its owner, where the tutor is Claude itself.

KEYS AND PRIVACY
- A key is typed by the visitor, stays in their browser, and is sent only to the
  service they chose. The site has no server of its own.
- By default a key is forgotten when the tab closes. "Garder la clé sur cet appareil"
  keeps it in the browser's storage (on https or localhost only). Nobody should keep a
  key on a shared computer; a spending limit in the service's console is wise.
- Usage is billed by the service to the owner of the key, at its API prices. An API
  account is separate from a subscription to an assistant's app.
- The page carries a content security policy: it can talk only to the listed AI
  services and to localhost. To add a service, add its host to connect-src in
  index.html and an entry to PROV in js/standalone.js.
- The notebook and the settings live in the browser's storage. "Exporter une copie"
  in Réglages saves them to a file.

WHAT WAS NOT TESTED
The direct connections follow each service's public documentation and were checked
against stand-ins, not with real keys or a real microphone. If one of them
misbehaves, link 1 is unaffected.

LICENCES
See LICENCES.txt (fonts: SIL Open Font License; conjugation data: LGPL-LR).
