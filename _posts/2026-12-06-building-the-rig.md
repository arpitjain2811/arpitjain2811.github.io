---
title: "Building the rig"
subtitle: "The arm, cameras, light, and compute behind Think, Point, Grasp, and the three camera setups it took before a policy could learn."
description: "The SO-101 arm, cameras, light, and GPU behind Think, Point, Grasp, and the three camera setups it took before a robot policy could learn to grasp a chosen die."
series: "Think, Point, Grasp, part 0"
project: think-point-grasp
series_order: 0
rig: v3
image: /assets/img/blog/building-the-rig/og.jpg
---

**Think, Point, Grasp** is a hands-on study of how a vision-language-action (VLA) policy learns to
handle real objects. Five identical dice sit on a mat. One is marked with an X in the camera image, and
the arm must pick up that die and place it where a second mark, a ring, points.

Dice make a strict test. They are small (about 25 pixels across in the overhead image) and identical
apart from their pips, so the policy can't pick the right one by shape or color. It has to follow the
mark. That cleanly splits the problem in two:

- **Orange**, the *System 1* policy, decides *how* to move. It is currently a fine-tuned SmolVLA model.
  From two camera images, the arm's joint positions, and one fixed instruction per skill ("pick up the
  marked dice," "place the dice on the ring"), it predicts a chunk of the next 50 joint positions,
  about 1.7 seconds of motion. The arm executes them at 30 Hz, and a fresh chunk is planned every half
  second.
- **Friday**, the *System 2* planner, decides *what* to do: which die to mark, where it should go, and
  whether each attempt worked. Friday never sends a motor command. The marks in the image are the only
  thing passed between the two.

This post covers the hardware Orange runs on and the three camera setups it took to get there.

**Two lessons from the setup:**

1. **The policy can learn only what its cameras show.** Before recording, check that the cameras show
   the die at the two moments that decide success, when the jaws close and when they open. Check on
   recorded frames, not live: watching live, the eye follows the whole motion and misses the one frame
   where the gripper hides the die. Teleoperate from the same camera views the policy gets, too. An
   operator looking at the table directly has *privileged information* the cameras lack, such as a die
   hidden behind the gripper, and the policy can't learn decisions made from it. Moving a camera later
   means re-recording every demonstration.
2. **Inference speed matters as much as training speed.** A policy that plans slower than the arm
   moves leaves the arm standing still, and the evaluation ends up measuring the computer instead of
   the policy.

## 1. The setup today

**The arm.** An SO-101, sold as a pair: a *leader* arm moved by hand and a *follower* arm that copies
it. Each has six motors (five joints and the gripper). Demonstrations are recorded by teleoperation:
moving the leader through the task while the follower's joint positions, both camera streams, and the
commands are logged at 30 frames per second. In the current phase, Orange learns from these
demonstrations by imitation; later phases add learning from its own attempts.

<figure>
  <img src="/assets/img/blog/building-the-rig/so101-wowrobo.jpg" alt="Two orange 3D-printed robot arms side by side, with a small camera board and its cable in front. Left: the leader arm, with a handle in place of a gripper. Right: the follower arm, with a two-finger gripper." loading="lazy">
  <figcaption>Figure 1: The SO-101 as it arrives assembled: the leader (left), moved by hand, the follower (right), which copies it, and the wrist camera (front). Photo: <a href="https://shop.wowrobo.com/products/so-arm101-diy-kit-assembled-version-1">WowRobo</a>.</figcaption>
</figure>

**The overhead camera.** An OAK-D Lite in front of the arm, looking down at the mat and streaming
640×480 color images. I chose it for its onboard compute and stereo depth, to leave room for later
experiments that need depth or run a model on the camera itself. A practical bonus: it can crop on the
sensor before scaling the image down, so the dice fill more pixels without moving the camera closer.
Closer in, the view would be steeper and more distorted toward the edges, and the gripper, which sits
above the table, would appear offset from the die beneath it.

**The wrist camera.** The small camera that ships with the arm, mounted on top of the gripper and
looking along the jaws. It gives Orange a close-up for the last few centimeters.

**The scene.** A dark mat, five white dice, and the two marks: an X on the die to pick and a ring
where it should go. The first experiments used a shallow white tray as a fixed target; Friday now
draws the ring wherever the die should land.

**The light.** At night, a desk lamp with a diffuser, since a bare bulb puts bright highlights on the
dice. By day, daylight through closed curtains. Both are in the training data, because a policy is
reliable only under light it has seen.

**The computer.** One Ubuntu desktop with an RTX 5080 GPU (16 GB) runs the arm, both cameras,
recording, evaluation, and training.

This is what Orange sees: the two camera images, with Friday's marks drawn on the overhead image.

<figure>
  <img src="/assets/img/blog/building-the-rig/fig-what-orange-sees.jpg" alt="Three copies of the same overhead frame. Left: as the camera captured it, with the gripper above a die. Middle: a magenta X drawn on that die. Right: a small cyan ring drawn on an empty spot of the mat." loading="lazy">
  <figcaption>Figure 2: The overhead view as captured (left), with the X that says which die to pick (middle), and with the ring that says where to place it (right). The ring is drawn on the same frame for comparison; in a real place, the die is already in the jaws. Part 1 explains the marks.</figcaption>
</figure>

## 2. Three camera setups

Each version of the camera setup fixed a problem the previous one exposed.

<figure>
  <img src="/assets/img/blog/building-the-rig/fig-rigs.jpg" alt="Three overhead views side by side. v1, straight down: the arm covers the die completely. v2, in front: the die sits between the jaws. v3, the same front view with the flat grasp: the gripper reaches the die while it stays in view." loading="lazy">
  <figcaption>Figure 3: The overhead camera in each version, at the moment of a grasp. Looking straight down (v1), the arm covers the die.</figcaption>
</figure>

### Version 1: straight down

The overhead camera looked straight down at the mat. After 60 demonstrations, the first policy put the
marked die in the tray 27% of the time. The failures showed why: at the moment of the grasp, the arm
itself blocked the camera's view of the die, so the policy couldn't see whether its grasp was working.

### Version 2: from the front

I moved the overhead camera to the front of the arm and started a new dataset, since demonstrations
recorded from one viewpoint don't train a policy that sees another. From the front, the near jaw hid
the die as the gripper closed. Rotating the wrist a quarter turn for every grasp put the jaws to the
left and right of the die in the camera's view.

### Version 3: a flat grasp, and the wrist camera on top

The quarter turn cleared the jaws but not the rest of the gripper. A gripper that comes down on a die
from above lands between any raised camera and the die. A script measured this on the recorded
frames: at the moment the jaws close, it counts the die's visible white pixels and compares them with
the same die before the arm moves, on frames without the X. In 56 top-down grasps, a median of 88% of
the die was hidden. When the gripper slid in flat along the table instead, the median was 12%, across
74 grasps. A flat approach puts the gripper beside the die rather than over it, so the overhead camera
can see into the jaws. Every grasp since uses it.

I also moved the wrist camera from under the gripper to on top. Underneath, its view was dark, and the
policy relied on it more than expected. In an offline test, graying out the wrist image raised the
error of the predicted approach (the mean joint-angle gap from the demonstration, on frames just
before the grasp) by 27% to 68%, depending on the policy tested. On top, the die is well lit.

Finally, I put the dice in a fresh layout for every demonstration, so the policy couldn't learn "the
marked die is usually over there," and recorded both by day and at night: 160 demonstrations. Every
policy in part 1 after the first trained on this setup.

## 3. Compute

**Run the policy where the GPU is.** For the first two versions, the arm ran from a laptop and only
training ran on the desktop. SmolVLA was fast enough on either machine, but a larger model was not.
I timed VLA-JEPA, a 2-billion-parameter VLA built on Qwen3-VL, on the laptop: it took 876 ms to plan
a 7-step action chunk, which covers only 233 ms of motion. Run synchronously, the arm would have stood
still about 79% of the time. On the RTX 5080, the same chunk took 81 ms, so I moved the arm and both
cameras to the desktop. Evaluations also use real-time chunking (RTC): the next chunk is planned while
the current one runs, so the arm keeps moving.

**What 16 GB is enough for.** Fine-tuning SmolVLA (450 million parameters) runs at about 3.8 steps per
second at a batch size of 32, roughly 100,000 steps overnight. NVIDIA's Isaac Sim simulator runs too.
Fine-tuning NVIDIA's larger GR00T model needs about 25 GB, so bigger models train on a cloud GPU
rented by the hour from Hugging Face.

**Software.** Hugging Face's open-source LeRobot library records, trains, and runs the policy. The
datasets live on the Hugging Face Hub.

## 4. Parts and cost

| Part | Cost |
|---|---|
| SO-101 leader and follower, assembled, with a wrist camera | $299 plus shipping |
| Two spare motors | $28 |
| OAK-D Lite overhead camera | $149 |
| Gooseneck desk mount for the overhead camera | $25 |
| Clamp-on LED desk lamp and a diffuser | about $30 |
| Dark mat, five dice | about $15 |
| Desktop with a 16 GB NVIDIA GPU | not counted |

Everything except the computer comes to about $545.

Next, part 1 covers teaching Orange to pick up the marked die and put it where
the ring points, and what it took to get from 27% to over 90%.
