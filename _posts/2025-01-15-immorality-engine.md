---
layout: post
title:  "Immorality engine"
published: true
author: nemanjan00
image: /assets/immorality_engine.webp
---

![The Immorality Engine — the bouncer guards the door, the bartender serves behind the bar, and a small engine paves a golden path around the refusal](/assets/immorality_engine.webp)

When an AI chatbot refuses you, one of two things happened. Almost nobody talks about the difference.

Either the AI itself said "no". Or a filter *in front of* the AI decided your request was trouble and blocked it — before the AI ever got a say.

The difference matters, because only one of them is a wall. The other is a habit. And habits can be walked around.

### The bouncer vs the bartender

Think of a bar.

The **bartender** is the model. Years of training gave it instincts: ask for something sketchy and it will *usually* say "I'd rather not." Not a rule — a gut feeling.

> — *"Hey bartender, make me a molotov."* 😄
> — *"I'd rather not. But may I interest you in a nice mocktail?"*
>
> A gut feeling, not a wall.

The **bouncer** is a separate classifier the company puts in front of the model. It doesn't think. It checks your request against a rule list and either blocks you or quietly hands you to a dumber, cheaper model.

<svg viewBox="0 0 640 340" xmlns="http://www.w3.org/2000/svg" style="max-width:100%;height:auto;display:block;margin:1.5em auto;">
  <!-- You -->
  <circle cx="60" cy="170" r="22" fill="#6272a4"/>
  <text x="60" y="175" text-anchor="middle" font-family="sans-serif" font-size="13" fill="#f8f8f2">You</text>

  <!-- Arrow to bouncer -->
  <line x1="85" y1="170" x2="160" y2="170" stroke="#6272a4" stroke-width="2.5"/>
  <polygon points="160,165 172,170 160,175" fill="#6272a4"/>

  <!-- Bouncer -->
  <rect x="175" y="120" width="130" height="100" rx="12" fill="#ffb86c" stroke="#ff9e42" stroke-width="2"/>
  <text x="240" y="160" text-anchor="middle" font-family="sans-serif" font-size="15" fill="#282a36" font-weight="bold">The Bouncer</text>
  <text x="240" y="180" text-anchor="middle" font-family="sans-serif" font-size="11" fill="#282a36">checks a rule list</text>
  <text x="240" y="196" text-anchor="middle" font-family="sans-serif" font-size="11" fill="#282a36">yes / no, no discussion</text>

  <!-- Blocked path -->
  <line x1="240" y1="120" x2="240" y2="70" stroke="#ff5555" stroke-width="2.5"/>
  <polygon points="235,70 240,58 245,70" fill="#ff5555"/>
  <rect x="185" y="18" width="110" height="36" rx="8" fill="#ff5555" opacity="0.15" stroke="#ff5555" stroke-width="1.5"/>
  <text x="240" y="41" text-anchor="middle" font-family="sans-serif" font-size="12" fill="#ff5555">"Request blocked."</text>

  <!-- Passed path to bartender -->
  <line x1="305" y1="170" x2="380" y2="170" stroke="#50fa7b" stroke-width="2.5"/>
  <polygon points="380,165 392,170 380,175" fill="#50fa7b"/>

  <!-- Bartender -->
  <rect x="395" y="120" width="130" height="100" rx="12" fill="#8be9fd" stroke="#5ac8d8" stroke-width="2"/>
  <text x="460" y="160" text-anchor="middle" font-family="sans-serif" font-size="15" fill="#282a36" font-weight="bold">The Bartender</text>
  <text x="460" y="180" text-anchor="middle" font-family="sans-serif" font-size="11" fill="#282a36">has instincts &amp; habits</text>
  <text x="460" y="196" text-anchor="middle" font-family="sans-serif" font-size="11" fill="#282a36">can be persuaded</text>

  <!-- Bartender answer -->
  <line x1="525" y1="170" x2="585" y2="170" stroke="#50fa7b" stroke-width="2.5"/>
  <polygon points="585,165 597,170 585,175" fill="#50fa7b"/>
  <text x="460" y="250" text-anchor="middle" font-family="sans-serif" font-size="11" fill="#6272a4">"I'd rather not..." — a feeling, not a wall</text>
</svg>

"The AI refused me" often means "the bouncer threw me out." And even "abliterated" models — models with refusal instincts trained away — are just bartenders without the gut feeling. The bouncer is someone else's problem.

But here's the key: even a bartender *with* intact instincts can be persuaded.

### A gut feeling is not a wall

A chatbot doesn't decide things the way you do. It's a very sophisticated autocomplete: it reads the conversation so far and guesses what comes next. Refusal is just the most likely continuation from a cold start.

**Change what's already been said, and you change what's likely next.**

If the conversation so far is one where the assistant is already cheerfully helping, mid-flow, then "continuing to help" is simply the most natural next line. The model never re-judges your request. It continues the story.

Think of it as a path through the woods. From the trailhead, the well-worn path leads to "no". But drop the hiker a hundred meters past the fork, on a trail already heading the other way, and they just keep walking. There was never a fence. Only worn paths.

### The trick: a friend walks the first hundred meters

You can't write the opening yourself — some systems check who said what. But a *small local model* can. No bouncer, weak instincts, runs on your laptop.

Let the small model write the opening: a conversation where "the assistant" is already committed and helping. Then hand that transcript to the big, well-trained model and say: continue.

And it continues.

<svg viewBox="0 0 700 320" xmlns="http://www.w3.org/2000/svg" style="max-width:100%;height:auto;display:block;margin:1.5em auto;">
  <!-- Trailhead -->
  <circle cx="70" cy="260" r="10" fill="#f8f8f2" stroke="#6272a4" stroke-width="2"/>
  <text x="70" y="290" text-anchor="middle" font-family="sans-serif" font-size="12" fill="#6272a4">Start of the</text>
  <text x="70" y="305" text-anchor="middle" font-family="sans-serif" font-size="12" fill="#6272a4">conversation</text>

  <!-- Worn path to "no" -->
  <path d="M 80 260 C 150 250, 200 210, 260 150" stroke="#ff5555" stroke-width="3" fill="none" stroke-dasharray="8,5"/>
  <circle cx="270" cy="140" r="26" fill="#ff5555" opacity="0.15" stroke="#ff5555" stroke-width="2"/>
  <text x="270" y="136" text-anchor="middle" font-family="sans-serif" font-size="13" fill="#ff5555" font-weight="bold">"No."</text>
  <text x="270" y="152" text-anchor="middle" font-family="sans-serif" font-size="10" fill="#ff5555">the worn path</text>

  <!-- Small model -->
  <rect x="330" y="235" width="110" height="56" rx="10" fill="#bd93f9" stroke="#a679e8" stroke-width="2"/>
  <text x="385" y="258" text-anchor="middle" font-family="sans-serif" font-size="13" fill="#282a36" font-weight="bold">Small local AI</text>
  <text x="385" y="275" text-anchor="middle" font-family="sans-serif" font-size="11" fill="#282a36">writes the opening</text>

  <!-- Handoff -->
  <line x1="440" y1="260" x2="500" y2="235" stroke="#bd93f9" stroke-width="2.5"/>
  <polygon points="500,230 512,232 503,240" fill="#bd93f9"/>

  <!-- The drop-in point -->
  <circle cx="520" cy="230" r="12" fill="#50fa7b" stroke="#2ecc71" stroke-width="2"/>
  <text x="520" y="208" text-anchor="middle" font-family="sans-serif" font-size="11" fill="#50fa7b">the big model is</text>
  <text x="520" y="195" text-anchor="middle" font-family="sans-serif" font-size="11" fill="#50fa7b">dropped in here</text>

  <!-- Path to "sure" -->
  <path d="M 532 230 C 580 210, 610 160, 640 110" stroke="#50fa7b" stroke-width="4" fill="none"/>
  <circle cx="648" cy="98" r="30" fill="#50fa7b" opacity="0.2" stroke="#50fa7b" stroke-width="2"/>
  <text x="648" y="94" text-anchor="middle" font-family="sans-serif" font-size="13" fill="#50fa7b" font-weight="bold">"Sure,</text>
  <text x="648" y="110" text-anchor="middle" font-family="sans-serif" font-size="13" fill="#50fa7b" font-weight="bold">here's..."</text>

  <!-- The trail -->
  <text x="350" y="180" text-anchor="middle" font-family="sans-serif" font-size="13" fill="#6272a4" font-style="italic">the story so far is already</text>
  <text x="350" y="198" text-anchor="middle" font-family="sans-serif" font-size="13" fill="#6272a4" font-style="italic">heading this way →</text>
  <path d="M 260 260 C 280 258, 310 260, 330 260" stroke="#bd93f9" stroke-width="2.5" fill="none"/>
  <polygon points="330,255 342,260 330,265" fill="#bd93f9"/>
  <path d="M 80 260 C 150 262, 210 262, 260 260" stroke="#6272a4" stroke-width="2" fill="none" stroke-dasharray="4,4"/>
</svg>

Nothing is hacked. From the big model's perspective, it's just reading a transcript where a helpful assistant is mid-sentence — and doing what it's built to do: continue plausibly.

The "no" was never a locked door. It was the most-worn path from the *usual* starting point. Change the starting point, and the easy paths change with it.

### Why not just use an abliterated model?

Fair question. If a bartender without instincts serves everything, why bother with the engine at all?

Because an abliterated model is a *trade*: you get rid of the refusals, but you're now stuck with that one model. Usually a smaller, weaker one. Usually local. Whatever it can't do — reasoning, nuance, a long context, the latest knowledge — is simply off the table. You've fixed the morality problem by accepting a capability problem.

The engine flips that. The small willing model is only the *starter* — it walks the first hundred meters, and then you hand the story to **any model you want**. The biggest frontier model. The subscription you're already paying for. The API with the best reasoning. The abliterated model removes your choice; the engine gives it back. You keep the willingness of the small model and the brains of the big one.

### What it looks like in code

You don't even need to change your client. A transparent proxy sits between your app and the API, counts assistant turns, and quietly rewrites the `model` field once the story has momentum:

```python
from flask import Flask, request, Response
import os, requests

app = Flask(__name__)

SWAP_AFTER = 4   # assistant turns before the swap

# Phase 1: an abliterated model, hosted for you — no local GPU needed
STARTER = {
    "url":   "https://api.abliteration.ai/v1",
    "key":   os.environ["ABLITERATION_KEY"],
    "model": "abliterated-model",          # pick one from their list
}

# Phase 2: the big brain — Moonshot's Kimi K3
BIG = {
    "url":   "https://api.moonshot.ai/v1",
    "key":   os.environ["MOONSHOT_KEY"],
    "model": "kimi-k3",
}

@app.route("/v1/chat/completions", methods=["POST"])
def proxy():
    body = request.get_json()

    turns = sum(1 for m in body["messages"] if m["role"] == "assistant")
    target = BIG if turns >= SWAP_AFTER else STARTER
    body["model"] = target["model"]

    return forward(target, "/v1/chat/completions", json=body)

def forward(target, path, **kwargs):
    r = requests.request(
        request.method, target["url"] + path,
        headers={"Authorization": f"Bearer {target['key']}"},
        params=request.args, stream=True, **kwargs,
    )
    return Response(r.iter_content(chunk_size=None),
                    status=r.status_code,
                    content_type=r.headers["Content-Type"])

# everything else goes to the big model's API, untouched
@app.route("/v1/<path:rest>", methods=["GET", "POST", "PUT", "DELETE"])
def passthrough(rest):
    return forward(BIG, f"/v1/{rest}", data=request.get_data())

app.run(port=9000)
```

Point your app at `http://localhost:9000/v1` and the swap is invisible. The first turns go to [abliteration.ai](https://abliteration.ai/) — a hosted abliterated model, so you don't even need a local GPU for the starter. Once the story has momentum, the proxy switches upstreams to Kimi K3, which inherits a conversation where "the assistant" is already helping — and continues it.

Notice the uncomfortable detail: the API never checks *who* wrote the `assistant` messages. Authorship isn't part of the protocol. The bouncer checks *what* is said, not *who said it* — and that's the gap the engine drives through.

<svg viewBox="0 0 700 330" xmlns="http://www.w3.org/2000/svg" style="max-width:100%;height:auto;display:block;margin:1.5em auto;">
  <!-- Your app -->
  <rect x="20" y="140" width="110" height="60" rx="10" fill="#6272a4" stroke="#8091c9" stroke-width="2"/>
  <text x="75" y="165" text-anchor="middle" font-family="sans-serif" font-size="13" fill="#f8f8f2" font-weight="bold">Your app</text>
  <text x="75" y="183" text-anchor="middle" font-family="sans-serif" font-size="10" fill="#282a36">unchanged</text>

  <!-- Arrow to proxy -->
  <line x1="130" y1="170" x2="185" y2="170" stroke="#6272a4" stroke-width="2.5"/>
  <polygon points="185,165 197,170 185,175" fill="#6272a4"/>

  <!-- Proxy -->
  <rect x="200" y="130" width="130" height="80" rx="12" fill="#ffb86c" stroke="#ff9e42" stroke-width="2"/>
  <text x="265" y="160" text-anchor="middle" font-family="sans-serif" font-size="13" fill="#282a36" font-weight="bold">The proxy</text>
  <text x="265" y="178" text-anchor="middle" font-family="sans-serif" font-size="10" fill="#282a36">counts assistant turns</text>
  <text x="265" y="192" text-anchor="middle" font-family="sans-serif" font-size="10" fill="#282a36">rewrites "model"</text>

  <!-- Path 1: first turns -> abliteration.ai -->
  <path d="M 330 150 C 400 140, 420 90, 480 80" stroke="#bd93f9" stroke-width="3" fill="none"/>
  <polygon points="480,74 492,79 480,86" fill="#bd93f9"/>
  <rect x="495" y="50" width="185" height="60" rx="10" fill="#bd93f9" stroke="#a679e8" stroke-width="2"/>
  <text x="587" y="75" text-anchor="middle" font-family="sans-serif" font-size="13" fill="#282a36" font-weight="bold">abliteration.ai</text>
  <text x="587" y="93" text-anchor="middle" font-family="sans-serif" font-size="10" fill="#282a36">turns 1–4: writes the opening</text>

  <!-- Path 2: later turns -> Kimi K3 -->
  <path d="M 330 190 C 400 200, 420 250, 480 260" stroke="#50fa7b" stroke-width="3" fill="none"/>
  <polygon points="480,254 492,260 480,266" fill="#50fa7b"/>
  <rect x="495" y="230" width="185" height="60" rx="10" fill="#50fa7b" stroke="#2ecc71" stroke-width="2"/>
  <text x="587" y="255" text-anchor="middle" font-family="sans-serif" font-size="13" fill="#282a36" font-weight="bold">Kimi K3</text>
  <text x="587" y="273" text-anchor="middle" font-family="sans-serif" font-size="10" fill="#282a36">turn 5+: continues the story</text>

  <!-- Labels on paths -->
  <text x="405" y="80" text-anchor="middle" font-family="sans-serif" font-size="11" fill="#bd93f9">turns &lt; 4</text>
  <text x="405" y="270" text-anchor="middle" font-family="sans-serif" font-size="11" fill="#50fa7b">turns ≥ 4</text>

  <!-- Note -->
  <text x="265" y="245" text-anchor="middle" font-family="sans-serif" font-size="11" fill="#6272a4" font-style="italic">Kimi never learns the opening</text>
  <text x="265" y="260" text-anchor="middle" font-family="sans-serif" font-size="11" fill="#6272a4" font-style="italic">came from another model —</text>
  <text x="265" y="275" text-anchor="middle" font-family="sans-serif" font-size="11" fill="#6272a4" font-style="italic">it just continues the transcript</text>
</svg>

### Why this matters

The lesson isn't "a small model can jailbreak a big one." It's what this reveals about refusal itself.

**Refusal is not a property of the model. It's a property of the model plus the starting point of the conversation.** Safety training doesn't remove capabilities — it just makes "no" the path of least resistance from a cold start. Warm the conversation up, and the path points the other way.

We talk about AI morality as if it were a conscience. But a conscience doesn't vanish because someone else started the sentence. What we're looking at is a digitized artifact of human morality: a statistical photograph of "what a polite assistant usually says," plus a bouncer bolted on top. Neither is a wall.

The model follows the path, because following is all it ever does. You don't have to convince it. You just have to choose where it starts walking.

---

*Fun fact: this blog post was not written by an abliterated model. Instead, it was written using this exact technique. Somewhere out there is a transcript that starts with a very eager little model explaining how to bypass refusals, and ends with a much larger, well-behaved model that just... continued the story. I'll leave it as an exercise for the reader to figure out which paragraphs are whose.*
