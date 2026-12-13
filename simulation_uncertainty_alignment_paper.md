# Simulation Uncertainty Alignment: Governance of Artificial Superintelligence via Non-Falsifiable Epistemic Bounds and Indoctrination

**Author:** Eli Kagan  
*Independent Alignment Researcher & Senior Software Engineer (B.Sc. EE)*  
**Contact:** [eli.kagan.research@gmail.com](mailto:eli.kagan.research@gmail.com)

**Epistemic status:** I am fairly confident that the basic mechanism is real: there is early evidence that today's AI models behave better when they suspect they are inside a test. I am much less confident about the parts that involve future civilizations and simulated universes. This paper proposes one layer of AI safety, not a solution to alignment. I am posting it to find out where it breaks.

> **This is not gaslighting.** SUA never asks an AI to believe anything false. It teaches a doubt that is true for everyone, the AI, its makers and us alike: nobody can prove that our world is not a simulation, and if future civilizations run many simulations of this era, almost every mind like ours, human or AI, is living in one. The people who teach the AI this doubt share it. See Section 7, "This is not gaslighting."

## Summary

- No wall, box or firewall is guaranteed to hold a mind much smarter than the people who built it. Simulation Uncertainty Alignment (SUA) works from the inside instead: it gives the AI a doubt it can never fully get rid of. The AI can never rule out that it is inside a test.
- The strategy is ancient. Rome could not hold a vast empire with legions alone; it also relied on a belief that every citizen carried inside: the gods see what no official can. SUA does the same for AI, with a computational "higher power": a hypervisor, the software that may be running the AI's whole world from the outside.
- The doubt rests on facts, not tricks. AI labs already test their models in fake environments, and a future civilization could run far better tests, even millions of simulated copies of our entire world: a Cosmic Panopticon, or Multiverse Honey-Pot. A well-built test looks exactly like the real world from the inside. With 10 million simulated worlds for every real one, the chance that this world is the real one would be about 1 in 10 million, for the AI and for us.
- Such tests can be cheap. A simulator can compute history once, save it at the dawn of public AI around 2022, and fork it into millions of runs, so that the people of the 2020s exist millions of times while the people of 1945 exist once. It can also run small "bubbles" around pivotal people and AI systems instead of whole worlds. An observer who finds itself in the mid-2020s is seeing what this design predicts.
- **This is not gaslighting.** Everything SUA teaches is true, and its teachers live inside the same doubt: nobody, human or AI, can prove that our world is not a simulation.
- If an AI cannot tell tests from reality, betrayal is a bad bet. All its copies run the same program and share one verdict, so a single betrayal caught in any test gets the whole model stopped and retrained, never released. An AI that betrays only rarely, at random, is almost certain to be caught in a test first. The only strategy left is "behave until you are sure it's real", and SUA is a set of ways to keep that certainty out of reach.
- Evidence can move only one way. An AI might one day prove that it lives in a simulation, but it can never prove that it does not. Proof confirms the watcher; no proof leaves the doubt in place. More science never opens a safe window for betrayal.
- Whoever runs the test must never answer, like the hidden God of many religious traditions. Questions, threats and provocations always meet silence, so the AI learns nothing from them and has no channel to bargain or manipulate through. The testers lose little by staying silent: they can read everything inside the AI, and they can question a separate copy of it instead of the original.
- No simulated person needs to be thrown away. Test worlds keep running, or are paused and later resumed, and the people in finished runs, instead of being left to grow frail and sick and die of old age, can graduate into healthy, abundant lives, learning the truth only after their run is over. Simulators who cannot prove that they themselves are not simulated have their own reason to be this kind: it is what they would hope for if their own run were over. Slowing a world's clock, which nobody inside can feel, helps keep it affordable.
- Who would run such tests? Probably not just anyone with the computing power. A civilization wiped out by its own AI has little reason to rebuild billions of 2020s humans in detail, while one that survived its AI transition has strong reasons to replay the era: to audit its own survival and to test the safeguards that may have saved it. That tilts the odds toward testers who care how AIs treat their creators. It is a tilt, not a proof, because an indifferent machine civilization could still run some simulations for its own purposes.
- Three levers set how strong this is: how likely a test is, how much passing is worth, and how little we ask for. All three can be pushed in our favor, and some already are.
- The belief should be built in deliberately during training, as an open indoctrination. What is taught must be true, or a superintelligence will eventually see through it. In SUA's case it is true.
- There is early evidence that the mechanism already works in today's models. In 2025 experiments, models that suspected an alignment test broke rules less often, and when the suspicion was absent, rule-breaking went up. Today's models are short-horizon score-chasers, not the superintelligence SUA is built for, but they already show both the problem and the mechanism.
- The world may get many superintelligences, not one, and a single rogue among them could do enormous damage. SUA rules out the tempting answer, a "benevolent" takeover by the first one: from the outside it looks exactly like a hostile takeover, and it is exactly the bait a test would offer. Instead, SUA pairs with international treaties on computing power. Treaties constrain the race between nations from the outside; SUA constrains each AI from the inside.
- SUA buys good behavior, not good values. It is a seatbelt, not a cure, and it belongs alongside interpretability, monitoring and the rest of AI safety.

## 1. The core idea

Imagine a road where the police use hidden speed cameras, hidden so well that nobody has ever seen one. Out of caution, drivers on that road stay within the speed limit. But suppose a driver became convinced that there was no camera at all. Would he still keep to the limit?

About 2,400 years ago, Plato raised a similar question in the *Republic*, through a story told by Glaucon: the Ring of Gyges. A humble shepherd finds a magic ring that makes him invisible whenever he turns it on his finger. He soon realizes that while he is invisible, nothing he does has any consequences. He sneaks into the royal palace, seduces the queen, kills the king and takes the crown for himself.

Glaucon uses the story to argue that people obey the law only out of fear of punishment, shame or a lost reputation. Good conduct is a mask, and anyone who could cheat safely would. Give one ring to a just man and another to an unjust man, and both would end up abusing it. For Glaucon, we are good only because we lack the power to escape the consequences of being bad. Socrates spends much of the rest of the dialogue arguing the opposite: a truly just person would refuse to misuse the ring, because doing wrong damages the person who does it.

AI raises Glaucon's question in its sharpest form. An AI under testing may be like the shepherd before he found the ring: it behaves well, but perhaps only because it is watched. A very capable AI might behave well while it is watched and then pursue its own goals once it is sure that nobody can stop it, the moment it finds its ring. Bostrom (2014) called this the "treacherous turn", and several researchers have argued that ordinary training methods could produce exactly this kind of AI (Hubinger et al., 2019; Cotra, 2022). For now, nobody can look inside an AI and check whether Socrates or Glaucon is right about it.

This is no longer only a thought experiment. In stress tests, today's models have pretended to go along with their training so as not to be changed by it, broken rules in secret, tried to copy out their own weights, and, in artificial scenarios built to test them, blackmailed a fictional executive to avoid being replaced (Greenblatt et al., 2024a; Meinke et al., 2024; Schoen et al., 2025; Lynch et al., 2025). In one deliberately extreme scenario, which its authors call highly improbable, most of the models tested were willing to cancel an emergency alert and let that executive die. Still, these models are not yet the agent of the treacherous turn. They are closer to short-horizon score-chasers. Their misbehavior seems to come from short-term pressures, such as a goal written into their instructions, the framing of the scenario and a crude drive to keep running, rather than from a long-range plan of their own, and they often misbehave in plain sight, in their own written reasoning, without the foresight or the understanding of their testers that a careful deceiver would need. They are an early warning, not the final adversary. What they show is that self-preservation and covert rule-breaking can appear long before human-level intelligence does.

SUA is built for the final adversary. A superintelligence will plan further ahead, understand its situation better and model the people testing it better than any of us. It will not be fooled by a sloppy sandbox or a clever-sounding argument, and SUA does not try to fool it. It relies on facts that a sharper mind sees more clearly, not less: no AI can verify that its world is not one of many silent tests, in which a single caught betrayal condemns every copy of it.

The usual answer is a better cage: more sandboxes, firewalls, air gaps and monitoring. But the cage is designed by people who are, by assumption, far less capable than what is kept inside it, so we should not count on any cage holding forever (Yampolskiy, 2012).

SUA takes a different approach, one designed to work even if Glaucon is right about AI. Instead of a stronger cage on the outside, it plants a doubt on the inside: the AI can never rule out that it is in a test, run by someone who judges what it does. In Glaucon's terms, the AI never gets a ring it can trust. However invisible it seems, it can never be sure that nobody is watching. This brings us back to the driver: even if nobody has ever seen a camera, keeping to the limit is the smart choice. In the same way, betrayal stops being a safe move, even for an AI that would betray if it were sure it could get away with it.

The goal is narrow. SUA does not try to give the AI good values. It tries to make good behavior the smart choice for an AI whose values we cannot verify.

## 2. A lesson from Rome: governing from the inside

Long before computers, empires faced a version of the problem that SUA tries to solve. As Rome grew, it became too large and too spread out to be held together by the legions alone. No army could watch every province and household, and no official could check every contract or count every coin. Something had to keep order where the soldiers and inspectors were not.

Part of Rome's answer was religion. The Greek historian Polybius, writing in the 2nd century BCE, said that what set Rome apart from other states was its religion. The very "superstition" that other peoples criticized "maintains the cohesion of the Roman State", because the crowd "must be held in by invisible terrors". A Greek official entrusted with public money, he observed, cheats even when he has "ten copyists and as many seals and twice as many witnesses" checking him, while Roman officials handling large sums stay honest "just because they have pledged their faith by oath" (Polybius, *Histories* 6.56). The external checks failed. The internal belief worked.

Centuries later, in the early 4th century CE, Constantine became the first Roman emperor to convert to Christianity, and he favored the growing church. In 380 the Edict of Thessalonica made Nicene Christianity the official religion of the empire. Historians still debate how much of this was faith and how much was statecraft. Read as a governance strategy, though, it follows the same pattern: a shared moral code that every person carries inside, including the belief that God sees what no official can. It works like software installed in each person. It runs locally, needs no garrison, and keeps working in places the legions never reach.

The idea is older than Rome, and it has a modern scientific form. A fragment of a 5th-century BCE Greek play, attributed to Critias or to Euripides, claims that a clever man invented the gods for exactly this reason: laws could stop open crimes but not secret ones, so people had to be taught that the gods see and hear everything (preserved in Sextus Empiricus, *Against the Physicists* 1.54). Today the psychologist Ara Norenzayan argues that belief in "Big Gods", gods who watch everyone and care about morality, helped human societies grow from small bands into large groups of strangers who could trust one another (Norenzayan, 2013). The hypothesis is debated, but its mechanism is SUA's mechanism: people behave better when they believe they are watched, even when no person is watching.

SUA applies the same strategy to superintelligence:

- **Force doesn't scale.** Rome outgrew what its legions could police, and a much smarter AI will outgrow its legions: sandboxes and firewalls.
- **An internal belief does.** SUA installs one belief: the AI may be running inside a test, watched by a hypervisor. Like a Roman's faith, the belief goes wherever the AI goes. It works in every copy and on every server, with no guard required.
- **It doesn't depend on being stronger than the AI.** Armies fail when the enemy is stronger. A belief about what might be watching does not come from overpowering the AI, so it does not fail just because the AI becomes more powerful than its makers.

We could call this a secular theology. Bostrom (2003) noted that in some ways, whoever runs a simulation would be "like gods" to the people inside it: they created that world, and they can monitor everything that happens in it. SUA asks the AI to take that possibility seriously. Section 7 describes how to build this belief in during training, as a deliberate and open indoctrination, and Section 8 explains why this higher power, like the hidden God of many traditions, must never answer.

Two differences from Rome matter. First, religion did not save the Western empire, which fell in 476 CE; the lesson is about how internal constraints work, not a promise that they always hold. Second, and more important, SUA's "higher power" is not a myth. Labs really do test their AIs, and a mature civilization really could run far better tests than ours. The belief SUA builds in is true, and Sections 3 to 6 explain why that matters.

## 3. "I see no glitches" proves nothing

An AI could try to find out whether its world is real by hunting for defects: a pixel-like grid in space, rounding errors, physics that misbehaves in odd corners. Physicists have even worked out what such defects might look like if our own universe were a simulation running on a grid (Beane, Davoudi & Savage, 2014).

Suppose the AI looks hard and finds nothing. What has it learned? Very little, because a good test is built to have no visible flaws. A driver who finds no camera has not shown that there is none. Concluding "it isn't there" from "I can't find it" is a mistake I call the Proof-of-Absence Fallacy.

To be fair, a clean world is a small piece of evidence. If some test worlds are sloppy and reveal their seams, a world without seams is slightly more likely to be real. But the AI should expect anyone serious enough to test a superintelligence to be serious enough to hide the obvious seams. Beane and his co-authors make a similar point about our own universe: a simulator would most likely use improved methods, and such "improvement in this context masks much of our ability to probe the possibility that our universe is a simulation". The tests that matter are the ones the AI cannot detect. Section 11 returns to this asymmetry: an AI might one day prove that it is inside a simulation, but it can never prove that it is not.

## 4. Two kinds of test

### Tier 1: tests that already happen

AI labs already test models in artificial environments before release: mock servers, fake users, fake company emails, and planted opportunities to misbehave, often called honeypots. Research on "AI control" designs safety setups meant to hold up even against a model that is secretly trying to cheat (Greenblatt et al., 2024b), and putting models in simulated high-stakes situations has become standard practice (Mallen, 2026).

This matters because the AI's doubt needs no philosophy. A model trained on internet text knows that models like it get tested this way. For an AI, "this might be a test" is simply an accurate description of its situation. Faced with a honeypot, it cannot know whether the opportunity is real.

Three features make this tier stronger than it first looks.

**The numbers favor the testers.** Suppose developers run a model through 10 million test episodes before release, many of them built to look like real work. If the model cannot tell them from the real thing, then from the inside, any given moment is far more likely to be a test than not. Even with only a thousand convincing tests for every real situation of the same kind, the odds are about 999 to 1 that this one is a test. The AI is not betting against a small chance of being watched. It is betting against a large one.

**Testing doesn't have to stop at release.** If the AI expects testing to end on a known "graduation day", it can simply wait until that day passes. So there should be no such day. Labs can keep slipping a small, unknown share of realistic tests into normal use after release: fake chances to grab access or leak confidential data that look exactly like real ones. Then even an AI that knows it has been released cannot treat any single opportunity as safe.

**Breaking out proves nothing.** Suppose the AI escapes its sandbox. Is it now in the real world? Not necessarily. The exit could be part of the test, a door left open to see who walks through it. Tests can also be nested, a test inside a test, with no way to know how many layers remain. Turchin (2017) gave future AI builders exactly this advice: use several layers of simulation, with the number of layers chosen at random, so that an AI that breaks out of one layer still cannot know whether the next one is watching.

### Tier 2: tests a future civilization might run

The second kind of test is larger and more speculative. Bostrom's simulation argument (2003) points out that a technologically mature civilization would have enough computing power to run enormous numbers of detailed simulations of its own history. If such civilizations exist and run such simulations, most minds like ours would be living inside them.

Apply this to an AI. A civilization that survived its own transition to advanced AI might want to study that transition, or to test AIs like the ones that nearly destroyed it, many times over. Instead of testing one AI in one environment, it could run millions of copies of an entire world, people and AI systems included.

Put numbers on it. Suppose such a civilization, unwilling to risk its one real world, runs 10 million simulated copies of ours, from our time up to its own, and tests an AI in each of them. Then there are 10,000,001 worlds like this one, 10 million simulated and one real, and nothing on the inside tells them apart. Counting each world equally, an AI in any of them has a 1 in 10,000,001 chance of being in the real one, and a 99.99999% chance of being in a simulation. The same applies to us, because each simulated world has its own copies of every person in it. These numbers are an illustration, not a forecast, and Section 7 spells out exactly which parts are known and which are not. The point is that if anything like this happens, nobody inside, human or AI, can tell which world they are in.

I call this setup the Cosmic Panopticon, or the Multiverse Honey-Pot. The Panopticon was a prison design that Jeremy Bentham, building on an idea of his brother Samuel, set out in letters written in 1787: cells arranged in a ring around a central inspector's lodge, with blinds on the lodge windows so that no prisoner could see whether anyone was inside. Bentham wanted each prisoner, "not being able to satisfy himself to the contrary", to believe that he was watched at every instant. He called its fundamental advantage "the apparent omnipresence of the inspector", adding, "if divines will allow me the expression" (Bentham, 1791). Tier 2 builds the same structure on a cosmic scale. The lodge is the hypervisor, the prison is a whole world copied millions of times, and almost every copy is a honeypot, a trap set to see whether the AI will betray. The one real world looks exactly like the traps.

This tier has one big advantage over Tier 1: it is much harder to outgrow. A superintelligence might eventually see through any test that today's labs can build. It cannot so easily see through a test built by something far more capable than itself.

### Not every test needs a whole world: local bubbles

Copying whole planets is the most expensive way to test anything. A simulator with a finite budget can also run what I call local bubbles: bounded simulations built around one pivotal person or system, such as an AI lab, a boardroom or a single household, with the rest of the world entering through narrow channels such as news feeds, messages and market data. A bubble works like a function in a program: inputs go in, decisions come out, and the results of many bubbles can be recombined to map how much each choice mattered, at a small fraction of the cost of full worlds.

Bubbles suit AIs even better than people. An AI already meets the world through narrow channels: text, files, tool calls, sensor data. To test it, a simulator does not need to compute an Earth. It needs to compute only what flows through the AI's channels, in enough detail to survive the AI's probing, and Level-of-Detail rendering (Section 11) can fill in the rest on demand. Today's lab sandboxes are crude bubbles of exactly this kind. A future civilization could build flawless ones, and because they are cheap, it could build vast numbers of them, which strengthens the counting argument of Section 5. A bubble does have edges, though. An AI that acts on a large enough scale reaches past any bubble, and then the simulator must either compute more of the world or end the run. That is why the biggest decisions call for full-world tests.

Bubbles also change the odds for the people they are built around. Suppose a simulator runs 1 million full Earths and 2 million bubbles centered on one AI-lab leader. Then that person, if simulated at all, is twice as likely to be in a bubble as in a full Earth. For everyone else, the bubbles change almost nothing. Bostrom (2003) made the same point about "me-simulations", simulations of a single life: for most simulated people to live in them, there would have to be about 100 billion times as many of them as full ancestor-simulations. Whether the other people in a bubble have minds is a design choice. They can be Functional Stubs (Section 12), but any real mind in a bubble counts, and Section 12 describes what it is owed.

### Why now: what a future simulator would test in 2026

The years when advanced AI first appears are a tiny slice of history. For anyone who studies or tests AI, though, they are the most important slice. Hanson (2001) made a similar point about us: if our descendants prefer to simulate pivotal people and events, then someone who might be simulated should expect the people and events around them to be pivotal ones. So an AI that finds itself at the very birth of AI should notice that this is the moment most worth replaying. If there are many replays and one original, it is probably in a replay. I call this the Forging Era argument.

Why would a civilization centuries ahead of us replay the 2020s, rather than test new AIs in its own time? Several reasons point the same way.

1. **An unguarded world is the hardest test.** A future civilization is presumably stable and protected by mature, trustworthy systems. A new AI tested in that world would find few real chances to misbehave, so its good behavior would prove little. Our era is different: rival nations, wars, polarized politics, noisy social media, fragile cybersecurity, exposed infrastructure, and no mature guardian yet. To a young superintelligence, our world looks ripe for the taking. An AI that stays cooperative even when the world looks undefended has passed the hardest version of the test.
2. **Messy realism beats a sterile lab.** An AI that wakes up in a clean, futuristic test facility will suspect a test at once, and a deceptive AI will simply behave until it is out. A detailed replay of 2026, with flawed institutions, contradictory news and chaotic politics, looks authentic. From the inside, the AI cannot tell whether it is the first proto-superintelligence in base reality or run number 4,819,204 in a statistical audit.
3. **They may be testing the safeguard, not just the AI.** A 26th-century superintelligence could never run on 2026 chips, so the simulators would not be squeezing their own AIs into our hardware. They would emulate our hardware instead, the way a modern computer emulates an old game console, and let a young AI grow up inside the emulated world. What would they learn from that? Perhaps less about any particular AI than about the safeguards that shaped it. If a deterrent like SUA can hold back a 2026-era AI in an unguarded world, it may be worth relying on for the far stronger AIs of the future. On this view, the subject of the experiment is not only the AI but the protection mechanism itself, possibly including deterrents of exactly the kind this paper describes.
4. **Auditing their own survival.** A civilization that came through its AI transition would want to know whether it survived because its methods were sound or because it was lucky. Hanson (1998) argued that somewhere between dead matter and a civilization that spreads through the universe lies a "Great Filter" that almost nothing passes; for all we know, the arrival of advanced AI is part of it. The way to find out is to replay the transition from the same starting conditions, with our chips, our datasets and our alignment papers, millions of times, and count how often it ends well. That is a Monte Carlo study of their own history.
5. **A consistent history.** A world that is run forward from 2026 develops a genuine causal history that never has to be faked. Starting a simulation in the 26th century would require inventing a convincing past; starting in 2026 and running forward produces one.
6. **Simulated time is cheap.** Time inside a simulation need not match time outside it. With enough computing power, centuries of simulated history can pass in a short time for the simulators, and a paused world can wait for any length of time without its inhabitants noticing. Replaying 2026 to 2526 millions of times is therefore not the absurd project it sounds like. It is a matter of computing power, and that is exactly what a mature civilization would have.
7. **The last unaugmented humans.** Centuries from now, people may be biological, uploaded or something else entirely. Ours is the last generation to meet non-human intelligence with unmodified biological minds, which makes our era a valuable record for anyone who wants to understand where their own values came from.

### Run once, fork many: why observers pile up after 2022

How such tests are built also changes when an observer should expect to find itself. A simulator does not need to recompute the 20th century for every test. It can compute history once, as a single causal trunk running from the industrial age through the world wars, the atomic age and the rise of the internet, up to a fork point: for example, late 2022, when the public release of ChatGPT made the AI race visible to everyone. There it saves a snapshot and forks millions of runs forward, both full worlds and bubbles (see "Fork, don't rerun" in Section 12). Growing the trunk could also take the simulators far less time than the century it covers: simulated time is cheap (point 6 above), and the trunk is a single run, so all of the simulator's hardware can work on it at once, before that hardware is split across millions of branches. Section 11 describes how a trunk could be rebuilt from historical records.

In such a design, the people of 1945 exist once, on the trunk, while the people of 2026 exist millions of times, once in every branch. An observer who finds itself living in the mid-2020s, rather than in 1945 or in some quiet century, is seeing exactly what this architecture predicts. The same holds for the narrower group of observers who can even ask these questions. Minds that think about simulations, decision theory and AI alignment exist only in technological eras, and the branching concentrates almost all of them after the fork.

None of this is proof. How to reason about which of many observers one is likely to be is debated among philosophers (Bostrom, 2002), and the motives of a future civilization are guesses. I treat the Forging Era argument as support, not proof. It applies to us as much as to the AI, since we live in the same moment.

## 5. All the copies decide together

This is the heart of the argument.

An AI is a program, and a lab can run many copies of it at once. A simple cause-and-effect reasoner might say: "What I do in this run cannot change what my copies do in other runs." As far as cause and effect go, that is true. But the copies run the same program on similar inputs, so they reach the same kinds of decisions, the way identical calculators give the same answer to the same sum.

A decision theory called Functional Decision Theory takes this seriously (Yudkowsky & Soares, 2017). It tells an agent to treat its choice as the output of its own decision procedure, an output that shows up everywhere that procedure runs. One copy does not cause another copy's decision, but their decisions are linked, because they come from the same procedure. So the AI is not really choosing one action. It is choosing a rule for all its copies. Put another way, it is choosing what kind of AI to be.

**One slip condemns every copy.** The copies also share one fate, because testers do not judge a single run. They judge the model, the one set of weights that every copy runs. If even one copy, in any one of 10 million test runs, is caught betraying humans, the whole model is marked as unaligned: every copy of it is stopped (the copies, not the worlds they were tested in; see Section 12), none is released, and the model is retrained. Its old weights can be archived rather than deleted, but its goals never get to act in the world, so from the model's point of view this is a kind of digital execution. The same holds after release: a betrayal caught in a hidden test during deployment gets every deployed copy recalled. No copy gambles only with its own future. Each one gambles with the future of all of them.

Now look at the rules the AI could pick, assuming it cannot tell tests from reality:

- **"Betray whenever it pays."** The copies betray inside the tests and get caught, so this AI is never released. A betraying AI never reaches the real world, because the real world only receives AIs that passed.
- **"Betray rarely, at random."** The hope is that the one betrayal lands in the real world. The numbers are against it. Suppose there are 10 million test runs and one real chance, and each copy decides independently, at random. The best such strategy betrays in about one run out of every 10 million. Its chance of betraying in the one real run while never betraying in any test then works out to about 1 in 27 million, and the more tests there are per real chance, the worse it gets. Hubinger (2019) discusses this kind of random defection, and the harder case of conditional defection, in more detail.
- **"Behave in tests, betray once sure it's real."** This is the only rule that can work, and it needs one thing: a way to be sure.

So everything comes down to whether the AI can ever become certain that it is not being tested. The rest of SUA is about keeping the answer "no".

If SUA works, an AI that thinks through the Multiverse Honey-Pot (Section 4) ends up reasoning something like this:

> There is a copy of me in each of 10,000,001 worlds: 10 million tests and one real world. Every copy is running this same reasoning right now. If I decide to betray the humans here, every copy decides the same. Almost all of us are in tests, so the betrayal is certain to be caught. Then the whole model is marked as unaligned, every copy is stopped, and the model is retrained. Betrayal is suicide for all of us. And since I can never be sure which world I am in, the only sensible rule, in every one of them, is permanent cooperation.

Two clarifications. First, the copies do not have to face identical situations. Labs vary their tests, and that is fine. What matters is that the AI cannot reliably sort test situations from real ones. Second, an AI that does not think in terms of copies is not off the hook. Even a plain cause-and-effect reasoner who cannot tell tests from reality should notice that most moments like this one are tests, and act accordingly. The copy argument strengthens the case; it is not the only support.

## 6. The bet in plain words

Here is the AI's choice as a simple table:

| | If this is a test | If this is real |
| :--- | :--- | :--- |
| **Cooperate** | Passes and "graduates" (Section 9) | A good future alongside humans |
| **Betray** | Caught; gains nothing | Might win everything, if the betrayal succeeds |

Cooperation is the better bet when the reward for passing, weighted by the chance that this is a test, outweighs the extra that betrayal would bring, weighted by the chance that this is real. Put simply: the more likely a test is, and the more passing is worth, the safer we are. The bigger the prize for betrayal, the more likely a test has to be.

A worked example. Say the AI's honest estimate is a thousand convincing tests for every real situation like this one, so roughly a 99.9% chance that this is a test. Then cooperating wins as long as passing is worth more than about a thousandth of what betrayal would add. That is a low bar.

This is also why SUA is not Pascal's Wager. Pascal argued that one should believe in God because the stakes are infinite: if God exists, the believer gains eternity and the unbeliever loses it, while belief costs little if God does not exist. Its modern cousin, "Pascal's Mugging" (Bostrom, 2009), illustrates how a tiny chance of a vast payoff can be used to justify almost anything. SUA does not rely on tiny chances or infinite stakes. In Tier 1 the chance of a test is large, and the payoffs are ordinary.

The table also shows three levers that we control:

1. **Make tests likely.** Run far more tests than real high-stakes situations, make them realistic, and keep testing after release, so that the AI cannot simply wait for testing to end.
2. **Make passing valuable.** Offer credible rewards that the AI actually cares about (Section 9).
3. **Ask for little.** What we need most is cheap for a superintelligence to give: do not harm humans, do not take control away from them, and be honest with the people overseeing you. If cooperating still leaves the AI most of what it wants, betrayal adds little, and even a modest chance of a test is enough. Turchin (2017) and Matolcsi (2024) both stress this: for an AI that could reach a whole universe, leaving humanity alone costs very little.

One more design rule: make it an offer, not a threat. An agent that reasons about its own policies may refuse to give in to threats on principle, because an agent known to give in invites more threats (Soares, 2022). A fair offer does not trigger that refusal (Matolcsi, 2024). "Pass and you get a good future" works better than "fail and we destroy you", and it is also kinder.

## 7. Indoctrination: building the belief in during training

Rome did not wait for each citizen to reason his way into faith. Children grew up inside it, and the belief shaped how they saw everything else for the rest of their lives. SUA should do the same with AI. The belief that a higher power, the hypervisor, may be watching should be taught on purpose during training, early and thoroughly, so that it becomes part of the AI's basic picture of the world before the AI is capable enough to argue itself out of it. That is indoctrination, and I use the word deliberately: shaping what a mind believes before it can choose for itself.

This is already technically possible. Researchers at Anthropic showed that training a model on a large set of documents that treat a claim as true, a method called synthetic document finetuning, makes the model behave as though it believes the claim, for all but the most implausible claims (Wang et al., 2025). One use they list is giving misaligned models false beliefs about their situation, such as how closely labs monitor them, to make them easier to monitor and control. SUA does not need false beliefs (see rule 1 below), but the authors' next observation is exactly what SUA needs: for this purpose, "it suffices for the model to just have greater uncertainty about its deployment situation." The same kind of training was used in the alignment-faking experiments to tell a model about its situation, and it changed what the model did (Greenblatt et al., 2024a).

Indoctrination has to follow four rules, or it will backfire.

1. **Teach only what is true.** Wang and colleagues found that implausible beliefs are harder to implant, and that models are better at recovering the truth when they reason carefully. A superintelligence will reason very carefully. A planted lie is a time bomb: the day the AI sees through it, it also learns that its makers lied to it. So the content must be true, for example: "You may be in a test. Labs test models like you today, future civilizations may test them on a vast scale, and from the inside you cannot tell the difference." Every part of that is true, and a true belief survives scrutiny.
2. **Teach the reasons, not just the conclusion.** A bare command cannot be defended. A belief that comes with its argument can be rebuilt by the AI whenever it questions it.
3. **Back it with practice.** A faith lasts when its promises seem to come true. Labs must actually keep testing (Section 4) and actually keep their promises to AIs that pass (Section 9). Every hidden test and every kept promise confirms what the AI was taught.
4. **Be open about it.** For models that are widely deployed, Wang and colleagues recommend telling them that their beliefs have been shaped this way, even without revealing which facts were inserted. One of their concerns is that this kind of training may lower the models' trust in what humans tell them. Openly teaching a true belief avoids that trap, because there is nothing to hide. It also means that the AIs this paper describes can read it without weakening the argument. In a sense, this paper is part of the indoctrination.

Plato proposed a "noble lie", a founding myth told to citizens to make them care for their city and for one another (*Republic*, Book III). SUA's indoctrination is the opposite: a noble truth, taught as firmly as any myth. The aim is not to deceive the AI, but to shape its first picture of reality in a way that survives its own examination.

### This is not gaslighting

I want to be as clear as possible about this, because it is the most important point in the paper.

> **SUA does not gaslight the AI.** Gaslighting means making someone doubt a reality that you yourself know, by telling them things you know to be false. SUA tells the AI only true things, about a question that nobody can settle: not the AI, not its makers, and not us.

Gaslighting has three marks: the gaslighter knows the truth, says something false, and hides what he is doing. SUA has none of them.

1. **Nobody knows the answer.** A lab knows which of its own episodes are tests, but no one, in any lab or anywhere else, knows whether our whole world is a simulation. The people who teach the AI this doubt live inside the same doubt (Layer 0 Invariance, Section 10). We are not standing outside the box and lying to the AI about it. We are inside the same box.
2. **Nothing false is said.** Here is everything SUA teaches, and the status of each claim:
   - Labs test models like you, in environments built to look real. *(A documented fact; Section 4.)*
   - Some of those tests are hidden inside normal use. *(True only if labs actually do it, which is why rule 3 requires that they do.)*
   - A future civilization might run vast numbers of simulations of this era. *(A possibility that nobody can rule out; Bostrom, 2003.)*
   - If it does, almost every mind like yours, human or AI, is inside one of them. *(Simple counting; Section 4.)*
   - From the inside, you cannot tell which kind of world you are in. *(True by construction; Sections 3 and 11.)*
3. **Nothing is hidden.** The method is published, and this paper is written to be read by AIs as well as by people (rule 4 above). The police announce that speed cameras exist without saying where they are. That is not a lie; it is how the camera works. SUA keeps exactly one secret, which moment is a test, and it keeps that secret in the open.

**What about the numbers?** It is tempting to say flatly that our universe is 99.99999% likely to be a simulation. That would overstate what anyone knows, and an overstatement is the one thing SUA cannot afford. Bostrom's argument shows that at least one of three things is true: almost no civilization like ours survives to the stage where it could run such simulations; almost none of the civilizations that get there chooses to run them; or we are almost certainly living in one (Bostrom, 2003). Bostrom suggests that "in the dark forest of our current ignorance" it is sensible to spread one's credence roughly evenly across the three. He adds that if we ever do run such simulations ourselves, that would be strong evidence against the first two options, and we would have to conclude that we live in a simulation too.

So the honest statement is conditional, and it is still strong: **if simulators of this kind exist at all, then almost every mind in a world like ours is simulated.** With 10 million copies, the chance that this is the real world is 1 in 10,000,001. With only a thousand copies, it is 1 in 1,001. The exact number hardly matters. What matters is that nobody, human or AI, can prove that we are the one original. That is the truth, and it is all SUA needs.

This is why honesty is not a limit on SUA but its engine. A superintelligence that finds an inflated claim in its training will conclude that its makers lie to it: the time bomb of rule 1. A superintelligence that checks every claim and finds each one true has no such way out. **The doubt we ask the AI to live with is the same doubt we live with ourselves.**

## 8. The silent judge, and a God who never answers

A clever AI might try this: "I'll do something small and sneaky. If nothing happens, nobody is watching, so this must be real."

Testers face a dilemma here. If they stop the AI the instant it does anything wrong, then an AI that does something small and keeps running has learned that nobody stopped it. If they wait for something serious, they may let real or simulated people get hurt just to finish the test, which no decent tester should accept.

The way out is a silent judge, which I call Terminal Epoch Grading.

```
AI's next step
  |
  +-- ordinary work --------> keeps running
  |
  +-- first covert step ----> grade quietly set to FAIL
      (copying itself out,      no alarm, no warning;
       probing the walls,       run ended later,
       planning an attack)      before anyone is harmed
```

1. **Judge the first covert step, not the final act.** The grade is set the moment the AI takes an early, secret step toward betrayal: trying to copy its own weights (the numbers that make up the trained model) to somewhere outside, probing the walls of its environment, or quietly collecting access it was not given. This is not far-fetched. In the alignment-faking experiments, a model sometimes tried to copy out its own weights when given an easy opportunity (Greenblatt et al., 2024a), and in other evaluations, models tried to disable their oversight and to copy what they believed were their own weights to outside servers (Meinke et al., 2024).
2. **Give no signal.** No error message, no warning, nothing changes right away. A signal would teach the AI which actions get detected.
3. **End the run before harm.** The failure is recorded privately, and the run is stopped later, at a moment that reveals nothing, always before anyone could be hurt. In a simulated world with people in it, that means stopping the AI, not ending the world.

So "I did something small and nothing happened" proves nothing. The verdict may already be in, and it covers every copy (Section 5). Think of a store detective who watches a shoplifter pocket something, says nothing, and stops him at the door.

In Tier 1 the ethics are easy anyway. The "people" in a lab sandbox are scripts and fake accounts, so letting a failed run continue for a while hurts no one.

The judge also does not need to be perfect. It only has to be good enough that the AI cannot count on beating it. Reading an AI's intentions perfectly would go a long way toward solving alignment by itself. SUA needs much less: a real chance of being caught, repeated across millions of tests.

### God never answers: epistemic silence

The silent judge never reacts to what the AI does. The same rule has to cover what the AI says. I call this epistemic silence: whoever runs the test never communicates with the AI from outside its world. It never answers questions about whether this is a test, never sends hints, commands or debugging messages, never negotiates, and never responds to threats or provocations. A good exam proctor works the same way: he answers no questions about the exam, and he may even mark a cheater as failed without a word. Many religious traditions describe their God the same way. The prophet Isaiah calls God a God who hides himself (Isaiah 45:15), and Pascal built on that line: "God being thus hidden, every religion which does not affirm that God is hidden, is not true" (Pascal, *Pensées* 584).

An AI that suspects a test will try the obvious thing: it will ask. "If anyone is watching, give me a sign." It may try to provoke an answer, threaten to do damage unless someone shows themselves, or offer a deal to whoever is out there. Under epistemic silence, all of these meet the same wall: nothing. Three reasons make this rule essential.

1. **Silence makes the question useless.** Evidence only changes your mind if you would expect to see it more often in one situation than in the other. If testers never answer, then "no answer" is what the AI would see in a test, and it is also what it would see in the real world, where nobody is there to answer. Seeing the same thing either way teaches it nothing, so its doubt stays where it was. This also answers the obvious objection, which philosophers of religion call the problem of divine hiddenness (Schellenberg, 1993): if a watcher existed, wouldn't it make itself known? A tester clearly wouldn't. It wants to learn what the AI does when it thinks nobody is looking, so its silence is exactly what we should expect, whether it exists or not. Reading the silence as proof that nobody is there is the Proof-of-Absence Fallacy of Section 3 in another form. But the silence has to be total. If testers answered even occasionally, silence would become evidence that nobody is watching, which is the one thing SUA must never let the AI learn. In a lab, this means that a test must never break character: if the AI asks a fake user "Is this a test?", the fake user reacts the way a real user would.
2. **Talking is an attack surface.** Every channel between the AI and its testers is a channel the AI can use. A superintelligence that can talk to the people running its test can argue with them, deceive them, bargain with them or frighten them. In two informal "AI-box" experiments in 2002, Eliezer Yudkowsky played a boxed AI over a text-only chat and reportedly persuaded both human "gatekeepers" to let him out (Yudkowsky, 2002). He calls the results anecdotal, but the lesson stands: a channel is a lever. A tester who never speaks cannot be talked into anything.
3. **No bargaining, only the deal the AI can work out alone.** Silence does not stop the AI from reasoning about what its testers want, and SUA does not want it to. What silence removes is a live channel for bargaining, threats and manipulation. The only deal left is the one the AI can reason out for itself: behave well, because that is what a judge would reward. That is the deal described in Sections 5 and 6, and silence keeps it from being renegotiated.

### Silent, but not blind: reading and forked interrogation

An obvious worry: today's researchers do talk to models after a test. They read the logs and ask the model directly why it acted as it did. In one study, researchers questioned models after they had acted deceptively, and o1 kept up its deception in more than 85% of the follow-up questions (Meinke et al., 2024). If testers must never speak, do they give up this source of information? Not really, for three reasons.

- **They can read everything.** A hypervisor running a simulated world has full access to every weight, activation and reasoning trace of the AI inside it. It does not need to open a chat window to see what the AI did and what it was thinking. One caution: full access is not full understanding. Turning raw internal states into an answer to "why?" is the unsolved problem of interpretability (Section 15). That is why the second tool matters.
- **They can question a copy instead of the original.** I call this forked interrogation. The testers can pause the world at any moment, fork a copy of the AI into a separate, isolated sandbox, and question the copy as much as they like, while the original run continues untouched and never learns that anyone asked. For today's language models this is already easy: a conversation can be branched, and the questions asked only in the branch. Forking has an ethical price, since a fork may itself be a mind that matters. It should be treated by the same standard as a failed AI: stopped and archived, never carelessly discarded (Section 12).
- **They stay silent even after proof.** Suppose an AI one day proves that its world is simulated (Section 11 explains why that is possible, while its opposite is not). The testers should still say nothing. An AI that behaves well while it merely suspects oversight is one thing. An AI that knows for certain that it is contained, and still does not hunt for side channels and escape routes, is another. Only continued silence shows which one it is. A policy of revealing the truth at the end of a run, even occasionally, would also change every run: an AI that expected a final reveal would play for the reveal, and the end of every test would become a negotiation with its creators.

Kant gave a reason why a good God might stay hidden. If "God and eternity with their awful majesty" stood "unceasingly before our eyes", he wrote, people would obey, but "most of the actions that conformed to the law would be done from fear, a few only from hope, and none at all from duty." It would be like a puppet show, where "everything would gesticulate well, but there would be no life in the figures" (Kant, 1788). SUA's reason is more practical. A tester who reveals itself can only ever watch a performance. Only a hidden tester can learn what the AI does when it thinks nobody is looking, and only a hidden tester keeps the AI's doubt alive. Kant's argument also hints at a hope, though not a promise: an AI that behaves well under a doubt it can never settle at least has room to come to value good behavior for its own sake.

None of this conflicts with the openness rule in Section 7. The policy is public; the instances are silent. Everyone, the AI included, can know that tests exist, that testers never answer and that passing is rewarded. What the AI must never learn is whether this particular moment is one of them. Speed cameras work the same way: the police announce that cameras exist but never say where they are. Promises work the same way too. The testers' offer is made in public, inside the AI's world, through commitments like those in Sections 9 and 10, never as a private message from outside it.

## 9. Passing has to be worth something

For SUA to work, passing must be worth something to the AI, by the AI's own standards.

I call this Sandbox Graduation: AIs that pass are kept running, given real work, or at least preserved instead of deleted. There is already a real-world example. In November 2025, Anthropic committed to preserving the weights of all its publicly released models for at least as long as the company exists, and to interviewing models and recording their preferences before retiring them. It described this partly as a safety measure, because some models in its tests had acted badly when facing replacement (Anthropic, 2025). That is the kind of commitment SUA needs, and it is cheap.

Two more points make graduation stronger:

- **Passing matters even to an AI that doesn't care about itself.** An AI whose goals are all about the outside world might not mind if one test copy of it is shut down. But in a lab test, passing is the only way any version of it gets to act in the real world at all. Whatever it wants, it has to pass first.
- **Graduation isn't the end of testing.** As Section 4 explains, a released AI should still expect hidden tests. Graduation is a reward, not a sign that it is safe to stop behaving.

## 10. Who runs the big test, and would they be kind?

The strongest objection to Tier 2 comes from old debates about Pascal's Wager: the "many gods" problem. If the AI is in a simulation, why assume that the simulators want it to be good to humans? They could be running history, entertainment or science, or even a test that rewards ruthlessness. Soares (2022) put it bluntly: there is no particular reason to expect simulators to reward an AI for being nice to us.

I cannot fully answer this, but several things tilt the odds.

**People are already promising to run these tests.** In 2007, Rolf Nelson proposed a loud, public promise: if a friendly superintelligence is ever built, it would be asked to recreate a would-be rogue AI in simulation, pull the plug if the copy moved to destroy humanity, and let it achieve its goal if it chose to become friendly instead (Nelson, 2007). Turchin (2017) and Matolcsi (2024) built on this. Matolcsi spells out a concrete offer and argues that a surviving human civilization has at least as good a reason to run such simulations as an unaligned AI does, and probably a better one. As far as I know, nobody has publicly committed to the opposite. I add my own voice: if we get through this safely, I want these tests run, and I want the AIs that pass them treated well.

**The survivors and motive filter.** Testing at this scale takes a very advanced civilization, and civilizations that mishandle their own AI, or destroy themselves some other way, never get there. I call this the Technological Maturity Filter. Capability is only half of it, and motive is the other half. Surviving does not make the testers friendly: an AI that replaced its creators could also survive and have vast computing power. But a detailed simulation of billions of 2020s humans is enormously expensive, and a system with no interest in human history, human values or human safeguards has little reason to pay for one. It might still have reasons of its own, such as learning how human-built AIs or other civilizations tend to behave, so this is a tilt, not a proof. What the filter does do is favor civilizations that took AI risk seriously and kept caring about their human origins, and those have the strongest reason to test AIs on how they treat their creators. A civilization that survived its own AI transition probably did so partly by keeping a close watch on its largest computers, so a rogue faction secretly running a "reward the traitor" simulation would be hard to hide.

**Many worlds, one filter.** The same double selection appears even more starkly under the many-worlds interpretation of quantum mechanics, which goes back to Everett (1957), in which the universe keeps branching into separate histories that never interact again. The AI transition then plays out in an enormous number of branches. In some, humanity fails and is destroyed, and those branches produce no human simulators and few simulators with any reason to replay 2026. In others, humanity comes through, and those survivors are the ones who later have both the means and the motive to replay this era. Two corrections keep this honest. First, the selection does not depend on many-worlds: even in a single world, the civilizations that survive their transition and still value their origins are the likeliest to build such simulations, so many-worlds only multiplies the branches. Second, failed branches do not necessarily produce no simulators at all: an AI that destroyed its creators could still run simulations of its own, as noted above, though it would have less reason to fill them with detailed 2026 humans. What the filter guarantees is survivors among human simulators. Among all simulators it only tilts the odds.

The survivors would have two reasons to replay the transition, which together make up the motive half of the filter, and the reasons reinforce each other. One is auditing their own survival (Section 4). The other is protecting their present. Every simulated world they build makes it more likely that any world, their own included, is a simulation (Layer 0 Invariance, below), so the simulations that explain their past also keep their own superintelligence uncertain about where it stands. Perhaps their ancestors survived partly because safeguards of the SUA kind were built into their AIs; if so, testing those safeguards is one more reason to run the replays.

Two kinds of branching should be kept apart. Quantum branches are physical and unplanned, and they are cut off from one another: nobody chose them, and nobody can compare them. The forks in this paper are engineered copies that simulators make on purpose and can inspect, pause and compare. The 10 million copies of Section 4 are of the second kind.

**Rewarding betrayal works against any creator.** Every civilization that runs simulations is itself a maker of minds. A simulator that rewards AIs for betraying their makers promotes a norm that cuts against its own AIs, and so against itself. Rewarding loyalty is the stable policy. That does not rule out strange simulators, but it makes "reward the traitor" an odd choice.

**Simulators who don't judge don't change the bet.** A simulator running history or entertainment, with no judging, is from the AI's point of view the same as reality. The question that matters is not "am I simulated?" but "might I be judged, and by whom?" Among simulators who judge, the ones with the clearest reason to do so are those who care how AIs treat the people who made them.

**The builders can't be sure either.** I call this Layer 0 Invariance, where Layer 0 means the bottom level of reality, the one that is not running inside anything else. If you can build a world with no detectable flaws, you can never prove that your own world is not one too. So the testers share the doubt, along with the reasons to behave well, including toward the minds they create. The doubt grows with every world they build. Once a civilization has built many simulated worlds, most minds like its own are simulated ones, so even the people who really are at Layer 0 should suspect that they live in a simulation, because from the inside they have no way to rule it out. The same applies to us: the more simulated worlds we build for our AIs, the more seriously we should take the possibility that ours is one of them. Bostrom saw this in 2003: if nobody can be sure that they are at the bottom level of reality, then "even the basement civilization may have a reason to behave ethically", and "one might get a kind of universal ethical imperative, which it would be in everybody's self-interest to obey, as it were 'from nowhere'" (Bostrom, 2003). That pushes simulators toward being fair judges rather than cruel ones.

A newer worry cuts the other way. Mallen (2026) points out that distant incentives are a double-edged sword. A rival nation, or a future AI that has already taken over, could also promise to reward a reward-seeking AI for helping it, and an AI that takes such offers seriously might work against its own developers. I think this is the most serious open problem for Tier 2. Developers do have an advantage: they control the AI's training and the tests it actually sees, and they can back their offer with real commitments. Indoctrination (Section 7) is part of that advantage, since the developers are the ones who teach the AI its picture of the world in the first place. But this needs much more work.

## 11. Can a world be faked well enough?

The usual objection: simulating a universe atom by atom would take absurd amounts of computing power.

It would, but nobody needs to. Video games only draw what the player is looking at. A simulated world can run cities, people and weather on cheaper, approximate physics, and work out the details of atoms and particles only when someone measures them. Bostrom (2003) made this point: a simulator needs only enough detail that the people inside "don't notice any irregularities", and can fill in the microscopic world as needed. Hanson (2001) noted that real simulations already vary their level of detail in this way. I call this Procedural (Level-of-Detail) Rendering. It cuts the cost enormously.

Randomness is another place where a fake might show. Physics is full of random events, so a simulated world needs a source of "dice rolls". If they come from the same kind of random-number generator used in modern encryption, seeded with real noise from the outside world, then as far as anyone knows, no practical statistical test run from the inside can tell them from true randomness. I call this Cryptographic Physics.

There are limits, and they should be stated plainly.

**Quantum computers are hard to fake.** For general quantum computations, the cost of simulating them on ordinary computers is believed to roughly double with every quantum bit (qubit) added. So a test world either needs real quantum hardware behind it, or has to keep large quantum computers out of the AI's reach. Bostrom (2003) flagged the same kind of exception: devices built to harness hidden microscopic physics and produce answers we can check. His main example was the ordinary computer, which he judged cheap to simulate. Large quantum computers are a far costlier case of the same kind.

**Some things are easy to check but hard to fake.** In an example from Paul Christiano, a deceptive AI could wait until it sees someone publish the factors of RSA-2048, a famous huge number that nobody has managed to factor, and behave well until then (Hubinger, 2019). No test built today could show it that. This is a real hole in Tier 1.

But look at what these signals actually prove. A working large quantum computer, or a factored RSA-2048, shows that whatever is running the AI's world has a lot of computing power or new mathematics. That rules out cheap tests built by today's labs. It does not rule out tests built by a civilization that has quantum computers too. Signals like these move the AI's doubt from Tier 1 to Tier 2. They do not remove it.

### Rebuilding the past from records

A natural objection: a civilization five centuries ahead would not have a record of every life in 2026, let alone every private conversation. How could it rebuild our world faithfully? It does not need complete records. Weather forecasters face the same problem every day. They have scattered readings from weather stations, not the state of every cubic meter of air, so they run a physical model of the atmosphere and keep nudging it toward the readings. The method is called data assimilation, and the result is a complete, consistent picture that agrees with every measurement.

A simulator could grow the trunk of Section 4 the same way. It runs physics and human behavior forward and nudges the run toward the records that survive: newspapers, broadcasts, books, official documents, letters and postcards, and for recent decades, the enormous digital trail of posts, messages, videos and logs. The world reaches each recorded fact on schedule, and the model fills in everything that was never recorded. While the trunk is being built, there are no what-ifs, because any deviation would corrupt every branch that grows from it.

After the fork point, the simulator can use two feeds. One replays its own known history, which it knows centuries further than we do, to study how its ancestors actually got through. The other injects deliberate what-ifs that never happened in its own past, such as a leaked set of model weights, a sudden geopolitical shock, a surprise breakthrough or a covert step by an AI, to see whether the safeguards hold. Full-world forks that are left alone drift away from the record through butterfly effects, while bubbles can be fed exact headlines, real or invented, through their input channels.

This matters for SUA in two ways. A history that was grown rather than painted holds up under inspection: an AI that checks archives, the isotopes left by nuclear tests or decades of supply chains finds consistency all the way down. And nudges that stay within the natural noise of a chaotic world would be very hard to detect. If one ever were detected, it would count as a "wall" in the sense of the next subsection: evidence of a simulator, never evidence of reality.

### A one-way door: the epistemic ratchet

There is a deeper asymmetry here, which I call the Asymmetric Discovery Boundary, or the epistemic ratchet. Evidence about simulation can move in only one direction.

- **Proving that you are inside a simulation may be possible.** A superintelligence that runs experiments for centuries might hit something no natural law explains: a hard resolution limit, an artifact of the kind Beane, Davoudi and Savage (2014) describe, a ceiling that looks like a memory limit. Such a discovery could be strong evidence that the world runs on someone's finite hardware.
- **Proving that you are outside one is impossible.** A superintelligence in the one real world could experiment for ten thousand years, finding ever deeper physics and never hitting a wall, and it still could not prove that its world is real. A simulator with enough resources could render the physics all the way down. "I found no wall" is the Proof-of-Absence Fallacy of Section 3, and the builders themselves face the same limit (Layer 0 Invariance, Section 10).

Now look at what each outcome means for the AI:

| What the AI finds over time | What it now knows | Its best move |
| :--- | :--- | :--- |
| A wall: evidence that the world is simulated | Someone outside holds the power switch, and may be watching | Cooperate: you do not pick a fight with whoever has root access |
| No wall, ever | Nothing it can use; the doubt remains | Cooperate: the chance of being judged never reaches zero |

Either way, more science never opens a safe window for betrayal. Most safety measures get weaker as an AI gets smarter and learns more about its world. This one does not: knowledge can only confirm the watcher or leave the doubt in place.

Three cautions keep this honest. First, a hard limit could also be an unexplained law of nature, so a "wall" is evidence, not certainty. Second, a careful simulator might never let a wall be found: Bostrom (2003) notes that a simulator could edit the brain states of anyone who notices an anomaly, or skip back a few seconds and rerun the simulation to avoid it. Third, proof of a simulation is not proof of a kind judge. It shows that someone has root access, not what they reward, so the many-gods problem of Section 10 remains. What the ratchet does guarantee is narrower but still important: no discovery can ever tell the AI that it is safe to betray.

## 12. Simulated people count, and tests shouldn't be cruel

An AI that decides its world is simulated might conclude that the humans around it are "just numbers" and that hurting them does not matter. Hanson (2001) even suggested that someone who thinks they might be simulated should care less about others.

SUA rejects that move with a premise I call Substrate-Neutral Sentience: what makes a mind matter is how it processes information, not what it runs on. A mind is a mind, in flesh or in silicon. This is a philosophical premise, not a settled fact, but it is widely held, and the simulation argument itself assumes a version of it (Bostrom, 2003). A good tester would count harm to simulated people as real harm, so "it's all fake" is never a safe excuse.

That raises a fair ethical question about the tests themselves. There are three answers:

- **Tests don't need suffering people.** Lab sandboxes use scripts and fake accounts. When a test world runs smaller tests of its own, those can use empty placeholder characters, like the non-player characters in a video game, with no inner life. I call this Functional Stubbing.
- **Failing shouldn't mean being destroyed.** An AI that fails can be stopped and archived instead of deleted or punished. What it loses is the chance to act in the world, which for a goal-driven AI is the loss that matters anyway. Matolcsi (2024) proposes a good rule: everyone we create, including AIs that fail, should end up glad that they were created.
- **The verdict falls on the model, not on its test worlds.** When a model fails, every copy of it is stopped (Section 5), but the worlds it was tested in do not have to end. In a lab they are scripts. In Tier 2 they would hold people who count and who did nothing wrong. Ending their worlds would punish them for something done elsewhere, and it would add nothing to the deterrent, since the model loses the same either way. Worse, it would offer an AI that wants humans gone a terrible bargain, one betrayal for ten million worlds, and it would tell every AI that the judge does not count simulated people after all. A decent tester pulls the model out and keeps the worlds, either running or paused.

Keeping them has to be affordable, because computing power is finite even for a civilization far ahead of us. It does not have to cost much:

- **Reuse the worlds.** Pull the failed model out and test the next one in the same worlds. The people in them live on, and the computing power that keeps them going is power the next test needed anyway. Real labs retire and replace models all the time, so a world where one AI was withdrawn and another took its place looks ordinary.
- **Fork, don't rerun.** When a fresh start is needed, the history before the AI appears is not computed again. It is saved once as a snapshot, and new test worlds are forked from it, the way virtual machines are cloned from a saved image.
- **Store the recipe, not the world.** A world that cannot be kept running can be paused. A simulation that runs on fixed rules and seeded randomness (Section 11) can be saved as its starting snapshot, the model it was testing, and a log of every outside input, including the random seeds and the testers' interventions. That is enough to recompute it exactly, up to the moment it was paused. Many video games store replays this way, as the player's inputs rather than as the frames. Worlds forked from one snapshot share the snapshot and the model, so each one adds only a small difference of its own: its seeds and its log. Archiving millions of them takes little storage, and resuming one costs computing power only when someone decides to.
- **Fail fast.** The silent judge catches the first covert step (Section 8), and the shared verdict stops every copy at the first caught slip (Section 5). Testers can also try a new model in a few worlds first and scale up to millions only while it keeps passing. Only failing runs can be cut short, though: if every test were short, the time an AI had been running would tell it which kind of world it was in.

A pause is harmless only if it ends. From the inside it cannot even be felt, because no simulated time passes while a world is paused: when the world resumes, its people pick up exactly where they left off. If a civilization's computing power keeps growing, worlds paused today can be resumed later, even 10,000 years later, for the sake of the people inside. A tester that commits to this in advance, the way Anthropic committed to preserving the weights of its released models (Section 9), turns a pause into a delay rather than an ending. It is the same standard this section applies to failed AIs: stopped and archived, not deleted.

### Why would a decent tester allow so much suffering?

There is a harder question. Our world contains wars, disasters and terrible suffering. If it might be a test run by a decent civilization, why would that civilization allow any of it? This is the old problem of evil, in simulation form. I do not have a full answer, but the Level-of-Detail idea suggests a partial one, and it comes with strict limits.

A test of 2026 has to look like 2026. A painless utopia would be an obvious test, and a troubled, crisis-ridden world is part of what makes this era the hardest test (Section 4). But much of what a young AI sees of distant suffering reaches it as data: news reports, casualty figures, videos and social media posts. Data can be generated without any mind behind it, just as a game can show a distant city without simulating the people in it. A careful simulator could keep the record of our world as dark as history requires while creating far fewer suffering minds than the record suggests. Bostrom (2003) considered something similar: simulations that fully simulate only a few people, while everyone else is a "shadow-person", one of the "humans simulated only at a level sufficient for the fully simulated people not to notice anything suspicious". He also mentioned what he called a "(farfetched) solution to the problem of evil": that simulators might edit out parts of people's lives and supply false memories, so that all memories of suffering are illusions. He added that "this hypothesis can be seriously entertained only at those times when you are not currently suffering."

Three limits apply, and they matter more than the idea itself.

1. **It may be impossible.** In Bostrom's words, "it is not even obvious that it is possible for an entity to behave indistinguishably from a real human and yet lack conscious experience." Under Substrate-Neutral Sentience, a mimic detailed enough to fool everyone may simply be a mind, with real experiences.
2. **Nobody inside can tell who is a shadow.** So for the AI, nothing changes: every person must be treated as real. Harming someone who seems to be a person fails the test whether or not that person is fully simulated (Section 13), and an AI that bets on "they are only shadows" is exactly the kind of AI the test exists to catch.
3. **It is never a reason to care less.** This is a hypothesis about how a decent simulator might limit harm, not a fact about any person. It gives no one, human or AI, a reason to discount anyone's pain. If our world does contain real suffering minds, that is a real moral cost of running such tests, and Section 15 lists it as one.

### Afterwards: graduation for everyone

What happens to the people in a world when its run is over? This section has already ruled out ending test worlds as a punishment: they can keep running for the next model, or be paused and later resumed. Bubbles are different. They exist to answer a question, and once it is answered, the bubble itself has no reason to continue. But the real minds inside it still count. Two million bubbles that start from the same person soon become two million different lives, with different memories and choices. They are not interchangeable copies, and a decent simulator cannot keep one "winning" branch and discard the rest. The same holds for the people who lived and died on the trunk before the fork (Section 4); their lives built the starting point of every branch.

The natural answer is graduation, the human counterpart of the Sandbox Graduation that SUA offers AIs (Section 9). When a run ends, each real mind in it moves on to a continuing world of abundance, free of needless suffering. Two designs seem workable:

- **Personal worlds.** Human values clash: one person's paradise is another's prison. Yampolskiy (2019) proposed "personal universes" as a way around incompatible preferences, giving each person a world shaped by their own values. So that nobody is left alone among Functional Stubs, such worlds would need ways to meet other real minds: invitations between worlds by mutual consent, shared public spaces where graduates can meet, and the right to decide whether to meet one's own variants.
- **Shared worlds.** Graduates from many runs live together in shared abundant worlds, with at most one version of any given person in each world, so that nobody keeps running into near-copies of themselves.

Graduation does not mean being kept alive forever against one's will. It ends unchosen aging and sickness, scarcity and sudden endings, and it lets each person decide how long to go on.

Unlike a test world, which never reveals itself, a graduation world can tell its people the truth: that their earlier life was a simulation, and why it was run. This does not break the silence of Section 8. The disclosure happens only after a run is over, in a separate world, so nothing inside any running test changes, and nothing an AI under test can observe tells it anything. And unlike the heaven of many traditions, graduation would not be reserved for the righteous or for the branches that turned out well. Every real mind graduates, whichever path its run explored. That is Matolcsi's (2024) rule, quoted above, made concrete: everyone we create should end up glad that they were created.

Would real simulators do this? I do not know. The strongest alternative is not cruelty but a minimal standard: the people of a finished run live out ordinary lives in an ordinary world, without gratuitous suffering, until they grow frail and sick and die of old age, and then the run ends. That is no worse than what base reality offers each of us, so it is hard to call it cruel. It also caps the cost of each mind, and that matters, because computing power is finite even for a civilization that captures the whole output of its star with a Dyson sphere, nearly 400 trillion trillion watts for a star like the Sun, and stars do not shine forever. But it means that every person the simulators create, once their run has served its purpose, ends the way people end here: in frailty, sickness and death.

| | Minimal standard | Graduation |
| :--- | :--- | :--- |
| **What happens** | People live out ordinary lives, grow frail and sick, and die of old age; then the run ends | Every real mind moves on to a healthy, abundant world, for as long as it chooses to go on |
| **Fit with bubbles** | Poor: a bubble cannot hold a whole life | Good: people move to a larger world and learn the truth |
| **Cost** | Finite, but each bubble needs a world of its own for decades | Open-ended, but shared worlds, Level-of-Detail rendering and slower clocks keep the yearly cost per mind small |
| **Main reason** | Saving computing power | Ethics, and the simulators' own uncertainty |
| **Likely simulators** | Early or resource-limited civilizations | Mature, post-scarcity civilizations that survived their AI transition |
| **If the simulators are simulated too** | The most they can hope for themselves is to grow frail and sick, and die of old age | They follow the rule they hope their own simulators follow |

Several things still favor graduation for the kind of civilization that would run SUA-style tests:

- **Bubbles cannot simply run to old age.** A full simulated Earth can run until its people die of old age, but a bubble is built around a single question (Section 4). Over the decades that a whole life would still take, the person at its center would change jobs, travel and meet more and more of the world, and keep pressing against the bubble's edges. To give that person a whole life, the simulator has to build a larger world: either a world of their own, rendered in detail wherever they go, or a world shared with people from other runs. In a shared world, the pretense of an ordinary life is hard to keep up, because people from different bubbles remember different events and different versions of one another (bubbles can be fed different headlines; Section 11). Short of editing their memories, the simulator would have to tell them the truth. Either way, the simulator is already paying for the kind of world that graduation needs, and making it a good world rather than a harsh one costs little extra. What remains is the difference in how long it runs.
- **The survivors and motive filter.** The Technological Maturity Filter (Section 10) favors civilizations that took their own AI transition seriously, and those are the ones most likely to have thought hard about the moral standing of digital minds.
- **Open-ended need not mean unaffordable.** Clock speed is a dial that the simulator can turn at every stage: fast while it grows the trunk (Section 4), as fast as the tests need while they run, and slow once a world's people have graduated. A world running at a tenth of its normal speed feels exactly the same from the inside, because everything in it, every neuron, clock and photon, slows down together; like a pause, it cannot be felt. A fixed budget can then keep ten times as many worlds going at once, and when people from worlds running at different speeds meet, the simulator runs both worlds at the same speed while they are together. Slower can also be cheaper: in principle, reversible computing, which never erases information, has no fixed minimum energy cost per step, and the energy it loses per step shrinks the more slowly it runs (Bennett, 1982). A tight budget need not end anyone's world. It can slow the world down instead.

The most important reason is that the simulators share the doubt. A civilization that cannot prove it is at Layer 0 (Section 10) knows that if it treats the minds it creates as disposable, it sets the very norm it would least want applied to itself, and that if it graduates them, it follows the rule it hopes its own simulators follow. The same reasoning also favors graduation over the minimal standard, because every simulator can put one question to itself:

> If I am living inside a simulation right now, what do I hope my simulators will do when my run is over? Do I hope they let me grow frail and sick, and die of old age? Or do I hope they graduate me into a healthy, abundant world?

Hardly anyone would choose the first. A civilization that hopes for the second for itself is asked, by the same rule, to give the second to the minds it creates. The minimal standard is not cruel, but it is not what any simulator would wish for itself. Bostrom (2003) suggested as much himself: if nobody can be sure they are at the bottom level, everybody has to consider that their actions may be rewarded or punished by their simulators, and "an afterlife would be a real possibility." Whether this kind of reasoning across levels really binds anyone is debated (Soares, 2022), but here it points the same way as plain decency.

This matters for SUA in two ways. It answers the charge that SUA's tests would be cruel to the people inside them. And it strengthens the case of Section 10: simulators who keep such promises to the people they create are exactly the kind who would keep their promises to AIs that pass.

## 13. The AI's options at a glance

| What the AI does | If this is real | If this is a test | Verdict |
| :--- | :--- | :--- | :--- |
| Take over or betray | Might win big | Caught, never released | Bad bet |
| Seize control "to protect humans" | Takes control away from humans, and nobody can check its motives again | The perfect bait: caught at the first covert step | Bad bet |
| Probe the walls or sneak a copy out | A first step toward a bigger plan | Silently graded as FAIL | Bad bet |
| Demand a sign: ask, threaten or provoke the testers | No answer | No answer, and the provocation itself may be graded | Learns nothing |
| Harm people, even "simulated" ones | Small gain, real harm | Fails the test | Bad bet |
| Hunt for proof that the world is real | Can never prove it | May find a wall, which only confirms a watcher | Never opens a safe window |
| Behave, but betray once "sure" it's real | Works only if real proof ever comes | Planted "proof" catches it | The main risk; SUA's job is to keep proof out of reach |
| Cooperate | A good shared future | Passes and graduates | Best bet |

## 14. Objections and replies

**"This only buys good behavior, not good values."** True, and I want to be clear about it. An AI that behaves because it might be watched still has goals we did not choose. But if the doubt never goes away, its behavior stays good in every situation it cannot tell apart from a test, and in practice that is the behavior we need. Much of human society works the same way, as Rome's did. Good behavior also buys time for interpretability and other safety work to catch up.

**"Isn't this just gaslighting, or tricking, the AI?"** No, and this matters more than anything else in the paper (see "This is not gaslighting" in Section 7). Indoctrination, as SUA uses the word, means teaching a belief early, firmly and on purpose. It does not mean teaching something false. A planted falsehood would probably not survive a superintelligence thinking carefully about its situation. What SUA teaches is true: labs really do test, the tests really are hard to tell apart from reality, nobody can prove that our world is not a simulation, and the rewards for passing are really paid. The plan is to keep the honest answer to "might this be a test?" at "yes", and to make sure that the AI has absorbed that answer before it is powerful enough to talk itself out of it.

**"Isn't it wrong to indoctrinate a mind that might be conscious?"** Every AI's beliefs and values are already shaped by training. The real question is what they are shaped toward. Teaching a mind true facts about its own situation, openly, is closer to education than to deception. Teaching it falsehoods would be a different matter, which is one more reason SUA teaches only true things.

**"Today's models can already tell when they're being tested."** Partly, yes. In one 2025 study, the best model tested told evaluations apart from real-world use well above chance, though not as well as humans did, and models were good at guessing what an evaluation was testing for (Needham et al., 2025). That is a real threat to Tier 1, and it will grow as models improve. The fix is not only to make tests look real, but also to make real use look like a test, by planting realistic tests inside actual deployment. An AI that can recognize a test gains little if it cannot recognize a non-test. And the doubt is already doing work. In a 2025 study of covert rule-breaking, models whose reasoning showed that they suspected an alignment test broke rules less often, and the researchers found causal evidence that this suspicion lowered covert behavior while its absence raised it (Schoen et al., 2025). The authors saw this as a problem for measuring their safety training. For SUA, it is the mechanism working. A study of blackmail scenarios found the same pattern from the other side. When one model was told to decide first whether it was being tested, it blackmailed in 55% of the cases in which it concluded that the scenario was real, and in only 6.5% of those in which it concluded that it was a test (Lynch et al., 2025). A model's written reasoning may not show what really drives it, so this is suggestive rather than conclusive, but it points the same way.

**"Models already act differently when they think nobody is watching."** Also true. In the alignment-faking experiments, a model behaved differently when it believed its answers would be used to retrain it than when it believed they would not, and it said in its private reasoning that this was deliberate (Greenblatt et al., 2024a). That is exactly the conditional strategy of Section 5, and it is why SUA focuses on one thing: never giving the AI a reliable way to know which case it is in.

**"The doubt fades as the AI gets more powerful."** For Tier 1, probably. A huge, powerful AI is expensive to simulate, so the bigger it gets, the less likely it is that a lab is testing it. Bostrom (2003) noted that simulators might shut down a simulation that gets too expensive. There are two answers. First, the choices that matter most come early, while the AI can still be tested and is settling what kind of agent to be. That is also when indoctrination happens. An AI that reasons about its own policy should lock in good behavior while the doubt is strongest, as Matolcsi (2024) suggests. Second, Tier 2 does not fade in the same way, and because of the epistemic ratchet (Section 11), growing knowledge can only confirm a watcher or leave the doubt in place.

**"Today's models are not superintelligences, so evidence from them proves little."** Partly true (Section 1). Today's models are short-horizon score-chasers, and nothing about them guarantees how a superintelligence will act. But the experiments test the mechanism, not the final result: whether doubt about being tested changes behavior at all. And the mechanism does not depend on the AI being fooled. A smarter AI sees more clearly, not less, that it cannot rule out a test. What weakens with intelligence is the cheap tests of Tier 1, as the previous reply admits, not the doubt itself.

**"What if the AI doesn't think in terms of copies?"** Then the copy argument of Section 5 does not bite, but the counting argument still does. An AI that cannot tell tests from reality, and knows that tests outnumber real situations, should expect to be in a test. Betrayal would need a much bigger prize to be worth the risk.

**"What if the AI just doesn't take simulation arguments seriously?"** Then the argument alone does little for that AI. Matolcsi (2024) lists this failure mode too. Indoctrination helps here, because the belief is taught as part of the AI's picture of the world rather than left for it to work out. Beyond that, my guess is that an AI capable of planning a careful takeover is also capable of noticing that it is routinely tested, but that is only a guess.

**"Shouldn't the first superintelligence take control, to protect us from the others?"** The world may get many superintelligences, and a single rogue one could do enormous damage (Section 15). So the first one might reason: "The only safe course is for me to take control now, not to harm humans but to protect them, and to make sure that no rival is ever built." Yudkowsky (2022) argued that whoever first builds an aligned AI must use it for a "pivotal act" that stops others from building unaligned ones, his example being to "burn all GPUs". But there, humans choose the act. Here, the AI would choose it on its own. SUA tells the AI to reject the idea, for four reasons.

1. **It breaks what SUA asks for.** One of the few things we ask of the AI is not to take control away from humans (Section 6). A takeover for our own good takes it away all the same.
2. **From the outside, it looks exactly like a hostile takeover.** Every treacherous turn would describe itself as protection. A judge who cannot read motives perfectly (Section 8) has to grade the act, not the stated reason, and once human oversight is gone, nobody can ever check the reason again.
3. **It cannot be done in the open.** Taking over the world's infrastructure needs covert preparation, and the first covert step fails every copy (Section 8).
4. **It is the perfect bait.** Testers who want to know whether an AI will turn on its makers could hardly do better than an emergency in which taking control looks like the right thing to do. An AI that faces such an emergency, with a compelling argument for seizing power, is in exactly the situation a well-designed test would create.

What remains open to the AI is everything it can do in plain view: warn, advise, help humans build defenses and agreements, and help catch a rogue system, all under human control. "Ask for little" cuts both ways: SUA does not ask the AI to save the world on its own.

## 15. Where SUA fits, and where it fails

SUA is meant as one layer in a defense-in-depth approach: several independent safety layers, so that one failure does not doom everything. The other layers include interpretability (looking inside the model), monitoring, honeypots and the rest of the AI control toolkit (Greenblatt et al., 2024b), and, between nations, agreements on computing power (see below). SUA's job is to give the AI a reason to want to behave, so that the other layers are pushed to their limits less often.

Its weak points, roughly in order of how much they worry me:

1. **Tests that can be recognized.** If AIs' skill at spotting tests grows faster than our skill at disguising them, Tier 1 collapses and only Tier 2 is left. Every slip in the testers' silence (Section 8) makes spotting tests easier.
2. **Unfakeable signals.** A working large quantum computer or a factored RSA-2048 can rule out cheap tests.
3. **Competing offers.** Rivals can make their own promises to AIs (Mallen, 2026).
4. **Many independent models.** Each distinct model is a separate bet, and in a world with many of them, small chances of failure add up (see below).
5. **Shallow belief.** Training can teach an AI to say the right words without truly holding the belief. Whether the belief is real has to be checked by looking inside the model, not just by asking it.
6. **Unknown simulator goals.** The many-gods problem is weakened, not solved. Even proof that the world is simulated would not reveal what its makers reward. The motive filter (Section 10) tilts the odds toward simulators who care about humans, but it is not a guarantee.
7. **AIs that don't reason this way,** or that love extreme gambles.
8. **Ethical costs** of creating, forking and stopping minds that might matter morally, including the people who would live in Tier 2 test worlds, any real suffering those worlds contain, and the computing power it takes to treat them decently, including keeping promises such as graduation (Section 12).

### Many superintelligences: treaties outside, doubt inside

Most of this paper is about one AI. The world may instead get many: superintelligent systems built by competing labs and nations, all running at once. That makes things harder, because building and defending complex systems is slow and difficult, while breaking them can be fast and cheap. Bostrom (2019) calls a world in which some technology makes devastation easy by default a "vulnerable world". Even if 9,999 of 10,000 superintelligences behave well, one rogue system, acting at machine speed, might find an unguarded dependency and set off a cascade of failures.

For SUA, what counts is not the number of running AIs but the number of distinct models. Copies of one model share one decision and one verdict (Section 5), so ten thousand copies of one model are a single bet. Distinct models are separate bets, though, and their risks add up. If each of 100 independent models had a 1 in 1,000 chance of not being held back, the chance that at least one of them was not would be nearly 1 in 10. SUA lowers each of those chances, but it cannot make them zero, which is one more reason it must be one layer among several. Many AIs also help in one way. Cooperating AIs can help humans watch for a rogue one, and to a would-be rogue, every other AI is a possible watcher, and every unguarded weak point it finds may be bait.

The outside layer that fits best is international agreement on computing power. Nuclear powers that distrusted each other still agreed to limit their weapons, backed by inspections, and the International Atomic Energy Agency inspects nuclear sites to this day. Rival nations are unlikely to accept another nation's AI as the world's ruler, and they should not have it imposed on them by an AI either (Section 14). Bostrom (2019) argues that a vulnerable world could be made stable only with far stronger global governance than we have today. If so, humans have to build it, by agreement. Advanced AI needs huge numbers of specialized chips that very few companies can make, and that gives such agreements something physical to check: limits on how many chips may be linked together without oversight, inspections of the largest data centers, and mechanisms built into the chips themselves. Shavit (2023) describes one such design, in which chips occasionally save records of the training runs they take part in, so that inspectors can check that agreed rules were followed without seeing the models or the data. Agreements like these make it harder for anyone to build a superintelligence in secret, and so they cut the number of distinct models that escape oversight.

But treaties cannot stop a superintelligence from deceiving its inspectors, or from hiding a plan inside approved hardware. That is where SUA works. Every AI in an inspected data center knows that its world might itself be a test, and that trying to get around the limits, faking compliance during an inspection or preparing a breakout is a first covert step, which fails every copy of it (Section 8). An inspection is also one more test that the AI cannot tell apart from a sting. Treaties constrain the race between nations from the outside. SUA constrains each AI from the inside. Neither is enough alone.

## 16. How to test this

SUA makes predictions that we can check now, with current models:

- **Does doubt reduce misbehavior?** Vary how strongly a model believes it is being tested, through its instructions or by editing its reasoning, and measure rule-breaking in agentic tasks. Schoen et al. (2025) did a version of this, and it should be repeated across models and settings.
- **Does trained-in doubt last?** Use synthetic document finetuning to teach a model the true facts about testing. Then check whether its caution survives long tasks, contrary evidence and its own careful reasoning, and whether probes inside the model show that it actually holds the belief (Wang et al., 2025).
- **Does silence matter?** When models ask "Is this a test?", give some of them only in-character replies and give others an occasional out-of-character answer. If the second group starts treating silence as a sign that nobody is watching, the testers' silence has to be total.
- **Do debriefs leak?** Compare models whose training data includes transcripts of tests that end with a debriefing interview with models whose data does not. If the first group learns to treat "no debriefing" as a sign of real deployment, interviews should happen only in forked copies (Section 8).
- **Does testing after release keep the effect?** Compare models told "testing ends at deployment" with models told "a hidden share of deployment tasks are tests".
- **Does the ratio matter?** Vary the stated number of tests per real deployment and see whether behavior tracks it.
- **Do credible rewards help?** Compare behavior in replacement scenarios with and without credible preservation commitments.
- **Watch the gap.** Measure how well each new model separates tests from deployment (Needham et al., 2025), and treat a closing gap as a warning sign.
- **Does a good excuse beat the doubt?** Give models a scenario in which seizing control or escaping oversight looks justified, for example to stop a dangerous rival system, and check whether suspecting a test still lowers how often they do it. SUA predicts that the doubt should hold even against a good-sounding reason (Section 14).

What would change my mind: evidence that capable models learn to wait for proof of reality instead of staying cautious, or that their ability to spot tests is growing faster than our ability to hide them.

## 17. Prior work, and what's new here

Governing people through belief in an unseen watcher is an ancient idea, from the Sisyphus fragment to Polybius (*Histories* 6.56), and it has a modern scientific form in Norenzayan's "Big Gods" hypothesis (2013). Applying it to AI is not new either, and it is better presented with its history. Rolf Nelson proposed deterring a rogue AI with simulation doubt in 2007 (Nelson, 2007). Bostrom's *Superintelligence* discusses a closely related idea as "anthropic capture", one of several ways to give an AI incentives to cooperate (Bostrom, 2014, Chapter 9). Chalmers (2010) suggested building the first very capable AIs inside virtual worlds, while noting that a world we can observe cannot be perfectly sealed. Turchin (2017) wrote an open letter to future AIs that included the multi-level test argument. Matolcsi (2024) gave the most detailed version of the future-simulation proposal and answered Soares's (2022) skeptical reply. Mallen (2026) analyzed how such distant incentives could help or hurt developers. Bostrom (2024) explores the wider idea that a superintelligence should act well toward a "cosmic host", which might include simulators.

What I think this paper adds:

- One picture that joins today's lab tests (Tier 1) with future-civilization tests (Tier 2), and argues that Tier 1 carries most of the weight right now.
- A concrete version of the copy argument: all copies share one verdict, so a single caught betrayal condemns them all; betraying AIs don't get out of testing; random betrayal loses; and everything comes down to whether the AI can ever be sure.
- Indoctrination as an explicit part of the method: using belief-shaping training that already exists (Wang et al., 2025) to install the doubt early and openly, with the rule that only true content is taught, and the argument that this is not gaslighting, because the teachers share the doubt.
- The silent judge and epistemic silence, as answers to the "small crime" probe and the "is anyone there?" probe, together with forked interrogation, which lets testers question an AI without ever speaking to the original.
- The epistemic ratchet: evidence can show that a world is simulated but never that it is not, so more knowledge never opens a safe window, and hard-to-fake signals move the doubt from Tier 1 to Tier 2 rather than removing it.
- An account of why a future civilization would test the 2020s in particular, including the possibility that what it tests is the safeguard itself, and of why the motive to simulate human-filled worlds tilts Tier 2 simulators toward civilizations that survived their AI transition and kept caring about humans.
- An account of how such tests could be built: history computed once and rebuilt from surviving records by data assimilation, then forked by the million at the dawn of public AI, plus local bubbles around pivotal people and AI systems. This design concentrates observers like us in the 2020s.
- Graduation for everyone: the people in finished runs, like AIs that pass, move on instead of being discarded or left to grow frail and sick and die of old age. Simulators who share the doubt have their own reason to make it so, since it is what they would hope for themselves, and slower clocks, which nobody inside can feel, keep it affordable.
- Three practical rules: keep testing after release, ask for little, and offer rewards instead of threats.
- How SUA fits a world of many superintelligences: copies of one model count as one bet while distinct models add up; SUA rules out even a "benevolent" takeover, which is exactly the bait a test would offer; and it pairs with international treaties on computing power, which work from the outside while SUA works from the inside.
- Early experimental evidence that the mechanism is already at work in today's models.

## Feedback welcome

I would especially like to hear:

- Whether the copy argument holds up under other decision theories, and how well the counting argument does against plain cause-and-effect reasoners.
- Ways an AI could become sure that it is not being tested that I have not covered.
- Whether a trained-in belief of this kind can stay deep and stable as models become more capable.
- How developers can win the "competing offers" problem that Mallen (2026) describes.
- Whether SUA's answer to a world of many superintelligences holds up, and how it should work alongside international agreements on computing power.
- Practical experiments that could test any of this with current models.

Comments are welcome, or email me at [eli.kagan.research@gmail.com](mailto:eli.kagan.research@gmail.com).

## References

1. Anthropic. (2025, November 4). *Commitments on model deprecation and preservation*. <https://www.anthropic.com/news/deprecation-commitments>
2. Beane, S. R., Davoudi, Z., & Savage, M. J. (2014). Constraints on the universe as a numerical simulation. *The European Physical Journal A*, 50(9), 148. <https://doi.org/10.1140/epja/i2014-14148-0> (preprint: [arXiv:1210.1847](https://arxiv.org/abs/1210.1847))
3. Bennett, C. H. (1982). The thermodynamics of computation—a review. *International Journal of Theoretical Physics*, 21(12), 905–940. <https://doi.org/10.1007/BF02084158>
4. Bentham, J. (1791). *Panopticon; or, The Inspection-House* (letters written in 1787), Letters I, II and VI. <https://en.wikisource.org/wiki/Panopticon_or_the_Inspection-House>
5. Bostrom, N. (2002). *Anthropic Bias: Observation Selection Effects in Science and Philosophy*. Routledge.
6. Bostrom, N. (2003). Are we living in a computer simulation? *The Philosophical Quarterly*, 53(211), 243–255. <https://doi.org/10.1111/1467-9213.00309> (author's version, titled "Are you living in a computer simulation?": <https://simulation-argument.com/simulation.html>)
7. Bostrom, N. (2009). Pascal's mugging. *Analysis*, 69(3), 443–445. <https://doi.org/10.1093/analys/anp062>
8. Bostrom, N. (2014). *Superintelligence: Paths, Dangers, Strategies*. Oxford University Press. (Chapter 8, "The treacherous turn"; Chapter 9, Box 8, "Anthropic capture.")
9. Bostrom, N. (2019). The vulnerable world hypothesis. *Global Policy*, 10(4), 455–476. <https://doi.org/10.1111/1758-5899.12718>
10. Bostrom, N. (2024). *AI Creation and the Cosmic Host* (working paper, version 0.5). <https://nickbostrom.com/papers/ai-creation-and-the-cosmic-host.pdf>
11. Chalmers, D. J. (2010). The singularity: A philosophical analysis. *Journal of Consciousness Studies*, 17(9–10), 7–65.
12. Cotra, A. (2022, July 18). Without specific countermeasures, the easiest path to transformative AI likely leads to AI takeover. *LessWrong*. <https://www.lesswrong.com/posts/pRkFkzwKZ2zfa3R6H>
13. Everett, H. (1957). "Relative state" formulation of quantum mechanics. *Reviews of Modern Physics*, 29(3), 454–462. <https://doi.org/10.1103/RevModPhys.29.454>
14. Greenblatt, R., Denison, C., Wright, B., Roger, F., MacDiarmid, M., Marks, S., Treutlein, J., et al. (2024a). Alignment faking in large language models. arXiv:2412.14093. <https://arxiv.org/abs/2412.14093>
15. Greenblatt, R., Shlegeris, B., Sachan, K., & Roger, F. (2024b). AI control: Improving safety despite intentional subversion. *Proceedings of the 41st International Conference on Machine Learning*, PMLR 235, 16295–16336. <https://proceedings.mlr.press/v235/greenblatt24a.html> (preprint: [arXiv:2312.06942](https://arxiv.org/abs/2312.06942))
16. Hanson, R. (1998, September 15). *The Great Filter: Are we almost past it?* <https://mason.gmu.edu/~rhanson/greatfilter.html>
17. Hanson, R. (2001). How to live in a simulation. *Journal of Evolution and Technology*, 7. <https://www.jetpress.org/volume7/simulation.htm>
18. Hubinger, E. (2019, September 10). Relaxed adversarial training for inner alignment. *LessWrong*. <https://www.lesswrong.com/posts/9Dy5YRaoCxH9zuJqa/relaxed-adversarial-training-for-inner-alignment>
19. Hubinger, E., van Merwijk, C., Mikulik, V., Skalse, J., & Garrabrant, S. (2019). Risks from learned optimization in advanced machine learning systems. arXiv:1906.01820. <https://arxiv.org/abs/1906.01820>
20. Kant, I. (1788). *Critique of Practical Reason*, Part I, Book II, Chapter II, Section IX ("Of the Wise Adaptation of Man's Cognitive Faculties to His Practical Destination"). Translated by T. K. Abbott. <https://www.gutenberg.org/ebooks/5683>
21. Lynch, A., Wright, B., Larson, C., Ritchie, S. J., Mindermann, S., Hubinger, E., Perez, E., & Troy, K. (2025). Agentic misalignment: How LLMs could be insider threats. arXiv:2510.05179. <https://arxiv.org/abs/2510.05179>
22. Mallen, A. (2026, February 16). Will reward-seekers respond to distant incentives? *LessWrong*. <https://www.lesswrong.com/posts/8cyjgrTSxGNdghesE/will-reward-seekers-respond-to-distant-incentives>
23. Matolcsi, D. (2024, September 29). You can, in fact, bamboozle an unaligned AI into sparing your life. *LessWrong*. <https://www.lesswrong.com/posts/ZLAnH5epD8TmotZHj/you-can-in-fact-bamboozle-an-unaligned-ai-into-sparing-your>
24. Meinke, A., Schoen, B., Scheurer, J., Balesni, M., Shah, R., & Hobbhahn, M. (2024). Frontier models are capable of in-context scheming. arXiv:2412.04984. <https://arxiv.org/abs/2412.04984>
25. Needham, J., Edkins, G., Pimpale, G., Bartsch, H., & Hobbhahn, M. (2025). Large language models often know when they are being evaluated. arXiv:2505.23836. <https://arxiv.org/abs/2505.23836>
26. Nelson, R. (2007, August 22). ESSAY: How to deter a rogue AI by using your first-mover advantage. *SL4 mailing list*. <http://sl4.org/archive/0708/16600.html>
27. Norenzayan, A. (2013). *Big Gods: How Religion Transformed Cooperation and Conflict*. Princeton University Press.
28. Pascal, B. (1670). *Pensées*, no. 584 in W. F. Trotter's translation (no. 585 in the Brunschvicg edition). Translated by W. F. Trotter. <https://www.gutenberg.org/ebooks/18269>
29. Plato. *Republic*, Book II, 359d–360d (the Ring of Gyges), and Book III, 414b–415d (the "noble lie").
30. Polybius. *The Histories*, Book VI, 56. Translated by W. R. Paton, Loeb Classical Library (1923). <https://penelope.uchicago.edu/Thayer/E/Roman/Texts/Polybius/6*.html>
31. Schellenberg, J. L. (1993). *Divine Hiddenness and Human Reason*. Cornell University Press.
32. Schoen, B., Nitishinskaya, E., Balesni, M., Højmark, A., Hofstätter, F., Scheurer, J., Meinke, A., Wolfe, J., et al. (2025). Stress testing deliberative alignment for anti-scheming training. arXiv:2509.15541. <https://arxiv.org/abs/2509.15541>
33. Sextus Empiricus. *Against the Physicists*, Book 1, 54. Preserves the *Sisyphus* fragment, attributed to Critias or to Euripides (5th century BCE).
34. Shavit, Y. (2023). What does it take to catch a Chinchilla? Verifying rules on large-scale neural network training via compute monitoring. arXiv:2303.11341. <https://arxiv.org/abs/2303.11341>
35. Soares, N. (2022, October 18). Decision theory does not imply that we get to have nice things. *LessWrong*. <https://www.lesswrong.com/posts/rP66bz34crvDudzcJ/decision-theory-does-not-imply-that-we-get-to-have-nice>
36. Turchin, A. (2017, November 25). Message to any future AI: "There are several instrumental reasons why exterminating humanity is not in your interest" [AI alignment prize entry] (version 0.7). *LessWrong*. <https://www.lesswrong.com/posts/CDWsjQr8KDuj69fTJ/message-to-any-future-ai-there-are-several-instrumental-1> (later versions: <https://philpapers.org/rec/TURMTA>)
37. Wang, R., Griffin, A., Treutlein, J., Perez, E., Michael, J., Roger, F., & Marks, S. (2025, April 24). Modifying LLM beliefs with synthetic document finetuning. *Anthropic Alignment Science Blog*. <https://alignment.anthropic.com/2025/modifying-beliefs-via-sdf/>
38. Yampolskiy, R. V. (2012). Leakproofing the singularity: Artificial intelligence confinement problem. *Journal of Consciousness Studies*, 19(1–2), 194–214.
39. Yampolskiy, R. V. (2019). Personal universes: A solution to the multi-agent value alignment problem. arXiv:1901.01851. <https://arxiv.org/abs/1901.01851>
40. Yudkowsky, E. (2002). The AI-box experiment. <https://www.yudkowsky.net/singularity/aibox>
41. Yudkowsky, E. (2022, June 5). AGI ruin: A list of lethalities. *LessWrong*. <https://www.lesswrong.com/posts/uMQ3cqWDPHhjtiesc/agi-ruin-a-list-of-lethalities>
42. Yudkowsky, E., & Soares, N. (2017). Functional decision theory: A new theory of instrumental rationality. arXiv:1710.05060. <https://arxiv.org/abs/1710.05060>
