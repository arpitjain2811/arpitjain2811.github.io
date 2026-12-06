---
title: "Think, Point, Grasp"
theme: robot-learning
status: active
featured: true
order: 1
summary: "A robot arm that picks up a chosen die and places it on a chosen spot. Orange, the System 1 policy, learns motor skills; Friday, the System 2 planner, combines those skills to reach higher-level goals."
cast:
  - {name: Orange, role: "System 1: the policy"}
  - {name: Friday, role: "System 2: the planner"}
  - {name: SO-101, role: the arm}
media:
  video: /assets/media/roll-model/pick-place.mp4
  poster: /assets/media/roll-model/pick-place.jpg
  alt: "Overhead view: the arm picks the die marked with a magenta X and places it on a cyan ring."
  caption: "A practice attempt, sped up 2×. It picks the die with the X and sets it on the ring. This one worked; in that round, 6 of 10 made it onto the ring."
# The plan in four phases. Each post names its phase; a phase can have several posts.
phases:
  - {id: 0, title: "The setup", summary: "The arm, the cameras, the light, and the computer."}
  - {id: 1, title: "Reliable hands", summary: "Orange learns from demonstrations to pick up the marked die and place it where the second mark points, anywhere the arm can reach."}
  - {id: 2, title: "A smarter planner", summary: "Friday becomes a vision-language model that takes a goal in plain English, like \"line them up 1 to 6,\" and reaches it using Orange's skills."}
  - {id: 3, title: "Getting better with practice", summary: "Both learn from their own attempts, without new demonstrations."}
  - {id: 4, title: "Learning new skills", summary: "New skills, like pushing or stacking, from a handful of demonstrations and practice."}
# A published post with `project: think-point-grasp` and the same `series_order` replaces its planned entry.
planned:
  - {order: 0, phase: 0, title: "Building the rig", summary: "The arm, cameras, light and compute, and the three camera setups it took before a policy could learn."}
  - {order: 1, phase: 1, title: "Pick here, place there", summary: "From 27% to 93% at picking the marked die, then placing it on a target, and finding where it still fails."}
  - {order: 2, phase: 1, title: "Placing where it was never shown", summary: "Getting placement to work beyond the demonstrations."}
  - {order: 3, phase: 2, title: "Talk to it", summary: "Friday as a vision-language planner over pick and place."}
---
A fast **System 1** turns camera images into motor commands; a slower **System 2** reasons about the
goal and decides what System 1 should do next.

**Orange** (System 1) is a vision-language-action policy, currently a fine-tuned SmolVLA, driving an
SO-101 arm. It learns skills one at a time: pick up a die, place it, and later others.

**Friday** (System 2) uses those skills to reach goals Orange knows nothing about, such as clearing the
mat or lining the dice up by number, and checks every attempt.

The two talk only through marks drawn on the overhead camera image: an X on the die to pick and a ring
where it goes. That interface is simple to inspect, since every decision Friday makes is visible in
the same frame Orange acts on, and it keeps the two independent: Friday can be swapped or upgraded
without retraining Orange, and Orange never needs to understand the goal.

The project runs in four phases, each building on the last. The posts are grouped by phase below.
