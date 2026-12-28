---
title: "Think, Point, Grasp"
theme: robot-learning
status: active
featured: true
order: 1
image: /assets/media/roll-model/pick-place.jpg
summary: "A robot arm that picks up a chosen die and places it on a chosen spot. Orange, the System 1 policy, learns motor skills; Friday, the System 2 planner, combines those skills to reach higher-level goals; and Clementine, a small helper that practices in simulation, nudges Orange where it misses."
cast:
  - {name: Orange, role: "System 1: the policy"}
  - {name: Friday, role: "System 2: the planner"}
  - {name: Clementine, role: "the helper: small corrections"}
  - {name: SO-101, role: the arm}
media:
  video: /assets/img/blog/talk-to-it/circle.mp4
  poster: /assets/img/blog/talk-to-it/circle.jpg
  alt: "Overhead view: six dice start in a clump. The arm moves four of them, one after the other, until all six form a ring."
  caption: "Asked for a circle, Friday marks each die and its spot. Orange moves it there, with Clementine helping the aim. 5× speed."
# The plan in four phases. Each post names its phase; a phase can have several posts.
phases:
  - {id: 0, title: "The setup", summary: "The arm, the cameras, the light, and the computer."}
  - {id: 1, title: "Reliable hands", summary: "Orange learns from demonstrations to pick up the marked die and place it where the second mark points, anywhere the arm can reach."}
  - {id: 2, title: "A smarter planner", summary: "Friday becomes a vision-language model that takes a goal in plain English, like \"line them up 1 to 6,\" and reaches it using Orange's skills."}
  - {id: 3, title: "Getting better with practice", summary: "Clementine practices in simulation, without new demonstrations, and nudges Orange where it misses."}
  - {id: 4, title: "Learning new skills", summary: "New skills, like pushing or stacking, from a handful of demonstrations and practice."}
# A published post with `project: think-point-grasp` and the same `series_order` replaces its planned entry.
planned:
  - {order: 0, phase: 0, title: "Building the rig", summary: "The arm, cameras, light and compute, and the three camera setups it took before a policy could learn."}
  - {order: 1, phase: 1, title: "Follow the X", summary: "Teaching an SO-101 robot arm to pick up whichever die is marked, from 35% to 85% success."}
  - {order: 2, phase: 1, title: "Pick here, place there", summary: "A second skill for the same policy: putting the marked die down on a marked spot."}
  - {order: 3, phase: 1, title: "Try, check, try again", summary: "Friday without a language model: marking a die, judging the attempt, and trying again after a miss."}
  - {order: 4, phase: 2, title: "Talk to it", summary: "Friday with a language model: goals in plain words, from swapping two dice to a letter drawn with nine."}
---
## Meet the cast

<div class="cast" style="display:grid;grid-template-columns:repeat(auto-fit,minmax(min(100%,15rem),1fr));gap:.6rem 1.6rem;margin:0 0 2rem">
  <div style="display:flex;align-items:center;gap:.8rem">
    <img src="/assets/img/blog/cast/orange.png" alt="Orange, an orange robot arm with two big eyes, holding a die." width="92" height="92" style="width:92px;height:92px;margin:0;flex:none;border:0;background:none">
    <div style="font-size:.86em;line-height:1.4"><strong>Orange</strong> does the lifting. It is a pretrained model fine-tuned on a teleoperator’s demonstrations, so it moves the way they do.</div>
  </div>
  <div style="display:flex;align-items:center;gap:.8rem">
    <img src="/assets/img/blog/cast/friday.png" alt="Friday, a camera with two round eyes, looking down at dice, one marked with a magenta X, and a cyan ring." width="92" height="92" style="width:92px;height:92px;margin:0;flex:none;border:0;background:none">
    <div style="font-size:.86em;line-height:1.4"><strong>Friday</strong> spots what to do. It can’t touch the arm, so it points at a die, checks the result, and points again after a miss.</div>
  </div>
  <div style="display:flex;align-items:center;gap:.8rem">
    <img src="/assets/img/blog/cast/clementine.png" alt="Clementine, a small smiling clementine beside a die that is almost its size." width="92" height="92" style="width:92px;height:92px;margin:0;flex:none;border:0;background:none">
    <div style="font-size:.86em;line-height:1.4"><strong>Clementine</strong> helps Orange aim, one small nudge at a time. It was trained by reinforcement learning in simulation, where nobody has to pick up the dropped dice.</div>
  </div>
</div>

**Orange** is the fast part, System 1: it turns camera images into motor commands. It is a vision-language-action
policy, currently a fine-tuned SmolVLA, driving an SO-101 arm. **Friday** is the slower part, System 2: it reasons
about the goal, decides what Orange should do next, and checks every attempt. That way, Orange's skills can be combined to reach larger goals, such as clearing the mat or lining the dice up by number. **Clementine** is a small network on top of Orange
that corrects its motions and leaves Orange itself unchanged.

<figure>
  <video controls playsinline preload="none" poster="/assets/img/blog/cast/merry-christmas.jpg" aria-label="Cartoon: Friday spots a star lying in the snow, Orange lifts it to the top of a Christmas tree, and Clementine helps with the aim." style="display:block;width:100%;max-width:360px;margin:0 auto">
    <source src="/assets/media/cast/merry-christmas.mp4" type="video/mp4">
  </video>
  <figcaption>The cast at Christmas. Friday spots the star, Orange lifts it, and Clementine helps with the aim.</figcaption>
</figure>

## How they work together

Friday and Orange talk only through marks drawn on the overhead camera image: an X on the die to pick and a ring
where it goes. That interface is simple to inspect, since every decision Friday makes is visible in
the same frame Orange acts on, and it keeps the two independent: Friday can be swapped or upgraded
without retraining Orange, and Orange never needs to understand the goal.

The project runs in four phases, each building on the last.
