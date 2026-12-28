---
title: "Follow the X"
subtitle: "Teaching an SO-101 robot arm to pick up the die you point at. Two experiments raised its task accuracy from 35% to 85%."
series: "Think, Point, Grasp, part 1"
project: think-point-grasp
description: "An SO-101 robot arm learns to pick up the die marked with an X. Two experiments take it from 35% to 85%, and most of the gain comes from trimming its training recordings."
series_order: 1
rig: v3
image: /assets/img/blog/follow-the-x/share.jpg
---

Five dice lie on a mat, and one of them is marked with an X. An SO-101 robot arm has to pick up that die and put it in the
tray.

<ol class="steps">
  <li><img src="/assets/img/blog/follow-the-x/step1.jpg" alt="Overhead view of a dark mat with five dice and an empty white tray. One die carries a magenta X, and the arm waits at the top."><span>An X marks one of five dice.</span></li>
  <li><img src="/assets/img/blog/follow-the-x/step2.jpg" alt="The orange jaws hold the marked die just above the mat."><span>The arm picks it up.</span></li>
  <li><img src="/assets/img/blog/follow-the-x/step3.jpg" alt="The arm reaches down over the tray with the die between its jaws."><span>It carries the die to the tray.</span></li>
  <li><img src="/assets/img/blog/follow-the-x/step4.jpg" alt="The die lies in the tray, the other four are still on the mat, and the arm is back at the top."><span>The die is in the tray: a success.</span></li>
</ol>

<dl class="rules">
  <div><dt>Marked die</dt><dd>Chosen in a fixed order, such as the lowest number first, or at random.</dd></div>
  <div><dt>Success</dt><dd>The marked die is in the tray at the end.</dd></div>
  <div><dt>Failure</dt><dd>The arm misses the die, picks a different one, drops it on the way, or never lets go.</dd></div>
  <div><dt>Time</dt><dd>45 seconds per try.</dd></div>
  <div><dt>Scoring</dt><dd>Only the first try at each die counts.</dd></div>
  <div><dt>Help</dt><dd>None. Nobody steers the arm during a try.</dd></div>
</dl>

Over two experiments, task accuracy went from 35% to 85%.

<figure>
<div class="journey" data-graph="journey">
<section>
<div class="plot" role="img" aria-label="Baseline 81 demonstrations 35%, Experiment 1 corrections and real-time chunking 57%, Experiment 2.1 more corrections 55%, Experiment 2.2 pauses removed 85%"><i style="top:0"><s>100%</s></i><i style="top:50%"><s>50</s></i><i style="top:100%"><s>0</s></i><svg viewBox="0 0 100 100" preserveAspectRatio="none" aria-hidden="true"><polyline points="12.5,65.0 37.5,43.4 62.5,44.6 87.5,15.0"/></svg>
<b style="left:12.5%;top:65.0%"><em>35%</em></b>
<b style="left:37.5%;top:43.4%"><em>57%</em></b>
<b class="quiet" style="left:62.5%;top:44.6%"><em>55%</em></b>
<b style="left:87.5%;top:15.0%"><em>85%</em></b>
</div><ol aria-hidden="true"><li><b>Baseline</b><span>81 demonstrations</span></li><li><b><u>Experiment</u> 1</b><span>corrections and real-time chunking</span></li><li><b><u>Experiment</u> 2.1</b><span>more corrections</span></li><li><b><u>Experiment</u> 2.2</b><span>pauses removed</span></li></ol></section>
</div>
  <figcaption>Figure 1: Task accuracy of the baseline and each experiment.</figcaption>
</figure>

<nav class="toc" markdown="1" aria-label="Contents">
**Contents**

* contents
{:toc}
</nav>

## Meet Orange

<div class="cast" style="display:grid;grid-template-columns:repeat(auto-fit,minmax(min(100%,15rem),1fr));gap:.6rem 1.6rem;margin:0 0 2rem">
  <div style="display:flex;align-items:center;gap:.8rem">
    <img src="/assets/img/blog/cast/orange.png" alt="Orange, an orange robot arm with two big eyes, holding a die." width="92" height="92" style="width:92px;height:92px;margin:0;flex:none;border:0;background:none">
    <div style="font-size:.86em;line-height:1.4"><strong>Orange</strong> does the lifting. It is a pretrained model fine-tuned on a teleoperator’s demonstrations, so it moves the way they do.</div>
  </div>
</div>

Orange is a *policy*: a neural network that turns camera images into motion for the SO-101 arm. It starts from SmolVLA, a
model pretrained on recordings of other robot arms, and is fine-tuned by *imitation learning*: a *teleoperator* steers the
arm through the task by hand, and Orange learns to predict their next movements from the recorded camera images.

<figure class="clip">
  <video muted loop playsinline preload="none" poster="/assets/img/blog/follow-the-x/hook-three.jpg" data-autoplay aria-label="Overhead and wrist cameras side by side: the arm picks up the three dice left on the mat, each marked with a magenta X in turn, and drops them in the tray.">
    <source src="/assets/img/blog/follow-the-x/hook-three.mp4" type="video/mp4">
  </video>
  <button class="media-toggle" type="button" hidden aria-label="Pause the clip" data-state="playing"><svg class="i-pause" width="12" height="12" viewBox="0 0 12 12" aria-hidden="true"><rect x="2" y="1.5" width="2.6" height="9" rx=".6"/><rect x="7.4" y="1.5" width="2.6" height="9" rx=".6"/></svg><svg class="i-play" width="12" height="12" viewBox="0 0 12 12" aria-hidden="true"><path d="M3 1.6v8.8L10.4 6z"/></svg></button>
  <figcaption>Orange puts the last three dice into the tray, at about 8× speed. In this practice run, missed dice are tried
again, so there are seven attempts for five dice. Left: the overhead camera. Right: the wrist camera.</figcaption>
</figure>

## How Orange works

**Learning.** The SO-101 comes as a pair of arms: a *leader* that the teleoperator moves by hand and a *follower* that
copies it. Moving the leader through the task records a *demonstration*. Orange learns from these demonstrations to control the
follower on its own. [SmolVLA](https://huggingface.co/blog/smolvla) is a vision-language-action model from Hugging Face with
450 million parameters. Only its *action expert*, the part that turns what the model sees
into motion, is trained here.

**Seeing and moving.** Orange gets two camera images (one from above, one from the gripper), its six motor positions, and
one fixed instruction: "pick the marked dice and put it in the tray." From these it predicts a *plan*: the next 50 steps, each with a position
for all six motors. At 30 steps per second, that is about 1.7 seconds of motion. After half a second, it makes a new plan. It has no
memory, so each new plan is based only on the current images and motor positions.

**The X.** The instruction never says which die to pick. That comes from a magenta X drawn on the overhead image. It is drawn on
top of everything else, so the gripper never hides it, and it stays in the same place for the whole try, even if the die moves. It can be placed with a mouse click or drawn by a
program. Orange can't tell the difference.

<figure>
  <img src="/assets/img/blog/follow-the-x/fig2-raw-marked.jpg" alt="Two copies of the same overhead frame. Left: as the camera captured it, with the die half hidden under the gripper. Right: with a magenta X drawn on the die and over the gripper." loading="lazy">
  <figcaption>Figure 2: The overhead image from the camera (left) and with the X added, as Orange sees it (right).</figcaption>
</figure>

## Baseline: 81 demonstrations

<dl class="scores" style="display:flex;margin:.4rem 0 1.2rem;border:1px solid var(--rule,#D5D8D6);border-radius:8px;background:var(--card,#fff);overflow:hidden">
  <div style="flex:1 1 4.6rem;display:flex;flex-direction:column;padding:.55rem .7rem;border-left:0">
    <dt style="order:2;margin:.15rem 0 0;font-size:.74em;font-weight:400;line-height:1.3;color:var(--muted,#4A4F55)">picks</dt>
    <dd style="order:1;margin:0;font-size:1.45em;font-weight:600;line-height:1.15;color:inherit">35%</dd>
  </div>
  <div style="flex:1 1 4.6rem;display:flex;flex-direction:column;padding:.55rem .7rem;border-left:1px solid var(--rule,#D5D8D6)">
    <dt style="order:2;margin:.15rem 0 0;font-size:.74em;font-weight:400;line-height:1.3;color:var(--muted,#4A4F55)">into the tray, once picked</dt>
    <dd style="order:1;margin:0;font-size:1.45em;font-weight:600;line-height:1.15;color:inherit">100%</dd>
  </div>
  <div style="flex:1 1 4.6rem;display:flex;flex-direction:column;padding:.55rem .7rem;border-left:1px solid var(--rule,#D5D8D6)">
    <dt style="order:2;margin:.15rem 0 0;font-size:.74em;font-weight:400;line-height:1.3;color:var(--muted,#4A4F55)">task accuracy</dt>
    <dd style="order:1;margin:0;font-size:1.45em;font-weight:600;line-height:1.15;color:var(--orange-text,#A64E12)">35%</dd>
  </div>
</dl>

A pick is a success when Orange holds the marked die. Task accuracy counts the tries in which that die ended up in the tray.

The first version was trained on 81 demonstrations, each with a fresh layout of the dice. It usually went for the right die, but
came down slightly to one side and missed it.

Once Orange was slightly off, it was in a position that no demonstration had shown. The recordings contained only
successful grasps, so it had no example of how to recover from a miss. In 10% of its tries, it also picked up a die without
the X.

## Experiment 1: corrections and real-time chunking

<dl class="scores" style="display:flex;margin:.4rem 0 1.2rem;border:1px solid var(--rule,#D5D8D6);border-radius:8px;background:var(--card,#fff);overflow:hidden">
  <div style="flex:1 1 4.6rem;display:flex;flex-direction:column;padding:.55rem .7rem;border-left:0">
    <dt style="order:2;margin:.15rem 0 0;font-size:.74em;font-weight:400;line-height:1.3;color:var(--muted,#4A4F55)">picks</dt>
    <dd style="order:1;margin:0;font-size:1.45em;font-weight:600;line-height:1.15;color:inherit">58%</dd>
  </div>
  <div style="flex:1 1 4.6rem;display:flex;flex-direction:column;padding:.55rem .7rem;border-left:1px solid var(--rule,#D5D8D6)">
    <dt style="order:2;margin:.15rem 0 0;font-size:.74em;font-weight:400;line-height:1.3;color:var(--muted,#4A4F55)">into the tray, once picked</dt>
    <dd style="order:1;margin:0;font-size:1.45em;font-weight:600;line-height:1.15;color:inherit">97%</dd>
  </div>
  <div style="flex:1 1 4.6rem;display:flex;flex-direction:column;padding:.55rem .7rem;border-left:1px solid var(--rule,#D5D8D6)">
    <dt style="order:2;margin:.15rem 0 0;font-size:.74em;font-weight:400;line-height:1.3;color:var(--muted,#4A4F55)">task accuracy</dt>
    <dd style="order:1;margin:0;font-size:1.45em;font-weight:600;line-height:1.15;color:var(--orange-text,#A64E12)">57%</dd>
  </div>
</dl>

**What changed.** Orange controls the arm while the teleoperator watches. When it misses or is about to miss, the teleoperator
pauses it, takes over with the leader arm, and finishes the grasp. The recording of that takeover is called a *correction*. It ends with the
die in the jaws, and Orange then carries the die to the tray itself. Corrections start from
Orange's own mistakes, so they cover the situations that the demonstrations left out. The method is known as
[HG-DAgger](https://arxiv.org/abs/1810.02890), a version of DAgger in which the teleoperator decides when to take over. The new version was trained on 25 corrections and 111 demonstrations, 30 more than the
baseline. Each correction went into the training data twice, to give it more weight.

<figure class="clip">
  <video muted loop playsinline preload="none" poster="/assets/img/blog/follow-the-x/pick-misses.jpg" data-autoplay aria-label="Overhead and wrist cameras side by side: the jaws come down on one side of the marked die, push it away, and close beside it three more times.">
    <source src="/assets/img/blog/follow-the-x/pick-misses.mp4" type="video/mp4">
  </video>
  <button class="media-toggle" type="button" hidden aria-label="Pause the clip" data-state="playing"><svg class="i-pause" width="12" height="12" viewBox="0 0 12 12" aria-hidden="true"><rect x="2" y="1.5" width="2.6" height="9" rx=".6"/><rect x="7.4" y="1.5" width="2.6" height="9" rx=".6"/></svg><svg class="i-play" width="12" height="12" viewBox="0 0 12 12" aria-hidden="true"><path d="M3 1.6v8.8L10.4 6z"/></svg></button>
  <figcaption>The jaws come down to one side and push the marked die away. Then they close beside it three more times.
The X stays where the die lay at the start of the try.</figcaption>
</figure>

**An unexpected problem.** After training, the arm didn't move. In every demonstration, the teleoperator had
waited before moving, usually for about two seconds, to find the marked die. Orange had learned to wait too, so each plan began with
almost no movement. Only the first half second of a plan was played before the next plan replaced it. The next plan was made from the
same still image, so it began with waiting again.

**The fix.** Orange now uses [real-time chunking](https://arxiv.org/abs/2506.07339): it computes the next plan while
the current one is still playing, and the new plan has to continue from the current one instead of starting over. With it, the arm moved
in 98% of the tries, and it no longer stops between plans. The likely reason is that a movement planned for later now carries over
into the next plan.

**The result.** With the new data and real-time chunking together, task accuracy went from 35% to 57%. Nearly every die that
was picked up reached the tray.

<figure class="clip">
  <video muted loop playsinline preload="none" poster="/assets/img/blog/follow-the-x/pick-works.jpg" data-autoplay aria-label="Overhead and wrist cameras side by side: the open jaws come down around the marked die and close on it.">
    <source src="/assets/img/blog/follow-the-x/pick-works.mp4" type="video/mp4">
  </video>
  <button class="media-toggle" type="button" hidden aria-label="Pause the clip" data-state="playing"><svg class="i-pause" width="12" height="12" viewBox="0 0 12 12" aria-hidden="true"><rect x="2" y="1.5" width="2.6" height="9" rx=".6"/><rect x="7.4" y="1.5" width="2.6" height="9" rx=".6"/></svg><svg class="i-play" width="12" height="12" viewBox="0 0 12 12" aria-hidden="true"><path d="M3 1.6v8.8L10.4 6z"/></svg></button>
  <figcaption>The jaws come down on both sides of the marked die and close on it.</figcaption>
</figure>

## Experiment 2: remove the pauses from the corrections

### Experiment 2.1: more corrections

<dl class="scores" style="display:flex;margin:.4rem 0 1.2rem;border:1px solid var(--rule,#D5D8D6);border-radius:8px;background:var(--card,#fff);overflow:hidden">
  <div style="flex:1 1 4.6rem;display:flex;flex-direction:column;padding:.55rem .7rem;border-left:0">
    <dt style="order:2;margin:.15rem 0 0;font-size:.74em;font-weight:400;line-height:1.3;color:var(--muted,#4A4F55)">picks</dt>
    <dd style="order:1;margin:0;font-size:1.45em;font-weight:600;line-height:1.15;color:inherit">66%</dd>
  </div>
  <div style="flex:1 1 4.6rem;display:flex;flex-direction:column;padding:.55rem .7rem;border-left:1px solid var(--rule,#D5D8D6)">
    <dt style="order:2;margin:.15rem 0 0;font-size:.74em;font-weight:400;line-height:1.3;color:var(--muted,#4A4F55)">into the tray, once picked</dt>
    <dd style="order:1;margin:0;font-size:1.45em;font-weight:600;line-height:1.15;color:inherit">84%</dd>
  </div>
  <div style="flex:1 1 4.6rem;display:flex;flex-direction:column;padding:.55rem .7rem;border-left:1px solid var(--rule,#D5D8D6)">
    <dt style="order:2;margin:.15rem 0 0;font-size:.74em;font-weight:400;line-height:1.3;color:var(--muted,#4A4F55)">task accuracy</dt>
    <dd style="order:1;margin:0;font-size:1.45em;font-weight:600;line-height:1.15;color:var(--orange-text,#A64E12)">55%</dd>
  </div>
</dl>

**What changed.** The next version was trained with 30 more corrections.

**The result.** Task accuracy stayed about the same, at 55%. Orange picked up more dice, but there was a new kind of failure: in 7%
of its tries, it grasped the die and held on to it until the time ran out.

<figure>
  <img src="/assets/img/blog/follow-the-x/fig-hold.jpg" alt="Two rows of wrist-camera frames. Top: Orange on the arm at 17, 25, 35, and 45 seconds, the die in its jaws and the view unchanged. Bottom: the last 1.5 seconds of one of the corrections, the same view of a die held still in the jaws." loading="lazy">
  <figcaption>Figure 3: Top: Orange holding the die, 17 to 45 seconds into a try. Bottom: the last second and a half of a correction from its training data.</figcaption>
</figure>

**The cause.** Orange had learned this from its training data. Every correction ended with the die held still for about a
second and a half before the recording stopped. Each correction again
went into the training data twice, so in total that was about 4,600 frames, or 6% of the training data, in which the arm did not move.

### Experiment 2.2: pauses removed

<dl class="scores" style="display:flex;margin:.4rem 0 1.2rem;border:1px solid var(--rule,#D5D8D6);border-radius:8px;background:var(--card,#fff);overflow:hidden">
  <div style="flex:1 1 4.6rem;display:flex;flex-direction:column;padding:.55rem .7rem;border-left:0">
    <dt style="order:2;margin:.15rem 0 0;font-size:.74em;font-weight:400;line-height:1.3;color:var(--muted,#4A4F55)">picks</dt>
    <dd style="order:1;margin:0;font-size:1.45em;font-weight:600;line-height:1.15;color:inherit">88%</dd>
  </div>
  <div style="flex:1 1 4.6rem;display:flex;flex-direction:column;padding:.55rem .7rem;border-left:1px solid var(--rule,#D5D8D6)">
    <dt style="order:2;margin:.15rem 0 0;font-size:.74em;font-weight:400;line-height:1.3;color:var(--muted,#4A4F55)">into the tray, once picked</dt>
    <dd style="order:1;margin:0;font-size:1.45em;font-weight:600;line-height:1.15;color:inherit">96%</dd>
  </div>
  <div style="flex:1 1 4.6rem;display:flex;flex-direction:column;padding:.55rem .7rem;border-left:1px solid var(--rule,#D5D8D6)">
    <dt style="order:2;margin:.15rem 0 0;font-size:.74em;font-weight:400;line-height:1.3;color:var(--muted,#4A4F55)">task accuracy</dt>
    <dd style="order:1;margin:0;font-size:1.45em;font-weight:600;line-height:1.15;color:var(--orange-text,#A64E12)">85%</dd>
  </div>
</dl>

**What changed.** Each correction was cut at the point where the holding began. Nothing else changed, and no new data was recorded.

**The result.** Task accuracy rose from 55% to 85%. Orange no longer held on to the die in any try, and missed grasps fell from 29% of tries
to 12%.

## What Orange can and can't do now

**It picks the marked die.** In 60 tries, this version never picked an unmarked die.

**It hasn't learned to place a die on a given spot.** In this test, a die counts wherever it lands in the tray.

**It struggles outside the area it was trained on.** One die lay in a spot that no demonstration had covered, and Orange missed
it three times in a row.

Two lessons:

- **Pauses in the recordings are learned too.** Orange learned to wait at the start and to hold on at the end, and both came
  from pauses in its training data.
- **A correction should stop when the mistake is fixed.** Here, that is when the die is in the jaws. The extra second and a half
  after that was enough to teach Orange to hold on to the die.

The next step is to put the die down on a marked spot instead of in the tray.

## Detailed results

Rates with their 95% confidence intervals (Wilson), and the counts behind them. The last version is in blue.

<div class="ci" data-graph="versions">
<table><caption>Task accuracy</caption><tbody>
<tr title="95% interval: 18% to 57%"><th scope="row">Baseline <small>81 demonstrations</small></th><td class="track" aria-label="95% interval 18% to 57%"><span class="bar"><i style="left:18.1%;width:38.6%"></i><b style="left:35.0%"></b></span></td><td class="val"><strong>35%</strong> <small>7/20</small></td></tr>
<tr title="95% interval: 43% to 69%"><th scope="row">Experiment 1 <small>corrections and real-time chunking</small></th><td class="track" aria-label="95% interval 43% to 69%"><span class="bar"><i style="left:43.3%;width:25.8%"></i><b style="left:56.6%"></b></span></td><td class="val"><strong>57%</strong> <small>30/53</small></td></tr>
<tr title="95% interval: 42% to 68%"><th scope="row">Experiment 2.1 <small>more corrections</small></th><td class="track" aria-label="95% interval 42% to 68%"><span class="bar"><i style="left:42.4%;width:25.2%"></i><b style="left:55.4%"></b></span></td><td class="val"><strong>55%</strong> <small>31/56</small></td></tr>
<tr class=best title="95% interval: 74% to 92%"><th scope="row">Experiment 2.2 <small>pauses removed</small></th><td class="track" aria-label="95% interval 74% to 92%"><span class="bar"><i style="left:73.9%;width:18.0%"></i><b style="left:85.0%"></b></span></td><td class="val"><strong>85%</strong> <small>51/60</small></td></tr>
</tbody><tfoot aria-hidden="true"><tr><td></td><td class="axis"><span>0</span><span>50</span><span>100%</span></td><td></td></tr></tfoot></table>
<table><caption>Picks</caption><tbody>
<tr title="95% interval: 18% to 57%"><th scope="row">Baseline <small>81 demonstrations</small></th><td class="track" aria-label="95% interval 18% to 57%"><span class="bar"><i style="left:18.1%;width:38.6%"></i><b style="left:35.0%"></b></span></td><td class="val"><strong>35%</strong> <small>7/20</small></td></tr>
<tr title="95% interval: 45% to 71%"><th scope="row">Experiment 1 <small>corrections and real-time chunking</small></th><td class="track" aria-label="95% interval 45% to 71%"><span class="bar"><i style="left:45.1%;width:25.6%"></i><b style="left:58.5%"></b></span></td><td class="val"><strong>58%</strong> <small>31/53</small></td></tr>
<tr title="95% interval: 53% to 77%"><th scope="row">Experiment 2.1 <small>more corrections</small></th><td class="track" aria-label="95% interval 53% to 77%"><span class="bar"><i style="left:53.0%;width:24.1%"></i><b style="left:66.1%"></b></span></td><td class="val"><strong>66%</strong> <small>37/56</small></td></tr>
<tr class=best title="95% interval: 78% to 94%"><th scope="row">Experiment 2.2 <small>pauses removed</small></th><td class="track" aria-label="95% interval 78% to 94%"><span class="bar"><i style="left:77.8%;width:16.4%"></i><b style="left:88.3%"></b></span></td><td class="val"><strong>88%</strong> <small>53/60</small></td></tr>
</tbody><tfoot aria-hidden="true"><tr><td></td><td class="axis"><span>0</span><span>50</span><span>100%</span></td><td></td></tr></tfoot></table>
<table><caption>Into the tray, once picked</caption><tbody>
<tr title="95% interval: 65% to 100%"><th scope="row">Baseline <small>81 demonstrations</small></th><td class="track" aria-label="95% interval 65% to 100%"><span class="bar"><i style="left:64.6%;width:35.4%"></i><b style="left:100.0%"></b></span></td><td class="val"><strong>100%</strong> <small>7/7</small></td></tr>
<tr title="95% interval: 84% to 99%"><th scope="row">Experiment 1 <small>corrections and real-time chunking</small></th><td class="track" aria-label="95% interval 84% to 99%"><span class="bar"><i style="left:83.8%;width:15.6%"></i><b style="left:96.8%"></b></span></td><td class="val"><strong>97%</strong> <small>30/31</small></td></tr>
<tr title="95% interval: 69% to 92%"><th scope="row">Experiment 2.1 <small>more corrections</small></th><td class="track" aria-label="95% interval 69% to 92%"><span class="bar"><i style="left:68.9%;width:23.5%"></i><b style="left:83.8%"></b></span></td><td class="val"><strong>84%</strong> <small>31/37</small></td></tr>
<tr class=best title="95% interval: 87% to 99%"><th scope="row">Experiment 2.2 <small>pauses removed</small></th><td class="track" aria-label="95% interval 87% to 99%"><span class="bar"><i style="left:87.2%;width:11.7%"></i><b style="left:96.2%"></b></span></td><td class="val"><strong>96%</strong> <small>51/53</small></td></tr>
</tbody><tfoot aria-hidden="true"><tr><td></td><td class="axis"><span>0</span><span>50</span><span>100%</span></td><td></td></tr></tfoot></table>
<table><caption>Missed grasps <small>lower is better</small></caption><tbody>
<tr title="95% interval: 34% to 74%"><th scope="row">Baseline <small>81 demonstrations</small></th><td class="track" aria-label="95% interval 34% to 74%"><span class="bar"><i style="left:34.2%;width:40.0%"></i><b style="left:55.0%"></b></span></td><td class="val"><strong>55%</strong> <small>11/20</small></td></tr>
<tr title="95% interval: 24% to 49%"><th scope="row">Experiment 1 <small>corrections and real-time chunking</small></th><td class="track" aria-label="95% interval 24% to 49%"><span class="bar"><i style="left:24.3%;width:25.0%"></i><b style="left:35.8%"></b></span></td><td class="val"><strong>36%</strong> <small>19/53</small></td></tr>
<tr title="95% interval: 18% to 41%"><th scope="row">Experiment 2.1 <small>more corrections</small></th><td class="track" aria-label="95% interval 18% to 41%"><span class="bar"><i style="left:18.4%;width:23.1%"></i><b style="left:28.6%"></b></span></td><td class="val"><strong>29%</strong> <small>16/56</small></td></tr>
<tr class=best title="95% interval: 6% to 22%"><th scope="row">Experiment 2.2 <small>pauses removed</small></th><td class="track" aria-label="95% interval 6% to 22%"><span class="bar"><i style="left:5.8%;width:16.4%"></i><b style="left:11.7%"></b></span></td><td class="val"><strong>12%</strong> <small>7/60</small></td></tr>
</tbody><tfoot aria-hidden="true"><tr><td></td><td class="axis"><span>0</span><span>50</span><span>100%</span></td><td></td></tr></tfoot></table>
<table><caption>Picked an unmarked die <small>lower is better</small></caption><tbody>
<tr title="95% interval: 3% to 30%"><th scope="row">Baseline <small>81 demonstrations</small></th><td class="track" aria-label="95% interval 3% to 30%"><span class="bar"><i style="left:2.8%;width:27.3%"></i><b style="left:10.0%"></b></span></td><td class="val"><strong>10%</strong> <small>2/20</small></td></tr>
<tr title="95% interval: 2% to 15%"><th scope="row">Experiment 1 <small>corrections and real-time chunking</small></th><td class="track" aria-label="95% interval 2% to 15%"><span class="bar"><i style="left:1.9%;width:13.4%"></i><b style="left:5.7%"></b></span></td><td class="val"><strong>6%</strong> <small>3/53</small></td></tr>
<tr title="95% interval: 2% to 15%"><th scope="row">Experiment 2.1 <small>more corrections</small></th><td class="track" aria-label="95% interval 2% to 15%"><span class="bar"><i style="left:1.8%;width:12.8%"></i><b style="left:5.4%"></b></span></td><td class="val"><strong>5%</strong> <small>3/56</small></td></tr>
<tr class=best title="95% interval: 0% to 6%"><th scope="row">Experiment 2.2 <small>pauses removed</small></th><td class="track" aria-label="95% interval 0% to 6%"><span class="bar"><i style="left:0.0%;width:6.0%"></i><b style="left:0.0%"></b></span></td><td class="val"><strong>0%</strong> <small>0/60</small></td></tr>
</tbody><tfoot aria-hidden="true"><tr><td></td><td class="axis"><span>0</span><span>50</span><span>100%</span></td><td></td></tr></tfoot></table>
<table><caption>Never let go <small>lower is better</small></caption><tbody>
<tr title="95% interval: 0% to 16%"><th scope="row">Baseline <small>81 demonstrations</small></th><td class="track" aria-label="95% interval 0% to 16%"><span class="bar"><i style="left:0.0%;width:16.1%"></i><b style="left:0.0%"></b></span></td><td class="val"><strong>0%</strong> <small>0/20</small></td></tr>
<tr title="95% interval: 0% to 7%"><th scope="row">Experiment 1 <small>corrections and real-time chunking</small></th><td class="track" aria-label="95% interval 0% to 7%"><span class="bar"><i style="left:0.0%;width:6.8%"></i><b style="left:0.0%"></b></span></td><td class="val"><strong>0%</strong> <small>0/53</small></td></tr>
<tr title="95% interval: 3% to 17%"><th scope="row">Experiment 2.1 <small>more corrections</small></th><td class="track" aria-label="95% interval 3% to 17%"><span class="bar"><i style="left:2.8%;width:14.2%"></i><b style="left:7.1%"></b></span></td><td class="val"><strong>7%</strong> <small>4/56</small></td></tr>
<tr class=best title="95% interval: 0% to 6%"><th scope="row">Experiment 2.2 <small>pauses removed</small></th><td class="track" aria-label="95% interval 0% to 6%"><span class="bar"><i style="left:0.0%;width:6.0%"></i><b style="left:0.0%"></b></span></td><td class="val"><strong>0%</strong> <small>0/60</small></td></tr>
</tbody><tfoot aria-hidden="true"><tr><td></td><td class="axis"><span>0</span><span>50</span><span>100%</span></td><td></td></tr></tfoot></table>
<table><caption>Dropped on the way <small>lower is better</small></caption><tbody>
<tr title="95% interval: 0% to 16%"><th scope="row">Baseline <small>81 demonstrations</small></th><td class="track" aria-label="95% interval 0% to 16%"><span class="bar"><i style="left:0.0%;width:16.1%"></i><b style="left:0.0%"></b></span></td><td class="val"><strong>0%</strong> <small>0/20</small></td></tr>
<tr title="95% interval: 0% to 10%"><th scope="row">Experiment 1 <small>corrections and real-time chunking</small></th><td class="track" aria-label="95% interval 0% to 10%"><span class="bar"><i style="left:0.3%;width:9.6%"></i><b style="left:1.9%"></b></span></td><td class="val"><strong>2%</strong> <small>1/53</small></td></tr>
<tr title="95% interval: 1% to 12%"><th scope="row">Experiment 2.1 <small>more corrections</small></th><td class="track" aria-label="95% interval 1% to 12%"><span class="bar"><i style="left:1.0%;width:11.1%"></i><b style="left:3.6%"></b></span></td><td class="val"><strong>4%</strong> <small>2/56</small></td></tr>
<tr class=best title="95% interval: 1% to 11%"><th scope="row">Experiment 2.2 <small>pauses removed</small></th><td class="track" aria-label="95% interval 1% to 11%"><span class="bar"><i style="left:0.9%;width:10.4%"></i><b style="left:3.3%"></b></span></td><td class="val"><strong>3%</strong> <small>2/60</small></td></tr>
</tbody><tfoot aria-hidden="true"><tr><td></td><td class="axis"><span>0</span><span>50</span><span>100%</span></td><td></td></tr></tfoot></table>
</div>

## Training details

| | Baseline | Exp. 1 | Exp. 2.1 | Exp. 2.2 |
|---|---|---|---|---|
| Demonstrations | 81 | 111 | 111 | 111 |
| Of these, kept for checking | 9 | 17 | 17 | 17 |
| Corrections, each used twice | 0 | 25 | 55 | 55 |
| Frames trained on | 36,500 | 59,400 | 79,600 | 74,400 |
| Training steps | 60,000 | 65,000 | 85,000 | 80,000 |
{: .fit}

<dl class="rules">
  <div><dt>Trained part</dt><dd>100 of the 450 million parameters, mostly the action expert.</dd></div>
  <div><dt>Batch size</dt><dd>32 frames.</dd></div>
  <div><dt>Planning</dt><dd>50 steps ahead at 30 steps per second, with a new plan every 15 steps.</dd></div>
  <div><dt>Dice</dt><dd>Scattered or rolled onto the mat by hand, so each version was tested on different layouts.</dd></div>
</dl>
