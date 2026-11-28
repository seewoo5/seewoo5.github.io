---
layout: posts
title:  "EPFL Packathon"
date:   2026-11-28
categories: jekyll update
tags: formalization
---

There was an in-person *Packathon* at EPFL this week.
This was a hackathon-like event where people could participate in the [sphere packing formalization project](https://github.com/thefundamentaltheor3m/Sphere-Packing-Lean).


### Online Packathon

After [the storm](https://www.nytimes.com/2026/06/08/science/ai-scoop-young-mathematicians.html), we (a superset of the maintainers) kept working on making progress.
We've met every week via Zoom, and we call it *Packathon* (Packing + Hackathon - IIRC David Renshaw at ICARM named it).
This forced me to keep making and reviewing PRs for the project, but progress was quite slow for the last few months, since everyone was busy with their own lives (I had to graduate). Also, it took months until we realized that we could just keep doing it in our own ways, instead of cleaning up some huge sorry-free code.

During one of the Zoom meetings, Maryna suggested the idea of having an "offline packathon", where she could use her funding to invite some Lean people to EPFL and make more progress on the project.
We thought it was a good idea, so we decided to do it!
Although we didn't have enough time to prepare for the workshop (we announced it a month before the workshop, and gave people only 2 weeks to consider applying), we discussed plans for this event every week and worked out the details.


### Preparing the offline packathon

We first sent invitations to a few people (who often participated in the online packathon, or who are experts in Lean and whose projects are somewhat related, or could be related, to our project), and some of them could make it.
Also, we made [an announcement on Zulip](https://leanprover.zulipchat.com/#narrow/channel/579629-Event-announcements/topic/Sphere.20Packing.20.22Packathon.22.20at.20EPFL.3A.20November.202026/near/632007927) and waited.
The hardest part for me was gathering people, and I was a bit worried since there were only a few applications in the first week (probably at most 5).
But we ended up with almost 20 applications in the end.
All the hard work, including booking hotels and preparing food, was done by Laetitia and the people at the Bernoulli Center; my only job was to reply to emails (cc'ing Laetitia).
Sid (and Claude) also made a cool poster for the packathon.

<p align="center">
<img src="/assets/images/packathon-poster.jpeg">
</p>


### What we did

During the packathon, we had 6 groups on different topics:

- Contour integration
- Analytic continuation
- Poisson summation
- Mathlib upstreaming
- Metaprogramming
- SphereCeti

Most of the groups - especially the first four - share the goal of formalizing *general* theorems that can eventually be upstreamed to mathlib.
For example, to formalize the proof of the main theorem, you only need to consider contour integrals over arcs or straight lines. However, we aimed to prove Cauchy's theorem for more general domains, such as convex ones.
Also, tons of theorems from this project have already been upstreamed to mathlib (see [here](https://github.com/thefundamentaltheor3m/Sphere-Packing-Lean/issues/368) for a short list), and there will be more.

Since many people wanted to participate in multiple groups, we divided them into two subgroups - the first three and the last three - and worked on one subgroup in the morning and the other in the afternoon.
I participated in the analytic continuation and mathlib upstreaming groups.
For analytic continuation, the main goal was to prove that a certain expression of the magic function is well-defined on $\mathbb{R}^8$.
Okay, I need to explain some math here.
To construct the magic function $f$, we start by writing it as $f = f_{+} + f_{-}$, where $f_{+}$ and $f_{-}$ are $\pm 1$-Fourier eigenfunctions (you can always do this for nice enough $f$ - left as an exercise).
Now, the miracle happens: if you assume that $f_{\pm}$ has the form

$$
f_{\pm}(\mathbf{x}) = \sin^2 \left(\frac{\pi s}{2}\right) \int_0^{\infty} \psi_{\pm}(it) e^{-\pi s t} \mathrm{d}t
$$

for $s = \|\|\mathbf{x}\|\|^2$, then $f_{\pm}$ becomes a Fourier eigenfunction if $\psi_{\pm} : \mathbb{H} \to \mathbb{C}$ satisfies a certain functional equation, which essentially says that $\psi_{\pm}$ are "quasimodular forms" (to prove this, you start with a different expression of $f_{\pm}$ as an integral over a trident-shaped contour, then do magic - a change of variables with Möbius transformations).
However, for the actual $\psi_{\pm}$ we use, the integral above only converges when $\|\|\mathbf{x}\|\| > \sqrt{2}$, since the $q$-expansion of $\psi_{\pm}$ starts from $q^{-1} = e^{-2\pi i z}$ (which is $e^{2\pi t}$ when $z = it$).
Fortunately, you can separate out the tail terms so that the remaining integral converges, and the tail terms give a rational function whose pole can be removed by the $\sin^2$ term.
In particular, if you view $s$ on the right-hand side as a complex variable, then you can show that the integral analytically continues from $\Re(s) > 2$ to $\Re(s) > -1$ (and the latter includes $s = 0$), and that was the goal of the analytic continuation group.
Although we haven't finished it, we made a lot of progress - see [this PR](https://github.com/thefundamentaltheor3m/Sphere-Packing-Lean/pull/524).
Also, the proofs for $f_{+}$ and $f_{-}$ (which are $a$ and $b$ in the original paper and in Lean) are almost identical, so we formalized the common theorem (Propositions 2.1 and 2.2 of [this paper](https://arxiv.org/abs/1907.08558)) and will apply it to both the $+1$ and $-1$ eigenfunctions.

For the mathlib upstreaming group, we discussed upstreaming a definition of "packing", although we haven't settled on a single definition yet.
You can find two PRs: [this](https://github.com/thefundamentaltheor3m/Sphere-Packing-Lean/pull/533) and [this](https://github.com/thefundamentaltheor3m/Sphere-Packing-Lean/pull/535).
We - or at least I - wanted to consider the general situation of packing a metric space with different possible shapes that isometrically embed into an ambient shape without overlapping (there are several problems that consider such "multipacking", e.g. [binary packing](https://arxiv.org/abs/1206.2608) or the [Meir-Moser conjecture](https://link.springer.com/article/10.1007/s00454-023-00523-y)).
We also started to upstream other theorems that have existed in our project for a long time, such as the [Jacobi identity](https://github.com/leanprover-community/mathlib4/pull/46565) ($\theta_3^4 = \theta_2^4 + \theta_4^4$) and the [$E_8$-lattice](https://github.com/leanprover-community/mathlib4/pull/46557).
There will be more!

There were also several talks.
On Monday and Tuesday mornings, there were talks by the maintainers (me, Sid, Chris, Maryna) on the overall project.
Lazar Milikic also introduced his [LeanFlow](https://arxiv.org/abs/2607.20503) and gave the participants access to it (I used it several times and it worked pretty well - I learned that open-weight models are good enough to formalize some theorems).
On Tuesday evening, Jireh Loreaux gave a talk on his new tactic `simp_side`, which is `simp` but allows side goals to be proved later.
On Wednesday, Moritz Firsching gave a talk on his project [Formal Conjectures](https://github.com/google-deepmind/formal-conjectures), which is, in my opinion, a very important project behind all the "big" results by company O and company A (note that the Formal Conjectures project is currently maintained by DeepMind).
On Thursday, Bhavik Mehta gave a talk on certifying the Riemann Hypothesis up to height $10^8$, and I think it was the best time to give the talk! The overall idea seems to have a wide range of applications in formally verifying numerical analysis.

Before the packathon started, I thought that the [schedule](https://seewoo5.github.io/EPFL-Packathon-2026/schedule/) was a little "packed". But I found that every participant was focused on formalizing, and I even got some PR alerts at night.
I think it went pretty well and we made significant progress on the project; probably more than we did in the past 10 months.

You can also find some random photos that were taken during the packathon [here](https://seewoo5.github.io/EPFL-Packathon-2026/gallery/).

### Easter eggs!

If you look around the website, you may randomly find some "eggs"; for example, you can drag and rotate the projection of the $E_8$ lattice and it shows the message `Back to the Coxeter plane` with an egg emoji, and hovering over the emoji gives you `E8-lattice-projections`.
This is one of eight (obviously!) "easter eggs" that I made for this special occasion, and I offered two prizes for people who discovered all the eggs and submitted them (in a certain way, which you also need to figure out).
Bhavik and Jeremy were the winners, and I gave them the following prizes.

<p align="center">
<img src="/assets/images/packathon-prizes.jpeg">
</p>

The "mystic ball" is a fortune teller with an icosahedral die inside an 8-ball, which is supposed to answer any question. Unfortunately, Bhavik asked whether P = NP, and the ball basically answered "I don't know". I originally considered buying an actual billiard ball, but it seemed too heavy and also unable to tell fortunes.

The other one is the book "Exit 8" by Genki Kawamura, which was originally [a famous video game](https://store.steampowered.com/app/2653790/The_Exit_8/) and was also recently made into [a movie](https://en.wikipedia.org/wiki/Exit_8_(film)).
I came up with the idea while I was doomscrolling YouTube to find a video to watch during dinner.

The easter eggs are still there - you can still try them yourself. In fact, you can find them as plaintext by inspecting the code in your browser; I thought I had tried hard enough to obfuscate them by hiding the code, but I was wrong.

As you might expect, the [website](https://seewoo5.github.io/EPFL-Packathon-2026/) is entirely vibe-coded, since I have zero experience with JavaScript.
However, since I really wanted to avoid the typical raw vibe-coded website (with the same rainbow color schemes, rounded rectangles, and emojis), I spent a nontrivial amount of time making it better and fancier.
In particular, giving [Swiss Style](https://en.wikipedia.org/wiki/Swiss_Style_(design)) as a reference was helpful.
Thank you my ~~old~~new pal Claude for implementing these!

<details markdown="1">
<summary>Answers (Spoiler)</summary>

- `E8-lattice-projections`: Drag and rotate the E8 figure on the main page.
- `sphere-packing-history`: On the "Venue" page, zoom out until you find all the other places related to the history of the sphere packing problem. Then the Bernoulli Center's description changes.
- `lean-infoview`: CMD (or CTRL) + SHIFT + ENTER, which is the shortcut for the Lean infoview in VSCode.
- `2d-packing`: On any page, type the word "pack" or the [Konami Code](https://en.wikipedia.org/wiki/Konami_Code), and 2D balls drop, one of which is red.
- `leaning-lean`: If you put your mouse cursor over any "Lean" on the webpage, it tilts.
- `bernoulli-twelve-691`: Put your mouse cursor on "Bernoulli" and wait for 12 seconds. I made this easier to find (by adding a counter), but forgot to push it.
- `coffee-break-residue`: If you don't do anything for 10 minutes, a coffee stain will appear in the bottom right corner of the page. I learned from the winners that you can "force" this by removing "hidden" via code inspection.
- `dimension-eight-home`: The one I'm most proud of. If you try to find extra webpages (especially the "submission" page) and fail, you will be redirected to a custom 404 page where you can play a simpler version of the Exit 8 minigame. It is harder than you think - I bet you won't be able to clear it on the first try unless you are lucky. I should've made it 3D...
- Once you find all of the egg codes, go to the submission page [here](https://seewoo5.github.io/EPFL-Packathon-2026/eggs/) (which you also need to find yourself) and enter the codes. Then you will get the final code.
</details>


### Concluding remarks

After organizing the packathon and having many formalizers at EPFL, I once again realized how important it is to talk to humans (instead of machine gods) and learn from them.
It's been 3 months since I arrived at EPFL, and due to some unexpected events, I've spent most of my time talking to machines about proofs written by machines (and giving talks to humans - which was the most enjoyable part).
During the packathon, we also used machines a lot to write actual code. However, I found (even before the packathon) that it is important to start by making good design choices before we actually ask machines, and I learned the same thing again during the packathon (of course, machines can now make good high-level decisions about definitions, but they are still not as good as humans).
I think, in this age, we should hold more workshops and conferences, so that we can keep having precious human conversations.
Machines are great, but humans are awesome!

<p align="center">
<img src="/assets/images/packathon-photo.jpg">
<br>
<em>Thank you all for coming!</em>
</p>

(A draft of this blog post was polished later with help from Claude.)
