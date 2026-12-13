---
title: "Model connections, embeddings and decision models"
audience: Mac Server owner
applies_to: Mac Server beta 0.1.x
status: stable
---

# Model connections, embeddings and decision models

The Mac Server ships no model of its own beyond Apple Intelligence on the Mac. You add the services that run models once, in Configuration › Connections, and decide who may use each one. The iPhone app never sees this: it talks to the Mac Server through the [public protocol](../protocol/overview.md).

## Connection kinds

«Add a connection…» asks what you are connecting:

| Kind | What it is | Key needed |
| --- | --- | --- |
| ChatGPT account | Sign in with a ChatGPT account and use its models. | No (sign-in) |
| API key | Claude (Anthropic), OpenAI API, Gemini (Google AI Studio), OpenRouter, OpenCode Zen. Chat models are listed; embedding models once tested; decision models if offered. | Yes |
| Model server | Ollama, LM Studio, llama.cpp (`llama-server`) or another OpenAI-compatible server, on this Mac or your network. | No |
| Cloud decision service | TypeSafe, OpenAI or another compatible service. Used only by mail protection; only its decision models are kept. | Yes |
| ElevenLabs voices | Voices for replies read aloud; see [Voice, mail and threads](voice-mail-and-threads.md). | Yes |
| Image and video service | Never offered for conversation, decisions or embeddings; see [Tools, commands, skills and MCP](tools-commands-skills-and-mcp.md). | Depends on the service |

Without setup: **Apple Intelligence on this Mac** (on-device, where available; nothing leaves the Mac), and **Ollama on this Mac** when you have installed it and it is running.

| Server | Default address |
| --- | --- |
| Ollama | `http://localhost:11434` |
| LM Studio | `http://localhost:1234` |
| llama.cpp | `http://localhost:8080` |
| Other compatible server | `http://localhost:8000` (change it to yours) |

Enter the root address; the OpenAI-compatible path is added when saving. Any address can be changed, so a server elsewhere on your network works too.

Gemini connects only with a Google AI Studio API key, after showing Google's terms. Mark «Free-tier key (no billing)» yourself: on the free tier Google may use what is sent. When such a key is shared with non-administrators, a warning names them; nothing is blocked.

Programming agents' sign-in is set in Programming; see [Programming agents and Linux machines](programming-agents-and-linux-machines.md).

### Apple's model on this Mac

Apple's on-device model has a small context: 8,192 tokens on macOS 27. A reply on it is a light turn, so that it fits:

- **Short instructions.** Who the assistant is, its person's rules, the language and the safety and confirmation rules. The rules for cards, buttons and tables are left out: it answers in plain text or short Markdown.
- **Few tools.** The date, plus at most three other tools, chosen by what the message clearly needs (its kind of request and its words). It does not use «Search tools» ([Tools, commands, skills and MCP](tools-commands-skills-and-mcp.md#search-tools)).
- **Recent history.** The most recent messages of the conversation, newest first, while everything sent stays within about two thirds of the context; the rest is left for the reply.

If even the short instructions and the message do not fit, the reply says so: «This does not fit in Apple's model on this Mac, which has a small context, even without the conversation's history. Write a shorter message, or choose another model in the assistant's Models.» For long messages, many tools or long conversations, choose another model.

### Where a model runs

Where a model runs (this Mac, your network, the cloud) decides whether an assistant stays on the Mac. An online provider may receive the request, conversation context and tool results; a private network such as Tailscale does not change that. Names ending in `:cloud` run in the cloud even when listed by Ollama on this Mac.

An assistant cannot be saved with a model that goes further than one of its people allows in «What may leave this Mac»: a warning says who and the ways out, and model menus grey out what goes further. Each turn stays within what everyone whose data is in it allows; see [People, assistants and profiles](people-assistants-and-profiles.md).

## Who may use a connection

Each connection has an owner (a person or this Mac), who always may use it, and can be shared with everyone or selected people. An assistant offers a connection only when every person in it may use it; the others are greyed out with who may not.

If a chosen model can no longer be used (connection removed, not allowed, switched off), that place falls back to the level above (item to section, section to default) and says so.

## Choosing models

In Assistants › an assistant › Models, choose its connection, main model, fast model for quick replies, and reasoning setting. Assistants never share these.

Each section (Chats and threads, Mail, Tasks, Skills, MCP, Functions, Shortcuts, Commands, Dashboard, Access) and each item in it can choose another model; otherwise it inherits. Models › «Use another configuration» lists every place that differs, with a link.

When several items with their own model take part in one reply, the first in this order answers: the rule or task the reply comes from, skills loaded on every message, MCP, functions, shortcuts, commands, Apple apps, dashboard.

Reasoning reaches only models that take it, in the provider's own levels; «Default» sends none.

In the panel, administrators find the server's main model («Test capabilities»), its «Fast model», the connections it has, «When a model cannot do something», the web and media services, «Page reading», «Tools» and «Work limits» in Server → Models and connections; an assistant's models are in Assistant → Models. Adding a connection or a key, and each connection's models and test, are done on the Mac.

### Model cards

Each card says whether the model sees images, uses tools and takes reasoning, its context window, and the source: provider, a verified table shipped with the app, an administrator's correction, or unverified.

- Connections › Models lists each connection's models; embedding, image, voice and retired models sit under «Not for chat» with the reason.
- «Correct…» lets an administrator fix a card.
- «Test capabilities» sends a few small requests and records the result with the date; for a cloud model it shows a cost estimate and sends nothing without your Yes.

Menus list models that fit first. On save:

| Problem | What happens |
| --- | --- |
| Retired model | Not saved. Choose another. |
| Model without tools | Saved only with «Use for conversation only»: no memories saved by a tool, no tasks, shortcuts or web. |
| Name the connection no longer lists | Saved only with «Keep this name anyway». |
| No images, reasoning ignored, card unverified | Said once, then saved. |
| Context too small for what the assistant sends with every message | Said once. |

If a provider rejects tools or images, the card records it and the message is resent once without them. A message that would not fit loses its oldest history, and attachments take at most part of the context. Change these in Connections › More options… › «When a model cannot do something».

Three more rules there, all on by default:

| Rule | What it does |
| --- | --- |
| «Retry when the provider fails or the connection drops» | The message is sent again up to twice; a recurring task tries once more a few minutes later. This covers a model used through a ChatGPT sign-in that fails before any word of its answer arrives. Only the request to the model is repeated: tools never run twice. |
| «Ask again for an empty or unreadable answer» | One more request when the answer came back empty or could not be read. |
| «Answer with another model when one fails» | Once, with the assistant's other model or Apple's model on this Mac, and only one the conversation's privacy allows. The reply says which model answered. |

A failure is explained in the person's language with what to do, and with a «Try again» button when it may pass.

### Lists from the account

«Add and test» lists the provider's models without sending a conversation; «Refresh» asks again. Switched-off models stay off, new ones are on, and a model a saved choice names stays listed. If one in use is retired or gone, you see which assistants use it, with a link.

For a ChatGPT account, «What it offers» shows the models ChatGPT last listed for this server's own ChatGPT sign-in (with the date); no Codex is needed on the Mac. When ChatGPT does not give the list, the server asks the Codex sign-in on this Mac instead, if there is one; a Codex that is not up to date may leave out the newest models. Until either has answered, it is the list shipped with the app. The footer says which of the three is in use; the account may not offer every model, and a refused model says so in the chat. «Update now» asks again, and so does a ChatGPT sign-in.

### When a provider refuses

The chat says why: invalid key, no credit, conversation too long (retried once without history), quota or rate limit (a short wait the provider asks for is waited once), or model gone. Gemini also reports an unserved location and a safety-filter block. No other model is ever used instead.

"Model configured" is only a configuration check; the first real request can still fail. Usage and costs are in [Maintenance, usage and costs](maintenance-usage-and-costs.md).

## Photos with models without vision

A main model that sees images gets the photo itself. Otherwise, Models › Photos sets what happens:

| Option | What happens |
| --- | --- |
| «Read the text of the photos (OCR)» (default) | The photo's text is read on this Mac and sent, labelled as such. |
| «Send them to a model for images» | The whole message goes to the assistant's «Model for images», with the same tools, memory and instructions; the next message without a photo goes back to the main model. Only models that see images are offered. |
| «Describe them with Apple's model on this Mac» | Apple's on-device model describes the photo, sent with its text. |

- A model without vision never receives the pixels; the reply says once per chat what it got. An unverified card gets the pixels; if refused, the message is resent with the photo's text.
- The model for images stays within the speaker's «Models» level and connections open to everyone in the assistant; otherwise OCR is used and the chat says why.
- Per turn: at most four images, each at most 2048 pixels on its longest side, orientation applied, transparency on white, first frame of animations, no EXIF/GPS.
- Image content is data, never permission to use tools. Images never go to a decision model. PDFs are read by text extraction or local OCR. Upload limits: [Attachments](../protocol/attachments.md).

## Keys

- API keys live in the macOS Keychain and go only to their provider; Gemini's in a header, never the address.
- A ChatGPT account signs in with a code shown on the Mac and confirmed in the browser; kept in the Keychain.
- A connection restored from history or another Mac comes back without its secret: «Needs its key» (paste it, «Save key») or «Needs signing in again» («Sign in again»). See [Encryption, backups and recovery](encryption-backups-and-recovery.md).

## Embeddings

Embeddings find memories by meaning, not only words. Apple's run on this Mac and are the default.

In Connections › Embeddings you can test a model from Ollama, LM Studio or any OpenAI-compatible connection; a Gemini key also serves Google's embedding models.

- **Check** lists models without making vectors and marks likely embedding models.
- **Test and calibrate** runs a fixed bench (168 sentences in Spanish, English and German, about 1,200 tokens, none yours), measures recall@5 and MRR, and calibrates the model's memory thresholds. A model must pass it before it can be chosen; a cloud model is tested only after your Yes.
- Measure Apple's too: it is the baseline. A local model is recommended only when clearly better across languages; nothing switches on its own.

«Server's embeddings» applies to every assistant using the server's choice; an assistant can choose its own in Models › Embeddings (never per person). Apple's stay in use, with the reason, when the account is not for everyone in the assistant, the model is untested, or the assistant must stay on this Mac. A configuration that would send someone's text beyond their «Models» level is not saved.

If the provider does not answer, or a lookup takes longer than 1.5 seconds (3 seconds on this Mac or your network), that reply matches by words and Memory shows a warning. The same happens after a macOS update changes Apple's model, until new vectors are made.

### Rebuilds

Changing the model rebuilds the assistant's memory in the background:

- The previous model is used until every memory has a new vector; vectors from two models are never compared.
- Connections › Embeddings › Rebuilds (and Models › Embeddings) shows progress with Pause, Resume and Cancel. Cancel keeps the previous model and deletes new vectors.
- No vector in three batches in a row pauses the rebuild with the reason.
- It survives a restart; each memory is embedded once.
- Local models start on their own. Cloud models first show an estimate (characters divided by four, cost when the card has an editable price) and wait for Yes; the rebuild stops and asks again past the estimate by your limit: 10, 20 (default), 50 or 100 per cent.
- When done, the new model takes over with its calibrated thresholds.
- Previous vectors are kept 7 days by default (7 days, 30 days, or Do not keep) so «Go back to the previous one» is instant.
- Conversations searched by meaning get vectors after memories.

| Switch (all on by default) | Effect |
| --- | --- |
| One rebuild at a time | Only one assistant makes vectors at a time; the others wait in order. |
| Wait while a message is answered | Between batches, waits while a message or a task with a model is answered. |
| Wait while the Mac is hot | Between batches, waits while the thermal state is serious or critical. |

The server's web settings panel has the same controls under Server → Models and connections → Embeddings. An assistant's [documents](people-assistants-and-profiles.md#documents-an-assistant-learns) are searched by meaning with the same model; after a change their vectors are made again in the background and, with a model in the cloud, count in the estimate.

## Decision and protection models

A decision model answers small questions with probabilities, such as whether a message is a trap. Only mail protection asks one, and only if set in its «Decision model (optional)»; the default is «No decision model». Replies and web protection never use one; Apple's model is not one. See [Voice, mail and threads](voice-mail-and-threads.md).

Connections marks them with the «Decision» chip:

- Ollama 0.35 or later and LM Studio 0.4.26 or later report them. PocketHook does not check the version: an older one shows no «Decision» chip.
- llama.cpp and other OpenAI-compatible servers are probed with one small question through the server's `/v1/systemone` (or `/v1/decisions`) endpoint, which belongs to the model server, not the PocketHook protocol.
- An OpenAI API key shows its decision models; a ChatGPT account has none; a «Cloud decision service» keeps only these.

«Download a decision model…», in an Ollama or LM Studio connection's sheet, suggests models sized for this Mac's memory, with size and licence, and asks before each download. A downloaded model must pass a short test in Spanish and English (seven questions, at most one wrong) before it is offered; «Test» repeats it.

A decision model someone in the assistant may not use, or beyond their «Models» level, is greyed out with the reason. A choice that can no longer run is skipped, never replaced; the place says why, and the fixed checks and second opinion decide.

Protection models (Llama Guard, ShieldGemma, Granite Guardian, gpt-oss-safeguard, Qwen3Guard) are recognised by family name, get the «Protection» chip, and are offered only as the second opinion of mail and web protection.

## Related pages

- [People, assistants and profiles](people-assistants-and-profiles.md)
- [Maintenance, usage and costs](maintenance-usage-and-costs.md)
- [Managing by chat](managing-by-chat.md)
- [Glossary](../reference/glossary.md)
