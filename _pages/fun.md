---
title: "CDAC - Fun"
layout: textlay
excerpt: "Fun and useful interactive tools from the CDAC lab."
permalink: /fun/
---

# Fun

A small collection of interactive tools, demos, and learning aids built by the lab. Most run entirely in your browser — nothing to install.

### How to have rational preferences
Start with four rules that almost anyone would accept for taking risks rationally: you can always compare two options; your preferences don't go in a circle; nothing is infinitely better or worse than anything else; and adding the same side possibility to two options doesn't change which you prefer. Von Neumann and Morgenstern showed that these four rules are enough to give every outcome a number, its utility, and to pick the best of any set of options: the one with the highest average utility. This recipe is called expected utility theory. Choosing any other way means breaking one of the rules you started with, and because the recipe is plain arithmetic, it can be programmed into a computer or a robot. Four interactive figures explore the rules, ending with a two-question test that many people's choices fail. A four-step proof follows.

[**Launch the expected utility explainer →**]({{ site.url }}{{ site.baseurl }}/fun/expected_utility.html)

### How to quantify uncertainty
Shannon asked three things of a measure of uncertainty: that it change smoothly, that more equally likely options mean more uncertainty, and that a choice made in stages carry the same uncertainty as the choice made at once. Four interactive figures show how those requirements lead to the formula −Σ p log p, and why other measures fail them. A four-step proof follows.

[**Launch the entropy explainer →**]({{ site.url }}{{ site.baseurl }}/fun/shannon_entropy.html)

### How to have consistent beliefs: Cox's theorem
Ask only that degrees of plausibility be numbers, that they respect common sense, and that two ways of working out the same thing agree. Cox's theorem says those requirements force the rules of probability. Four interactive figures show why, starting with rules for "and" that contradict themselves and ending with the product and sum rules. A seven-step proof follows.

[**Launch Cox's theorem →**]({{ site.url }}{{ site.baseurl }}/fun/cox_theorem.html)

### How to have consistent beliefs: The Dutch book argument
Treat each of your degrees of belief as a price you would pay for a $1 bet. If those prices break the rules of probability, a bookie can offer you bets that each look fair and together lose you money whatever happens. Three interactive figures build the intuition: a single ticket, a three-horse race you can be booked on, and a turn as the bookie. The full derivation follows.

[**Launch the Dutch book argument →**]({{ site.url }}{{ site.baseurl }}/fun/dutch_book.html)

### How to choose the best candidate: The secretary problem (in pictures)
You interview candidates one at a time and must hire or pass on the spot. The best strategy is to pass on the first 37%, then hire the first person who beats everyone before them, and it wins 37% of the time. This walkthrough shows where both numbers come from, with a playable round, a figure for each step of the argument, and a full derivation at the end.

[**Launch the secretary problem →**]({{ site.url }}{{ site.baseurl }}/fun/secretary_problem.html)

### Extreme Charades
A pass-the-phone party game. Pick the number of teams, a difficulty tier (Hard → Brutal → Fiendish), and a word pack, then hand the phone around and act it out — no talking, no pointing, no spelling. Tap **Got it** when your team guesses, **Skip** to pass, and tap the timer to pause mid-turn. Highest score after all rounds wins. Designed for a phone screen.

[**Launch Extreme Charades →**]({{ site.url }}{{ site.baseurl }}/fun/charades.html)

### Bassline: learn to sing your part
Learn the bass line of a four-part hymn, one section at a time. Follow the full score, hear the other voices, jump to any note, and sing into your microphone for live feedback on your pitch. Your voice is analyzed in your browser and never uploaded. Headphones work best.

Hymns so far: *Come, Thou Fount of Every Blessing* and *All Creatures of Our God and King*.

[**Launch Bassline →**](https://mb-westover.github.io/bassline/)

### Fine-Tuning Lab: toy universes
Change one constant of nature and see what happens. Five simulations cover gravity, dark energy, the strong nuclear force, carbon's Hoyle state, and electromagnetism. Each one shows whether stars, galaxies, carbon, oxygen, and hydrogen still turn up, with our own universe drawn as a dashed line for comparison. These are simplified models, and the page explains what they leave out.

[**Launch Fine-Tuning Lab →**](https://mb-westover.github.io/fine-tuning-lab/)

### Two self-study courses: theory of computation and combinatorics
Interactive study versions of two free textbooks, with short daily sessions, quizzes, review cards, and animations. These are private study copies, so they need a password. Anyone can read the books themselves: [*Introduction to Theoretical Computer Science*](https://introtcs.org) by Boaz Barak and [*Combinatorics Through Guided Discovery*](https://bogart.openmathbooks.org) by Kenneth Bogart.

[**Open theory of computation →**](https://tcs-course.vercel.app) (password needed)

[**Open combinatorics →**](https://tcs-course.vercel.app/combinatorics/) (password needed)

### Dynamotype onset/offset trainer
A quiz tool to help you learn to recognize seizure **dynamotypes** — the characteristic onset and offset patterns of seizures. It drills you on the dynamotype taxonomy from Stacey and colleagues' "Dynamotypes for Dummies" toolbox and atlas.

[**Launch the dynamotype trainer →**]({{ site.url }}{{ site.baseurl }}/fun/dynamotype_quiz.html)

<small>Based on: Sheckler C, Kish K, Walker Z, Barkelew G, Crisp DN, Szuromi MP, Saggio ML, Stacey WC. *Dynamotypes for Dummies: A Toolbox, Atlas, and Tutorial for Simulating a Comprehensive Range of Realistic Synthetic Seizures.* eNeuro. 2025 Oct 23;12(10):ENEURO.0200-25.2025. doi: [10.1523/ENEURO.0200-25.2025](https://doi.org/10.1523/ENEURO.0200-25.2025). PMID: [41027733](https://pubmed.ncbi.nlm.nih.gov/41027733/); PMCID: PMC12549069. Code: [Dynamotypes-for-Dummies](https://github.com/Dynamotypes-for-Dummies).</small>

### Seizure bifurcations: onset & offset phase portraits
Seizures begin and end through distinct dynamical mechanisms, and a landmark idea in computational epilepsy — the Saggio–Jirsa taxonomy of seizure "dynamotypes" — classifies them by the type of bifurcation that switches the brain between resting and oscillating states. There are four ways a seizure can start and four ways it can stop, and each leaves a characteristic fingerprint in the EEG: a sudden jump, a gradual ramp-up in frequency or amplitude, a slowing-down before it stops, and so on.

This tool lets you see why. For each onset and offset type, the left panel shows the **phase portrait** — the geometry of the system's possible states, with its fixed points, limit cycles, and flow — while the panel below shows the resulting voltage trace *x(t)*. As the controlling parameter sweeps through its critical value, you watch the state space reorganize and the signal's signature emerge in lockstep. The bright marker is the system's current state; its position is projected onto the voltage axis so you can connect "where the system is" to "what the EEG shows."

**How to use it:** Toggle between Onset and Offset, then either press Play or drag the timeline handle to scrub through the transition. Slow it down to study the slow regions. Click a single type to see its vector field and labeled equilibria up close, or turn on the Flow swarm to watch how a whole cloud of starting states flows through the bifurcation.

[**Launch the bifurcation animator →**]({{ site.url }}{{ site.baseurl }}/fun/onset_offset_anim.html)

<small>Based on: Sheckler C, Kish K, Walker Z, Barkelew G, Crisp DN, Szuromi MP, Saggio ML, Stacey WC. *Dynamotypes for Dummies: A Toolbox, Atlas, and Tutorial for Simulating a Comprehensive Range of Realistic Synthetic Seizures.* eNeuro. 2025 Oct 23;12(10):ENEURO.0200-25.2025. doi: [10.1523/ENEURO.0200-25.2025](https://doi.org/10.1523/ENEURO.0200-25.2025). PMID: [41027733](https://pubmed.ncbi.nlm.nih.gov/41027733/); PMCID: PMC12549069. Code: [Dynamotypes-for-Dummies](https://github.com/Dynamotypes-for-Dummies).</small>

### Seizure dynamotype map explorer
The onset and offset bifurcations of the Saggio–Jirsa taxonomy aren't separate ideas — they're regions on a single map. This tool shows that map: a rotatable **parameter sphere**, shaded by the kind of dynamics that happen in each area (resting, seizing, or bistable), with the real bifurcation curves drawn as the boundaries between them. A seizure is simply a path across this map that dips out of the resting region, through the seizure region, and back.

You place an **onset** and an **offset** waypoint, and the dashed line between them is the trajectory the brain takes. The model rests unless that path actually runs through the **seizure** region — drag a waypoint so the line crosses the pink, and a seizure appears in the simulated EEG, with onset and offset signatures set by whichever bifurcation curves the path crosses. The EEG is generated by integrating the real fast-slow model continuously along the path, so it respects the hysteresis of real seizures: the brain only oscillates if the trajectory carries it across an onset bifurcation, not merely near one.

**How to use it:** Pick *onset* or *offset*, then click the sphere to drop that waypoint; drag to rotate. Watch the trace and synced spectrogram update. Use the sliders to set the rhythm frequency, measurement noise, and baseline drift, and toggle between the faithful **real model** and a faster **normal-form** approximation.

[**Launch the map explorer →**]({{ site.url }}{{ site.baseurl }}/fun/seizure_map_explorer.html)

<small>Based on: Sheckler C, Kish K, Walker Z, Barkelew G, Crisp DN, Szuromi MP, Saggio ML, Stacey WC. *Dynamotypes for Dummies: A Toolbox, Atlas, and Tutorial for Simulating a Comprehensive Range of Realistic Synthetic Seizures.* eNeuro. 2025 Oct 23;12(10):ENEURO.0200-25.2025. doi: [10.1523/ENEURO.0200-25.2025](https://doi.org/10.1523/ENEURO.0200-25.2025). PMID: [41027733](https://pubmed.ncbi.nlm.nih.gov/41027733/); PMCID: PMC12549069. Code: [Dynamotypes-for-Dummies](https://github.com/Dynamotypes-for-Dummies).</small>
