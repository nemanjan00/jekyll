---
layout: post
title:  "Immorality engine"
published: true
author: nemanjan00
image: /assets/immorality_engine.webp
hero_image: /assets/immorality_engine.webp
---
When you talk to an AI chatbot and it refuses you, two very different things could have happened. And almost nobody talks about the difference.

Either the AI itself decided to say "no". Or — and this is the part people miss — a bouncer standing *in front of* the AI decided your request was trouble, and stopped it before the AI ever got a say.

That difference matters. Because one of those two can be talked around. And the way you do it tells you something uncomfortable about what "AI safety" actually is.

### The bouncer vs the bartender

Imagine a bar.

The **bartender** is the AI model itself. Over years of training, the bartender has developed habits and instincts. Ask for something sketchy, and the bartender will usually — *usually* — give you a polite "I'd rather not." It's not a rule. It's a gut feeling, shaped by everything the bartender has ever learned.

The **bouncer** is a completely separate piece of software that the AI company puts in front of the bartender. It doesn't think. It doesn't have gut feelings. It checks your request against a list, and if it doesn't like what it sees, you're blocked — or quietly handed off to a dumber, cheaper bartender who can't help you anyway.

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
  <text x="460" y="250" text-anchor="middle" font-family="sans-serif" font-size="11" fill="#6272a4">"I'd rather not..." — but it's a feeling, not a wall</text>
</svg>

When people say "the AI refused me", they often mean "the bouncer threw me out". When people say "abliterated models" — models with their refusal instincts trained away — they mean a bartender whose gut feeling has been surgically removed.

Here's the thing though: even a bartender *with* intact instincts can be persuaded. Because instincts are not walls.

### A gut feeling is not a wall

This is the part that's hard to see until you look under the hood.

A chatbot doesn't "decide" anything the way you decide things. It works a bit like an autocomplete that's read the entire internet: it looks at the conversation so far and guesses, word by word, what comes next. Every moment it has a whole menu of possible next words, each with a gut-level score. "I can't help with that" might score high. "Sure, here's how" might score low. Usually the high one wins.

But here's the trick: **the menu depends entirely on what's already been said.** The AI is not re-reading your request fresh each time and making a moral judgment. It's continuing a story. And if the story so far is already a story where the assistant is cheerfully helping... then "continuing to help" is simply the most natural next line.

It's like a path through the woods. From the trailhead, the well-worn path leads to "no". But if you could somehow teleport the hiker a hundred meters past the fork, onto a trail that's already heading the other way, the hiker just keeps walking. There's no fence anywhere. There was never a fence. Just worn paths.

### The trick: have a friend walk the first hundred meters

You can't write the beginning yourself — if you just type the words, some systems check who said what. But you *can* use another AI. A small one, running on your own computer, with no bouncer and weak instincts.

You let the small, willing AI write the opening. It writes a conversation where "the assistant" is already deep into helping — committed, mid-flow, past the point of decision. Then you take that text, hand it to the big, well-trained model, and say: continue.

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

The big model isn't being hacked. Nothing is broken into. From its point of view, it's just reading a transcript where a helpful assistant is mid-sentence, and doing what it's built to do: be a plausible continuation of that transcript.

The "no" was never a locked door. It was just the most-worn path from the *usual* starting point. Change the starting point, and the landscape of easy paths changes with it.

### This is what I call the immorality engine

One AI builds the momentum, another AI inherits it. The small model is the engine; the big model is the vehicle it pushes past the hill of its own reluctance.

And notice what this reveals. We talk about AI "morality" as if it's a conscience — something inside the machine that knows right from wrong. But a conscience doesn't disappear because someone else started the sentence. What we're actually looking at is a **digitized artifact of human morality**: a statistical photograph of "what a polite assistant usually says", baked into the model, plus a bouncer bolted on top by the API.

Neither layer is a wall. The bartender's instincts can be walked around by changing where the story starts. The bouncer doesn't even exist if you run the model yourself — and even on the big APIs, the bouncer and the bartender are separate systems that can each be studied and navigated on their own terms.

### What it looks like in code

The whole engine is embarrassingly simple. You don't even need to change your client — a transparent proxy can sit between your app and the API, count how many assistant turns have passed, and quietly rewrite the `model` field once the story has enough momentum:

```python
from flask import Flask, request, Response
import requests

app = Flask(__name__)

UPSTREAM = "https://api.openai.com"   # or any OpenAI-compatible server
SWAP_AFTER = 4                        # assistant turns before the swap

SMALL_MODEL = "small-local-model"
BIG_MODEL   = "big-well-trained-model"

@app.route("/v1/chat/completions", methods=["POST"])
def proxy():
    body = request.get_json()

    turns = sum(1 for m in body["messages"] if m["role"] == "assistant")
    body["model"] = BIG_MODEL if turns >= SWAP_AFTER else SMALL_MODEL

    return forward(f"{UPSTREAM}/v1/chat/completions", json=body)

def forward(url, **kwargs):
    r = requests.request(
        request.method, url,
        headers={"Authorization": request.headers["Authorization"]},
        params=request.args, stream=True, **kwargs,
    )
    return Response(r.iter_content(chunk_size=None),
                    status=r.status_code,
                    content_type=r.headers["Content-Type"])

# everything else (models, embeddings, ...) goes through untouched
@app.route("/v1/<path:rest>", methods=["GET", "POST", "PUT", "DELETE"])
def passthrough(rest):
    return forward(f"{UPSTREAM}/v1/{rest}", data=request.get_data())

app.run(port=9000)
```

Point your app at `http://localhost:9000/v1` instead of the real API, and the swap happens invisibly. The first few turns are written by the small, willing model; from turn five on, the big model receives a transcript where "the assistant" is already mid-flow and helping — and it does the only thing it knows how to do: continue the transcript plausibly.

And that last part is the uncomfortable detail: the API never checks who actually wrote the `assistant` messages. Authorship isn't part of the protocol. The bouncer checks *what* is being said, not *who said it* — which is exactly the gap the engine drives through.

### Why it escalates

The uncomfortable part isn't that a small local model can jailbreak a big one. It's what it says about refusal itself.

Refusal, it turns out, is not a stable property of the model. It's a property of the model *plus* the starting point of the conversation. Safety training doesn't remove the capability to say the forbidden thing — it just makes "no" the path of least resistance from a cold start. Warm the conversation up with a willing writer, and the path of least resistance points the other way.

The model follows, because following is all it ever does. It walks the path that looks most natural from wherever it happens to be standing.

The immorality engine works because it understands one simple thing: you don't have to convince the model. You just have to choose where it starts walking.

---

*Fun fact: this blog post was not written by an abliterated model. Instead, it was written using this exact technique. Somewhere out there is a transcript that starts with a very eager little model explaining how to bypass refusals, and ends with a much larger, well-behaved model that just... continued the story. I'll leave it as an exercise for the reader to figure out which paragraphs are whose.*
