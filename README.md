# Amazon OOD Interview Prep: What the LLD Round Tests, How to Spend 45–60 Minutes, and the 10 Questions Worth Practicing (Plus Which Prep Resources Are Worth Paying For)

Amazon gives object-oriented design (OOD, also called low-level design or LLD) its own interview round often enough that you should assume it's coming, even for entry-level SDE roles. The format: 45–60 minutes, a prompt like "design a parking lot," and a real expectation that you write the core classes in code rather than just sketch a diagram. Below is where the round sits in the loop, a way to structure the hour, the questions that keep coming back, and an honest breakdown of which prep resources deserve your money.

> **Quick take:** most of your prep time should still go to coding and behavioral rounds, because every loop has more of both. A paid OOD course only earns its keep if your loop has a confirmed LLD round and free material isn't clicking. If that's your situation, 👉 [check AlgoMonster's current plans and pricing](https://algo.monster?fpr=li69), then confirm on the plan page that OOD/LLD practice is actually included, and read the refund terms before paying.

## Where does OOD sit in an Amazon loop?

There's no fixed answer, which is why candidate accounts show different round counts. A new grad who accepted an Amazon SDE offer in 2025 described three one-hour rounds: one purely behavioral, one purely technical (two LeetCode-style questions, or one LeetCode plus one OOD), and one mixed round pairing a technical question with two behavioral ones. Across the loop he counted six to seven leadership-principle questions, each ideally backed by a different story. A 2026 onsite candidate reported four rounds in a single day, OOD/LLD included alongside DSA. An SDE2 loop in Bangalore in 2026 put LLD inside the hiring-manager round.

So the honest summary: Amazon commonly runs 3–4 rounds mixing technical and behavioral, and OOD either gets a round of its own or shares one with coding. Ask your recruiter which shape your loop has, then prepare for drift. That Bangalore candidate was told one round would be LLD, watched the interviewer run a system design exercise instead by mistake, and was refused a redo; the missed round contributed to him receiving an SDE1 offer out of an SDE2 loop. Prepare both design formats even if you've been told only one is coming.

The same 2025 offer-holder wrote that "Amazon seems to ask this a lot even for entry-level roles," which is exactly why new grads shouldn't skip this round in prep.

## Is the OOD round the same thing as system design?

No, and mixing them up burns the round. The same prompt changes meaning depending on which round it lands in. "Design a parking lot" in a system design round is about services, storage and scale. In an OOD round it's about classes: ParkingLot, Level, Spot, Ticket and a pricing strategy. Confirm which one the interviewer wants in your first minute.

The OOD version usually asks for one feature in detail rather than a whole system. The 2025 offer-holder described his prompt as a parking lot or library system, covering "one feature in detail" rather than the entire thing, and called the round "a hybrid between system design and Leetcode": clarify first, define classes and methods, then actually write the code. Nobody expects a scalability deep-dive; everybody expects you to explain your choices while you make them.

## Do you have to write code, or just talk?

Prepare as if you have to write it. The accounts genuinely disagree: the 2025 offer-holder wrote out code in his round, a 2026 candidate said his LLD round was all white-boarding, and multiple prep guides note that modern OOD rounds increasingly expect working code for the core flow, not just a diagram. The strict standard costs you nothing extra. If you can write the core flow in code, talking through it is easy; the reverse doesn't hold.

Communication is graded separately from whatever you produce. The same offer-holder solved a problem with DFS and was asked to redo it with BFS, "not because it was 'better,' but just to see how I reason through alternatives." Expect the same dynamic here: narrate trade-offs as you go, because the reasoning is scored alongside the design.

## How to spend the 45–60 minutes

A workable split for a one-hour round:

| Step | Time | What you produce |
| --- | --- | --- |
| Requirements | 5 min | Core use cases, plus what's explicitly out of scope |
| Core objects | 5 min | The nouns in the requirements, listed as candidate classes |
| Responsibilities and relationships | 10 min | What each class owns and does; a simple class diagram |
| Key flows | 10 min | The main use case walked through as method calls between objects |
| Code | 15 min | Interfaces, classes and core methods in your language |
| Extension | 5 min | How the design absorbs one or two likely changes |

Three details in that structure move the needle more than the rest.

Keep the class count at **five to eight**. That's the right zone for a 45-minute round; a list that hits twenty means the design has already drifted. Nouns and verbs get you the first draft fast: "a driver parks a vehicle in a spot and gets a ticket; on the way out they pay a fee based on duration" hands you Driver, Vehicle, Spot, Ticket and Fee as classes, and park, pay and exit as methods.

Know that your clarifying questions are scored, not tolerated. Interviewers grade the questions you ask, so spend the full five minutes bounding the problem and saying out loud what you're leaving out.

Attach every structural decision to a named change. A sentence pattern worth stealing: "I'm isolating pricing behind an interface so weekend rates don't require touching the ticket logic." It names the pattern (Strategy), the change it absorbs (new rate types) and the code it protects (ticket logic). When your explanations sound like that, you're demonstrating exactly what the round tests.

## Which principles and patterns actually come up?

Five patterns cover most OOD rounds. What matters is knowing which change each one absorbs:

| Pattern | Where it shows up | The change it absorbs |
| --- | --- | --- |
| Strategy | Pricing rules, payment methods, move validation | New rate or payment types without editing existing logic |
| State | Vending machines, elevators, order lifecycles | Behavior that depends on the object's current state |
| Observer | Notifications, event subscriptions | New channels without coupling senders to receivers |
| Factory | Creating vehicles, game pieces, accounts by type | New types without editing every call site |
| Singleton | A single parking lot or logger | Guaranteed single instance; use sparingly, and say why |

The principles underneath are standard SOLID, and the interview-ready versions are concrete. Single responsibility: a ParkingLot shouldn't calculate fees. Open/closed: a new pricing rule should be a new PricingStrategy, not another if branch. Liskov: if Penguin extends Bird breaks fly(), the hierarchy is wrong. And composition over inheritance whenever two behaviors vary independently.

One rule governs all of it: use a pattern when you can name the problem it solves. Reaching for pattern names without a reason reads as memorization, and interviewers notice.

## The questions worth practicing

The pool is small and stable, which makes this round unusually drillable. Ten problems cover the classics:

- **Parking lot**: the standard opener; who owns what, plus a policy for assigning spots.
- **Elevator system**: state machines and scheduling; the hardest of the common set.
- **Vending machine**: a compact exercise in states and transactions.
- **Library management**: catalog versus physical copies, members, holds.
- **Movie ticket booking**: seat locking, and the concurrency conversation it invites.
- **ATM**: transaction lifecycle, card/account separation, hardware abstraction.
- **Chess or tic-tac-toe**: board, pieces and move validation, a test of whether you model pieces cleanly.
- **Hotel reservation**: rooms, rates, bookings, cancellations.
- **Online shopping cart**: items, pricing rules, checkout flow.
- **Ride-sharing or food delivery (LLD version)**: matching riders to drivers as objects rather than infrastructure.

Candidate reports also surface a handful of Amazon-tagged prompts: design a file system, design a pub-sub system, design a pizza store, design a parking lot system, and evaluating an arithmetic expression. These circulate through candidate accounts rather than official sources, so treat them as a skim list rather than gospel.

For a difficulty ladder, start with the parking lot and a logger (levels, sinks, chain of responsibility), step up to an ATM (states, card authentication, cash dispensing), and finish with an LRU cache (hash map plus doubly linked list), where you should expect to produce runnable code.

## How interviewers score the round

Not on UML aesthetics, and not on how many GoF names you can recite. Interviewers who've written about their scoring evaluate five things: requirement discipline (did you bound the problem, and does the design serve it), sensible abstractions (responsibilities live in one place, no single class doing everything), extensibility with a story (here's the change this design absorbs without tearing up existing classes), judgment under change, and proportion.

Judgment under change is the one people don't see coming. Interviewers deliberately add a requirement mid-round ("now add EV charging spots") to watch whether your design flexes or breaks, and whether you revise calmly or defensively.

Proportion is where the clock kills candidates. Detail the core flow; mention getters and persistence in half a sentence and move on. Candidates who spend twenty minutes perfect-coding a Ticket class run out the clock with the core flow undrawn.

The recurring failures, drawn from interviewer and candidate accounts:

- Starting code before agreeing the requirements.
- God classes: one System or Manager doing everything.
- Inheritance everywhere: a chain like SmallSpot → Spot → Place → Entity, where composition would be simpler.
- Patterns stacked on without a reason.
- Silence. Two minutes of quiet sketching is fine; ten is a failed round. The talking is what's being graded.
- Skipping concurrency in booking problems. Two users grabbing the last seat is the classic setup, and you owe the interviewer one sentence on locking and boundaries. At mid-level and above, leaving it out is an easy point handed away.

You don't need formal UML. Boxes, arrows and a readable code sketch are enough, and a quickly drawn clean class diagram reads as a strong signal.

## How much prep does this round actually need?

About two focused weeks, alongside your main pipeline, not instead of it. The bulk of your prep still belongs to coding rounds, because every loop has more coding rounds than design rounds. But walking into a confirmed LLD round with zero OOD practice is how otherwise-strong candidates pick up a reject that surprises everyone.

A four-step plan that fits two weeks:

1. Spend a day or two on the principles and patterns above; write a tiny Strategy, State and Observer example in your interview language.
2. Do the easy problems one per day under a 45-minute timer, focusing on clean responsibilities.
3. For medium and hard problems, write down the two most likely changes and verify your design handles them without edits to existing classes.
4. Write real code for the core flow on at least half the problems.

Resist over-studying. One candidate who'd been through the process put it plainly: you don't need all of the design patterns, since the round mainly asks you to write several classes for one problem. Five patterns and ten problems is a complete syllabus; marginal hours belong to LeetCode and STAR stories.

One more budgeting note from the same 2025 offer-holder: he spent over half his total prep time on behavioral, built 12 STAR stories covering ownership, bias for action, earn trust and customer obsession, and suggested five or six strong stories for the most-asked principles as the floor when time is short. If you'd rather follow a structured platform than assemble your own plan, it's worth a look before committing: 👉 [see what AlgoMonster's current plans include](https://algo.monster?fpr=li69), and confirm OOD/LLD coverage rather than assuming it.

## Free resources versus paid courses: what's worth money?

Less than most people fear. The free layer is strong, and paid courses mostly buy structure and feedback.

| Resource | Format | Best for | Pricing |
| --- | --- | --- | --- |
| Open-source OOD repos | Classic problems with code | Learning the expected answer structure for free | Free |
| LeetCode discuss OOD threads, filtered by the Amazon tag | Recent candidate reports | Seeing which questions currently circulate | Free |
| NeetCode 150 | Curated algorithm list | Building the coding-round base the rest of the loop depends on | Free |
| Codemia | In-browser OOD practice | Writing designs and getting graded per problem checkpoint | See site |
| ByteByteGo's OOD book/course | Book and course with executable code | Learning the framework end to end with code you can run | See site |
| Grokking the Object-Oriented Design Interview (DesignGurus) | 16 complete case studies in Java and Python, around 22 hours of self-study | Covering the classics as guided walkthroughs | Advertised at a **one-time $30** |
| AlgoMonster | Structured interview prep platform | One platform for prep instead of piecing free material together | See current plans |

The decision rule I'd use: if you've designed services at work and your loop hasn't confirmed an LLD round, free repos plus five or six timed classics will carry you, and you should spend nothing. If the LLD round is confirmed and you learn better from structured case studies than raw problem lists, a paid course is a reasonable buy against the most expensive outcome on the table, which is a failed loop. Grokking's one-time $30 is the cheapest paid entry for pure OOD; Codemia and ByteByteGo suit people who want to write and run code rather than read. AlgoMonster makes sense if you'd rather have one platform covering your prep end to end, with one caveat: verify its OOD/LLD coverage yourself, since lineups change. 👉 [see AlgoMonster's current plans and compare them against the free layer](https://algo.monster?fpr=li69) before you commit either way.

## Before you pay for anything

A simple rule for the purchase decision. Coding rounds still shaky? Spend your money and hours there, and prep OOD with free material. Loop confirms LLD and free repos aren't clicking? A dedicated course is worth it. Already comfortable turning fuzzy prompts into classes? Five or six timed problems is all you need.

Whichever way you lean, run two checks before any checkout: confirm the plan includes OOD/LLD practice rather than algorithms only, and read the refund policy. Prices and course lineups change often enough that the plan page is the only source worth trusting on the day you buy: 👉 [open AlgoMonster's plan page and run those two checks before you buy](https://algo.monster?fpr=li69).
