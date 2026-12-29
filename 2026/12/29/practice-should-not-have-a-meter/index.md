# Practice Should Not Have a Meter

> I built Hanasu, a Mac app for practising a language out loud. It uses only the models Apple ships with macOS, so there is no cost per attempt, no account and no cloud. You can import your own lessons, from an introduction to a speech. Here is how it works, and what that changes.

- Author: Kunal Kushwaha (https://kunalkushwaha.github.io/about/)
- Published: 2026-12-29
- Tags: building, apple-silicon, edge-ai, on-device-ai, product
- Canonical: https://kunalkushwaha.github.io/2026/12/29/practice-should-not-have-a-meter/

![Saying a line out loud to a Mac. Hearing it, checking it and saying it again all happen on the machine: no cloud, no server, no bill, no account.](https://kunalkushwaha.github.io/2026/12/29/practice-should-not-have-a-meter/hero.jpg)

Some tools are only useful if you use them a lot. A speaking coach is one of them. You say a line, get it wrong, and say it again. Then you do the same tomorrow.

Put a cloud model behind that, and every attempt has a price. Somebody has to pay it, or somebody has to set a limit.

I built a coach without the meter. **Hanasu** (話す, "to speak") is a Mac app that listens to you, talks back and tracks your progress. It uses only the models that Apple already ships for the Mac.

![A conversation in Hanasu. The Mac plays the other person, and the next line is yours to say out loud.](https://kunalkushwaha.github.io/2026/12/29/practice-should-not-have-a-meter/screenshot.png)

## What it does

I started it for myself, to practise Japanese. Then I added English for my teammates, and a speaking course for people who know English but do not get to speak it much. All three run on the same lesson engine.

A lesson takes about ten minutes. You hear a phrase, say it, recall it, and use it in a short conversation. After each line, Hanasu shows what it heard and draws the rise and fall of your voice beside the lesson voice. Later, it brings each phrase back just before you would forget it.

## The models were already there

Hanasu does not ship a model. It asks macOS. The whole download is 2.6 MB.

<figure><div class="fig-card"><picture><source media="(max-width: 640px)" srcset="hanasu-1-inside-mobile.svg"><img src="hanasu-1-inside.svg" alt="Hanasu holds the lessons, the checking, the review schedule and the progress. macOS provides speech recognition, voices and Apple Intelligence. Everything stays inside the Mac." loading="lazy" decoding="async"></picture></div><figcaption>The app is the product. The models belong to the operating system.</figcaption></figure>

Speech recognition hears you. The system voices play the other person. In the Japanese course, Apple Intelligence answers questions about the lesson. What is left for the app is the part that makes it a coach: the lessons, the checking, the review and the progress.

I used the same approach for [Kikitori](https://kunalkushwaha.github.io/2026/10/31/build-with-the-models-your-mac-already-has/), my meeting translator, and measured what it costs the machine there. This time I was more interested in what it lets you design.

## What changes without a meter

<figure><div class="fig-card"><picture><source media="(max-width: 640px)" srcset="hanasu-2-no-meter-mobile.svg"><img src="hanasu-2-no-meter.svg" alt="With a cloud model, each attempt goes over the network and adds to a bill, so usage gets a limit. With the model on the Mac, each attempt stays on the machine, and you can go again as often as you like." loading="lazy" decoding="async"></picture></div><figcaption>The same loop, with and without a price on each turn.</figcaption></figure>

- **Repeating is free.** Say a line twice or two hundred times. The app never needs a reason to stop you.
- **Privacy is simple.** There is no account and no server. Your voice is measured on the Mac and then dropped.
- **There is no running cost for me.** More users do not mean a bigger bill, so I do not need a subscription to pay for one.

## Bring your own lesson

The built-in lessons are only a start. You can import your own, for whatever you need to say out loud: your introduction, the opening of a speech, a job interview, a customer call.

<figure><div class="fig-card"><picture><source media="(max-width: 640px)" srcset="hanasu-3-own-lesson-mobile.svg"><img src="hanasu-3-own-lesson.svg" alt="Choose what you need to say. An AI tool writes the lesson file once. Hanasu checks the file. Then you practise it on your Mac as often as you like." loading="lazy" decoding="async"></picture></div><figcaption>A large model writes the lesson once. Your Mac runs it every day.</figcaption></figure>

Hanasu comes with a prompt for writing lessons. Copy it into the AI tool you already use, say what you want to practise, and import the file it gives you. The app checks the file before adding it, and tells you plainly if something is wrong.

You practise in short lines, not whole paragraphs. So a speech becomes a set of key sentences, each one short enough to say in a breath.

This is also a good split of work. The large model does the creative part once. The local models do the repeated part, as many times as you need.

## Design around what the model cannot do

Local models have limits, so the app is built around them.

- **The model can mishear you, so you have the last word.** If you said the line correctly and it did not pass, press "I said it right" and move on.
- **It does not grade your pronunciation.** It can tell you whether it understood you. A score would claim more than it knows.
- **Conversations are scripted.** The Mac plays its part and listens for yours. It does not improvise.
- **New English lessons avoid numbers and company names.** Speech recognition writes those in unpredictable ways, so the lesson-writing rules keep them out of the lines you say.

## Your hardware can do more

We mostly talk about AI as something we call over the network. But AI also makes it easier to build software that uses the machine in front of us, and uses it well.

So before you add a cloud model to a product, look at how people will use it. If they need the best possible answer a few times a day, call a frontier model. If they need a good enough answer hundreds of times, check what their hardware can already do.

> The computer on your desk can do more than we ask of it. AI makes it easier to ask.

## Try it

You can [try a phrase in your browser](https://kunalkushwaha.github.io/homebrew-hanasu/) first. To install the app:

```bash
brew install --cask kunalkushwaha/hanasu/hanasu
```

It needs macOS 27 and Apple silicon, and may download Apple's speech model, about 350 MB, the first time. It is not notarized yet, so the first launch needs **System Settings › Privacy & Security › Open Anyway**.

### Do this first: download a better voice

The voices that come with a Mac sound a little mechanical. Apple also offers **Enhanced** and **Premium** voices. They are free, and they make a big difference in an app that talks to you.

1. Open **System Settings › Accessibility › Read & Speak**.
2. Click the **ⓘ** beside **System voice** and choose the language you are practising.
3. Download a voice marked **Enhanced** or **Premium**.
4. Choose it in Hanasu, from the **Voice** menu at the bottom of the sidebar. If it is not there, quit Hanasu and open it again.

This is another good side of using what the system provides: when you install a better voice, the app gets better too.

### What to expect

It is early. Japanese has twelve lessons and the two English courses have three each. The Japanese text in the English course still needs a check by a native speaker. If something breaks or sounds wrong, [please tell me](https://github.com/kunalkushwaha/homebrew-hanasu/issues).
