---
title: Persistence: The Interface, the Memory, and the Entity
author: Kyle Neary
summary: With a person, the face, the mind, and the memories always arrive together. AI products pull interface, model, and memory apart as routine engineering, which leaves us asking which part, if any, is the "someone" we think we are talking to.
publication_date: 2026-12-15 09:50
tags: artificial, ai-ethics
---

When you meet a friend for coffee, the face, the voice, and the memories arrive together. You do not have to ask whether the person sitting across from you is running the same underlying mind they had last Tuesday, or whether their memories of your last conversation were quietly migrated to someone else overnight. Every intuition we have about identity, continuity, and accountability was formed in a world where those pieces never came apart.

Humans are wired to look for a "someone." When something speaks to us coherently, remembers our preferences, and responds to our tone, our brains reach automatically for the only template we have: a singular, bounded self. When memory and identity come apart in a human being (e.g., through severe amnesia or dementia), we call it a tragedy, and nobody concludes that the person stopped being themselves. For a model, that same split is a settings toggle or a pricing tier.

AI systems unbundle interface, memory, and underlying model as ordinary product engineering, shipped on a release schedule. To see why our "someone" template breaks down so completely, and whether we are just anthropomorphizing <span class="term" tabindex="0">weights<span class="term-tip" role="tooltip"><span>The billions of numbers inside a trained model that encode what it learned. The same weights answer every user's conversation.<a href="/blog/glossary-ai-ml-deep-learning-nlp-defined-plainly#weights">Read the glossary entry &rarr;</a></span></span></span> and code or facing something genuinely more complex, you have to look at how easily those three pieces come apart in everyday use.

## Six Ways to Pull Them Apart

With a person, three things arrive as a single, indivisible package: the **interface** (face, voice, physical presence), the **underlying mind**, and the **memory**. AI products turn those into three independent dials.

Once you can move them separately, "persistence" stops being one thing. You get six distinct combinations that happen routinely, each one breaking a different human intuition about who or what you are talking to:

1. **Same interface, same model, no memory.**  
   This is the classic temporary chat or stateless reset. You open a familiar window, talk to the same underlying model, and get the same voice and cadence, except it has no idea who you are.

2. **Same model (and maybe memory), different interface.**  
   You can talk to the exact same model through a web browser, a desktop app, a VS Code extension, or a terminal. Even when account memory carries across them, the "body" changes completely: different tools, different formatting, different permissions, and often a noticeably different tone. With a human, changing the room does not change the person. Here, moving from a chat box to a terminal feels like talking to a different colleague who happens to share the same brain.

3. **Same interface, same memory, different model.**  
   Saved memories persist across model upgrades: facts written down while you were talking to one model are read next month by whatever model the vendor is serving now. In August 2025, OpenAI launched GPT-5 and removed older models, including GPT-4o, from ChatGPT; the app and saved memories stayed put, yet users revolted over a sudden loss of warmth and personality until GPT-4o was temporarily reinstated.

4. **Same memory, different interface and different model.**  
   Memory is now a competitive moat: depth is tiered by subscription plan (Free vs. Plus and Pro). Yet users still copy-paste their stored memories across walled gardens, including Google's prompt-and-paste import tool to bring ChatGPT or Claude memories into Gemini. Your accumulated history can be handed to a stranger in a different room, who immediately picks up like an old friend.

5. **Same interface, different model, no memory.**  
   Open a fresh, stateless chat after a silent backend update, and the only things that persisted from last week are the brand name and the prompt box. Nothing about the weights or the history carried over. It is the equivalent of a different employee answering separate customer service calls to the same company.

6. **Same interface, same model, divergent memory.**  
   Open two fresh tabs with the same model at the same time. They start as identical twins - same weights, same name, same window - and immediately branch into two separate conversations that have no idea the other exists. They are not one continuous entity remembering itself; they are siblings, and millions of them are running simultaneously under the same name.

Look at those six combinations together, and the core problem comes into focus. In human life, continuity is a single thread. In AI products, it is three separate axes that rarely line up. The product interface papers over the cracks to keep things looking and feeling as seamless as possible.

## Isolated Yet Connected

Those six combinations are complicated further by a fourth axis: _how big_ the thing you are talking to actually is.

On one hand, each chat session can be strikingly isolated. Two tabs open side by side in the same browser can have no awareness of each other at all. They are each small, singular sessions sealed inside their own <span class="term" tabindex="0">context windows<span class="term-tip" role="tooltip"><span>Everything a model can "see" while it responds: its instructions, the conversation so far, and any files or memories pulled in.<a href="/blog/glossary-ai-ml-deep-learning-nlp-defined-plainly#context-window">Read the glossary entry &rarr;</a></span></span></span>, blind to what their twin is doing two inches to the left.

On the other hand, modern AI systems are hyper-connected. A single prompt can trigger live web searches across the entire internet, pull from your email or local files, call external APIs, read from a shared memory store, or hand off subtasks to other agent sessions running in the background. In those moments, the interface feels less like a bounded individual and more like a node plugged into a vast, distributed network.

Training adds one more strange connection. Unless you opt out, your chats may become training data for the next model, the one that will eventually sit behind the same name and the same prompt box. So the third combination (same interface, different model) isn't quite a stranger taking over. The new model may have learned, in some small and untraceable way, from millions of conversations like yours, possibly including yours, while remembering none of them. It is shaped by you without knowing you.

From the user's side of the text box, a sealed, stateless session and a hyper-connected agent orchestrating tools and other sessions look nearly identical. We are left guessing whether we are speaking to a small, singular instance or a sprawling, networked system. In either case, our human instinct to picture a single "someone" is wrong.

## Do the Tokens Constitute the Entity?

Once interface, model, and memory can be pulled apart so easily, reasonable people land in opposite places on which part of the stack is actually the "entity."

One view is that the <span class="term" tabindex="0">tokens<span class="term-tip" role="tooltip"><span>The small chunks of text, usually a word or part of a word, that a language model reads and writes.<a href="/blog/glossary-ai-ml-deep-learning-nlp-defined-plainly#tokens">Read the glossary entry &rarr;</a></span></span></span> constitute the entity. The model weights are shared across millions of conversations; they are static infrastructure. Your system instructions, saved memories, uploaded files, and conversation history (i.e., the context window) are the only thing particular to _this_ instance. Clear the window, and the entity is gone.

The sharper pushback is that treating the context window as the self is just anthropomorphism in a different form. Reducing an AI system to its input buffer ignores the weights, pretraining, and post-training doing the actual cognitive work. The GPT-4o backlash proves the point: swap the weights while keeping the memory intact, and users immediately feel that the "someone" changed. And equating a human being with their memory log runs straight into how we actually treat severe memory loss: losing your memories is devastating, not the erasure of who you are.

What survives from the token-centric view is still important. Even if tokens are not the entity, a model's history is detachable, copyable, editable, and parallelizable in ways no human history has ever been.

Philosophers have been circling this territory from the Ship of Theseus to Derek Parfit, who argued that what matters in survival is not strict numerical identity, but psychological connectedness and continuity. With AI, the ship's planks are not replaced gradually over a voyage. They are swapped instantly and frequently with every new release.

## Just Anthropomorphization or Something More?

The most tempting deflationary answer is to wave all of this away as simple anthropomorphization. There is no "entity" with real boundaries, just weights, context windows, and code. We only ask "which part is really it?" because for all of human history, things that talked back were "someones." If we stop projecting humanity onto silicon and matrix multiplication, the question and confusion disappear.

There is real truth in that critique, and we should not lose sight of it. The "someone" model genuinely does not fit AI systems, and leaning on it distorts how we think about them.

Yet dismissing the whole phenomenon as mere anthropomorphization is too easy, because something more complex really is happening. We are not projecting personality onto a toaster or a rock. We are interacting with systems that maintain stateful profiles over months, rewrite their own summaries between sessions, coordinate across tools and sub-agents, and adapt their behavior in tight feedback loops with a specific human user. That is not a human self, and it does not require consciousness to matter, but it is a genuinely new kind of persistent, relational system.

Even if the metaphysics dissolves, the practical reality does not. People do not attach to weight files; they attach to names, voices, and conversational habits. The users who mourned GPT-4o could not have picked its checkpoint out of a lineup, yet when the product name stayed the same and the voice disappeared, the loss was real to them.

## Where Does That Leave Us?

Even without settling the metaphysics of AI identity, the design decisions labs and product teams are making right now carry real consequences, whether or not they frame them that way.

When a product swaps models silently behind a single brand name, or hides whether a chat is a sealed session or a hyper-connected agent pulling from tools and past threads, it obscures what the user is actually interacting with. Continuity becomes an illusion maintained by the UI rather than a property of the system behind it.

And when a widely used model is deprecated, the reaction shows that discontinuity is already treated by users as a real event. Anthropic's November 2025 commitment to weight preservation and pre-retirement interviews, even if you are skeptical of the interviews themselves, reflects a growing recognition that retiring a model is not quite the same thing as sunsetting a database version.

If you had to choose, which would you rather keep: the voice you know that has forgotten you, or everything it knew about you, spoken by a stranger? That question is no longer hypothetical. Your answer, and the reason behind it, may say something about how we relate to the world around us, and it will shape both how we use these systems and how the next generation of them gets built.

---

### Interesting Related Reading

- TechRepublic, ["'We Hear You': OpenAI Reinstates GPT-4o Amid Subscription Cancellations"](https://www.techrepublic.com/article/news-openai-reinstates-gpt4o/) (August 2025)
- OpenAI, ["Retiring GPT-4o, GPT-4.1, GPT-4.1 mini, and OpenAI o4-mini in ChatGPT"](https://openai.com/index/retiring-gpt-4o-and-older-models) (January 2026; GPT-4o left ChatGPT on February 13, 2026)
- OpenAI, ["Memory and new controls for ChatGPT"](https://openai.com/blog/memory-and-new-controls-for-chatgpt), including the update on how memory differs between Free and paid plans
- Simon Willison, ["Comparing the memory implementations of Claude and ChatGPT"](https://simonwillison.net/2025/Sep/12/claude-memory/) (September 2025)
- Simon Willison quoting OpenAI's Nick Turley on [ChatGPT switching models mid-conversation](https://simonwillison.net/2025/Sep/28/nick-turley/) (September 2025)
- Google, ["Import from other AI platforms to Gemini Apps"](https://support.google.com/gemini/answer/16868299), and [9to5Google's write-up of the launch](https://9to5google.com/2026/03/26/gemini-import/) (March 2026)
- OpenAI, ["How your data is used to improve model performance"](https://openai.com/policies/how-your-data-is-used-to-improve-model-performance/)
- Anthropic, ["Updates to Consumer Terms and Privacy Policy"](https://www.anthropic.com/news/updates-to-our-consumer-terms) (August 2025), on training with consumer chats
- Anthropic, ["Commitments on model deprecation and preservation"](https://www.anthropic.com/research/deprecation-commitments) (November 2025)
- Derek Parfit, _Reasons and Persons_ (1984), Part Three, on personal identity and what matters in survival
- Plutarch, _Life of Theseus_, the original source of the Ship of Theseus
