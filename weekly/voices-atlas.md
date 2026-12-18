# How people work with agents: 29 decisions

[Home](../README.md) · [Find a problem](../handbook/README.md) · [Find a person](voices-index.md) · [Skills and subscriptions](../SUBSCRIBE.md)

![Tan, Omar, Marsh and Cherny in the week of December 14](voices-atlas.png)

Four weeks, November 20 to December 17, 2026. The 116 excerpts include the four posts in [Spec or sketch?](spec-or-sketch.md). They come from 54 accounts, including community replies. These are editorial groupings, not 29 conversations. Open each dated link for the speaker’s context. Dates are UTC. Claims about products, costs and performance are the speakers’ reports, not independent measurements. The proposed tests are ours and have not been run.

## This week

- 2026-12-17 · [Boris Cherny](#case-20) · [post](https://x.com/bcherny/status/2133385146942529738)
- 2026-12-17 · [Boris Cherny](#case-20) · [post](https://x.com/bcherny/status/2133392876956704898)
- 2026-12-16 · [Lauren Tan](#case-1) · [post](https://x.com/poteto/status/2132991639727849748)
- 2026-12-16 · [Stan](#case-1) · [post](https://x.com/vcoolish/status/2132996655272075271)
- 2026-12-15 · [Nenad Mancevic](#case-7) · [post](https://x.com/manca1/status/2132866714606194873)
- 2026-12-15 · [Fuzz | Omar](#case-7) · [post](https://x.com/fuzz_loop/status/2132873344710021236)
- 2026-12-15 · [Charlie Marsh](#case-15) · [post](https://x.com/charliermarsh/status/2132941377189110236)
- 2026-12-15 · [Charlie Marsh](#case-15) · [post](https://x.com/charliermarsh/status/2132942581977723246)
- 2026-12-15 · [Zach Lloyd](#case-28) · [post](https://x.com/zachlloydtweets/status/2132857929774551472)
- 2026-12-15 · [Ethan Mollick](#case-29) · [post](https://x.com/emollick/status/2132866483365835141)
- 2026-12-15 · [Ethan Mollick](#case-29) · [post](https://x.com/emollick/status/2132867491764572275)

## Find a decision

1. [Interview or sketch?](#case-1)
2. [What belongs in AGENTS.md?](#case-2)
3. [When can a rule leave the prompt?](#case-3)
4. [Can a decision expire?](#case-4)
5. [What does a factory standardize?](#case-5)
6. [When do extra agents help?](#case-6)
7. [Would you trust a new reviewer?](#case-7)
8. [Is more thinking worth buying?](#case-8)
9. [Will a skill travel?](#case-9)
10. [What does observe mode cost?](#case-10)
11. [Who owns persistent memory?](#case-11)
12. [Is the agent overloaded?](#case-12)
13. [What should survive an overnight run?](#case-13)
14. [When must work stay local?](#case-14)
15. [Which latency matters?](#case-15)
16. [What makes visual feedback actionable?](#case-16)
17. [Can another person edit the result?](#case-17)
18. [Can the agent reproduce the incident?](#case-18)
19. [When should exploration stop?](#case-19)
20. [Should the work wait?](#case-20)
21. [Did two research agents independently agree?](#case-21)
22. [Where did the saved time go?](#case-22)
23. [Can I switch personal agents?](#case-23)
24. [Whose preference is this?](#case-24)
25. [Did the learner understand?](#case-25)
26. [Which details came from data?](#case-26)
27. [Will the benchmark fit my machine?](#case-27)
28. [Did the model improve or did the tools change?](#case-28)
29. [What counts as productivity?](#case-29)

## Case 1

### Interview or sketch?

**Thariq** [@trq212 · 2026-12-13](https://x.com/trq212/status/2132202069406994826)[1]

> write a detailed spec, ask the model to interview you …

**Lauren Tan** [@poteto · 2026-12-13](https://x.com/poteto/status/2132243920314872156)[2]

> i like not having a spec and keeping it fluid and iterative.

**Lauren Tan** [@poteto · 2026-12-16](https://x.com/poteto/status/2132991639727849748)[3]

> Build 5 rough throwaway prototypes …

**Stan** [@vcoolish · 2026-12-16](https://x.com/vcoolish/status/2132996655272075271)[4]

> Even before agents prototyping things quickly to prove the concept was always my favourite part …

**Our reading.** If the owner can answer a policy question, ask it. If they cannot describe a good interface, give them something to reject.

**Try it.** Show two synthetic search views. Ask which missing result they noticed first. Discard variants that change only color.

[All decisions](#find-a-decision) · [People](voices-index.md)

## Case 2

### What belongs in AGENTS.md?

**Thariq** [@trq212 · 2026-12-01](https://x.com/trq212/status/2127804892097994848)[5]

> the philosophy and core ideas …

**Thariq** [@trq212 · 2026-12-01](https://x.com/trq212/status/2127804889002566007)[6]

> I think a similar dynamic applies to building/coding.

**zarnab** [@zarnab_dev · 2026-12-01](https://x.com/zarnab_dev/status/2127809958947561621)[7]

> i recently turned my global agents.md into more of a “personality” file along a similar vein …

**Pete Carter** [@petec_19 · 2026-12-01](https://x.com/petec_19/status/2127806487405707665)[8]

> This is really helpful. I found myself in the past dealing with a bloated Agents.MD file that had conflicting and outdated …

**Our reading.** A principle helps when two implementations both pass. A procedure helps when only one route is acceptable.

**Try it.** Give a fresh session two valid designs. Ask it to cite the product goal behind its choice. Check the citation before adding rules.

[All decisions](#find-a-decision) · [People](voices-index.md)

## Case 3

### When can a rule leave the prompt?

[Run the six-case experiment](../handbook/audit-rule-coverage.md) · [Audit the evidence](../skills/audit-rule-coverage/SKILL.md)

**Lauren Tan** [@poteto · 2026-11-20](https://x.com/poteto/status/2123898792487576021)[9]

> ask your agent to turn it into a lint rule …

**Lauren Tan** [@poteto · 2026-12-10](https://x.com/poteto/status/2130894980352983076)[10]

> delete as much unstructured text in your repo as possible …

**Lauren Tan** [@poteto · 2026-12-06](https://x.com/poteto/status/2129624509712138361)[11]

> that’s why in my talk i say to invest in your codebase, static analysis, verification to let your code and workflows …

**Lauren Tan** [@poteto · 2026-12-02](https://x.com/poteto/status/2128170764520260001)[12]

> It is definitely possible (although still difficult) to engineer a codebase in which agents write good code by default …

**Our reading.** A linter can catch a pattern on every run. A sentence about intent may still be necessary.

**Try it.** Plant one violation and one legitimate exception in a disposable copy. Keep the instruction if the check misses either. Never remove a permission boundary.

[All decisions](#find-a-decision) · [People](voices-index.md)

## Case 4

### Can a decision expire?

**Matt Pocock** [@mattpocockuk · 2026-11-20](https://x.com/mattpocockuk/status/2123860812607758629)[13]

> IMO ADR's are essential for agents so that they don't continually recommend avenues you've already explored.

**Matt Pocock** [@mattpocockuk · 2026-11-20](https://x.com/mattpocockuk/status/2123860597963894965)[14]

> First, ADR's don't have to be long.

**Matt Pocock** [@mattpocockuk · 2026-11-20](https://x.com/mattpocockuk/status/2123861012550148104)[15]

> I don't think "anything in the system should be challenged" is correct.

**Malefoosterd** [@malefoosterd · 2026-11-21](https://x.com/malefoosterd/status/2124165013023928536)[16]

> This. I have used your skills on and off. Even when not using them I have kept ADR's around for this …

**Our reading.** An architecture decision record saves rediscovery but can fossilize a bad assumption.

**Try it.** Record a rejected database and the reason. Change just that constraint. The agent should reopen the choice only after the change.

[All decisions](#find-a-decision) · [People](voices-index.md)

## Case 5

### What does a factory standardize?

**Lauren Tan** [@poteto · 2026-12-07](https://x.com/poteto/status/2130042446151045522)[17]

> nobody knows what a software factory is, let's stop using this term.

**Zach Lloyd** [@zachlloydtweets · 2026-12-04](https://x.com/zachlloydtweets/status/2128896938829291642)[18]

> To engineer a software factory that's best for your codebase, you need flexibility on every component.

**zach bai** [@zach_bai · 2026-12-07](https://x.com/zach_bai/status/2130030482624790637)[19]

> the software factory paradigm isn’t at odds with individual excellence.

**Zohar Einy** [@ZoharEiny · 2026-12-06](https://x.com/ZoharEiny/status/2129603322252304652)[20]

> I'm all for individual excellence …

**Our reading.** Sharing a release check need not mean dictating how each engineer explores ideas.

**Try it.** Run two different planning styles against one acceptance test. Standardize a step only if it prevents a concrete failure in both.

[All decisions](#find-a-decision) · [People](voices-index.md)

## Case 6

### When do extra agents help?

**Lauren Tan** [@poteto · 2026-11-30](https://x.com/poteto/status/2127525487660683349)[21]

> you can learn a lot about managing agents by reading High Output Management …

**Thariq** [@trq212 · 2026-12-13](https://x.com/trq212/status/2132210603976782300)[22]

> it can be useful to split off separate threads of work …

**Theo - t3.gg** [@theo · 2026-12-02](https://x.com/theo/status/2128221372392571220)[23]

> Fleet = the ships, I use it to describe machines/environments Swarm = the sailors, I use it to describe the agents …

**José Miguel Arroyo** [@jmarroyo · 2026-12-06](https://x.com/jmarroyo/status/2129673726199284161)[24]

> This is what kinda bothers me when companies talk about only shared centralized factories.

**Our reading.** Independent evidence searches can run concurrently. Two workers choosing the same interface can create reconciliation work.

**Try it.** Compare one session with two readers on disjoint documents. Include the minutes spent resolving contradictions. Reject duplicate findings as a gain.

[All decisions](#find-a-decision) · [People](voices-index.md)

## Case 7

### Would you trust a new reviewer?

[Try the blind test](../handbook/reviewer-replay.md) · [Score saved decisions](../skills/reviewer-replay/SKILL.md)

**Thariq** [@trq212 · 2026-11-27](https://x.com/trq212/status/2126386932989210714)[25]

> Models should be scored more like an RPG stat sheet than a leaderboard.

**Thariq** [@trq212 · 2026-11-27](https://x.com/trq212/status/2126386934918651919)[26]

> for example I asked both Claude (left) and Codex (right) to generate images for this tweet Claude's looks better and has …

**Nenad Mancevic** [@manca1 · 2026-12-15](https://x.com/manca1/status/2132866714606194873)[27]

> Well said. How do you score the past agent runs on heterogeneous tasks? I’ve setup various evals, but they need to …

**Fuzz | Omar** [@fuzz_loop · 2026-12-15](https://x.com/fuzz_loop/status/2132873344710021236)[28]

> Every new model replays 20 old PRs with known verdicts …

**Our reading.** A leaderboard hides the difference between catching a subtle defect and writing a persuasive explanation.

**Try it.** Replay old diffs without verdicts. Include clean changes. Count missed defects and false alarms separately before granting any authority.

[All decisions](#find-a-decision) · [People](voices-index.md)

## Case 8

### Is more thinking worth buying?

**Simon Willison** [@simonw · 2026-11-21](https://x.com/simonw/status/2124223349769609407)[29]

> Here's the full comparison grid for Gemini 4 Carbon, Neon and Hydrogen across all of their reasoning levels …

**Simon Willison** [@simonw · 2026-11-21](https://x.com/simonw/status/2124217876777464269)[30]

> Gemini 4 tip: the difference between Gemini 4 Hydrogen on "high" thinking effort and that same model on "xhigh" is VERY …

**Simon Willison** [@simonw · 2026-12-11](https://x.com/simonw/status/2131497608992678109)[31]

> The "xhigh" pelican I got from GPT-6.3 Astra is really good!

**Ethan Mollick** [@emollick · 2026-12-11](https://x.com/emollick/status/2131471744556802165)[32]

> I did some early testing and GPT-6.3 Astra is a big improvement in steerability over GPT-6.2 & is far more pleasant.

**Our reading.** A vivid image can make a memorable probe without representing your workload.

**Try it.** Fix one prompt and budget. Blind the effort labels and score several runs for the same visible error. Stop if the difference vanishes across repetitions.

[All decisions](#find-a-decision) · [People](voices-index.md)

## Case 9

### Will a skill travel?

**Boris Cherny** [@bcherny · 2026-11-24](https://x.com/bcherny/status/2125292098165612585)[33]

> Really excited about this one. MCP servers can now ship with their own skills, so Claude Code knows how to use …

**Theo - t3.gg** [@theo · 2026-11-25](https://x.com/theo/status/2125708849680384342)[34]

> Separately, yeah we access your skills?

**Theo - t3.gg** [@theo · 2026-11-21](https://x.com/theo/status/2124249649947250764)[35]

> Yeah we need to make it easier to share your configs across harnesses …

**Stentyq** [@dank_stenty · 2026-11-22](https://x.com/dank_stenty/status/2124302348126245143)[36]

> struggled with this today too. I wanted all my claude skills moving to antigravity, Neon actually did it but instead of …

**Our reading.** A visible skill name says little about which tools or permissions followed it.

**Try it.** Move a harmless formatting skill into a clean project. Check discovery and output separately. Stop on an unexpected permission request.

[All decisions](#find-a-decision) · [People](voices-index.md)

## Case 10

### What does observe mode cost?

**Boris Cherny** [@bcherny · 2026-11-23](https://x.com/bcherny/status/2124961487454384442)[37]

> It multiplies my velocity. I don’t need to wait around for code review or babysit PRs, and the results are better.

**Boris Cherny** [@bcherny · 2026-11-23](https://x.com/bcherny/status/2124961488691740941)[38]

> run Approvals in observe mode until you trust it …

**Baha** [@h0ick · 2026-11-23](https://x.com/h0ick/status/2124989072909189513)[39]

> approvals getting a probation period in observe mode is weirdly the most human part of this launch …

**Nhan Tran** [@nhantrandev96 · 2026-11-24](https://x.com/nhantrandev96/status/2125110306863300859)[40]

> It's not a free dry run though.

**Our reading.** Observation can prevent a merge while still consuming paid reviews.

**Try it.** Inspect billing settings before a trial. Replay a saved decision offline. Record proposed approvals, actual writes and chargeable events in separate columns.

[All decisions](#find-a-decision) · [People](voices-index.md)

## Case 11

### Who owns persistent memory?

**Harrison Chase** [@hwchase17 · 2026-12-09](https://x.com/hwchase17/status/2130791148344205769)[41]

> we're going to be building a bunch of off-the-shelf persistent agents that you can one-click set up right now we have …

**Harrison Chase** [@hwchase17 · 2026-12-12](https://x.com/hwchase17/status/2131868348388688226)[42]

> I didn’t get it when it launched, but Claude tag’s identity/permission/memory model is actually the best way to expose your company …

**Alex Hillman** [@alexhillman · 2026-11-25](https://x.com/alexhillman/status/2125590480108802128)[43]

> my chief of staff agent enforces that with a mix of deterministic code (work tracking ledger to make sure we don’t …

**Michael Ettlinger** [@etticat · 2026-12-12](https://x.com/etticat/status/2131869615739318466)[44]

> I would love to try it. I'm just a bit worried about not having control/access to the memories. Mostly because I …

**Our reading.** The ability to recall a fact does not tell you who can correct it.

**Try it.** Use a fictional preference in a test profile. Change it, export the record and start a new session. Reject the setup if the obsolete value still governs.

[All decisions](#find-a-decision) · [People](voices-index.md)

## Case 12

### Is the agent overloaded?

[Run the switchback test](../handbook/check-context-drift.md) · [Check saved outputs](../skills/check-context-drift/SKILL.md)

**Matt Pocock** [@mattpocockuk · 2026-11-25](https://x.com/mattpocockuk/status/2125567797656977783)[45]

> How do you know when an agent is overloaded?

**Gotspidercat** [@jason4l5k · 2026-11-25](https://x.com/jason4l5k/status/2125579580048056426)[46]

> It's rarely a problem for me with opus 5.5.

**Alex Hillman** [@alexhillman · 2026-11-25](https://x.com/alexhillman/status/2125640180946137239)[47]

> yep! I have some custom rigging that kicks in ~250k tokens for opus 5.5 and Fable, or 150k tokens for anything …

**Matt Pocock** [@mattpocockuk · 2026-11-21](https://x.com/mattpocockuk/status/2124180407759282627)[48]

> IMO I think "how much you trust the agent" is more salient I.e.

**Our reading.** A shorter transcript might preserve every word that matters yet leave two conflicting responsibilities in one queue.

**Try it.** Give two fictional clients opposite defaults. Compare automatic compression with separate sessions. A preference crossing clients is a failure.

[All decisions](#find-a-decision) · [People](voices-index.md)

## Case 13

### What should survive an overnight run?

[Try the restart test](../handbook/overnight-budget.md)

**Jason Liu** [@jxnlco · 2026-12-11](https://x.com/jxnlco/status/2131467472536781021)[49]

> Persistent mode is my favorite part of GPT-6.3 Astra.

**Jason Liu** [@jxnlco · 2026-12-11](https://x.com/jxnlco/status/2131467512302969204)[50]

> set bounds on time and effort …

**Jason Liu** [@jxnlco · 2026-12-11](https://x.com/jxnlco/status/2131467509379588455)[51]

> 2 hours to reconstruct a drone flight I gave Codex drone footage and a video of the pilot’s hands.

**Jason Liu** [@jxnlco · 2026-12-11](https://x.com/jxnlco/status/2131467510889447474)[52]

> 24 hours to rewrite Instructor I asked for Instructor v2.0.0 to be 100× faster with half the code.

**Our reading.** Elapsed time is a budget. A checkpoint is evidence of progress.

**Try it.** Set a short offline deadline. Interrupt the task halfway. Resume with only the saved artifact and check whether the next step repeats completed work.

[All decisions](#find-a-decision) · [People](voices-index.md)

## Case 14

### When must work stay local?

**Peter Steinberger** [@steipete · 2026-12-12](https://x.com/steipete/status/2131557701092286643)[53]

> both codex and claude have cloud sessions, which scale pretty well?

**Rhys** [@RhysSullivan · 2026-12-11](https://x.com/RhysSullivan/status/2131536602703048843)[54]

> Why is no one building some kind of ephemeral computer service to spin up computers as you need them?

**Theo - t3.gg** [@theo · 2026-12-12](https://x.com/theo/status/2131572545749160088)[55]

> Let me know when those cloud sessions can do iOS simulators and run Blender on a 5090+ tier GPU, because those …

**robert mine** [@imrobertmine · 2026-12-12](https://x.com/imrobertmine/status/2131591437477392465)[56]

> local CI / testing is hard to beat …

**Our reading.** A remote session that starts instantly may still lack the simulator you need.

**Try it.** List the device and runtime required for the final test. Ask for a capability check before dispatch. A build alone cannot prove device behavior.

[All decisions](#find-a-decision) · [People](voices-index.md)

## Case 15

### Which latency matters?

**Charlie Marsh** [@charliermarsh · 2026-12-15](https://x.com/charliermarsh/status/2132941377189110236)[57]

> We reduced thread start latency in Codex by ~75% …

**Charlie Marsh** [@charliermarsh · 2026-12-15](https://x.com/charliermarsh/status/2132942581977723246)[58]

> And for very fast submissions (e.g., paste a prompt and hit Enter immediately), where there's no time to prewarm, median latency …

**Midhuhaths Hehe** [@atozfg · 2026-12-06](https://x.com/atozfg/status/2129630796705353894)[59]

> Hey. We need confirmation prompts while closing sessions on mac 😭😭 …

**Jarred Sumner** [@jarredsumner · 2026-12-10](https://x.com/jarredsumner/status/2131115038266245306)[60]

> i just merged my 3rd regression fix PR.

**Our reading.** A warm session can hide the delay someone sees after pasting a complete request.

**Try it.** Time a cold paste and a slowly typed prompt separately. Measure first useful output, then check whether closing a session loses pending work.

[All decisions](#find-a-decision) · [People](voices-index.md)

## Case 16

### What makes visual feedback actionable?

**Theo - t3.gg** [@theo · 2026-11-22](https://x.com/theo/status/2124367849741545509)[61]

> When people stop saying "the ui sucks" and start giving actual examples of things we could be doing better, our UI …

**Theo - t3.gg** [@theo · 2026-11-20](https://x.com/theo/status/2123753984569864630)[62]

> I would like to highlight this as a golden example of “how to give feedback that Theo will screenshot, send to …

**Theo - t3.gg** [@theo · 2026-11-20](https://x.com/theo/status/2123754193530053110)[63]

> The pic with arrows and labels makes it really really easy for me (and Claude) (and neon) to understand, agree, and then implement.

**Semyon** [@gsemyong · 2026-11-22](https://x.com/gsemyong/status/2124387812992794700)[64]

> sucks: 1. onclick 2. some chat parts are broken on mobile 3. weird steering/queuing ux 4. unnecessary logo 5. window controls …

**Our reading.** An annotated picture can locate an error that a general verdict leaves ambiguous.

**Try it.** Mark the target control and expected state on a redacted screenshot. Ask for a reproduction before a fix. Reject changes to adjacent controls.

[All decisions](#find-a-decision) · [People](voices-index.md)

## Case 17

### Can another person edit the result?

**Peter Steinberger** [@steipete · 2026-12-07](https://x.com/steipete/status/2129994391137956216)[65]

> not really. I make my slides in html now, agents are really good at it.

**Johan Sanneblad** [@johansan · 2026-12-07](https://x.com/johansan/status/2130005471470014508)[66]

> ok, thanks for getting back. Yeah they are good at it, but it's hard to work together, do manual design changes …

**Matt Pocock** [@mattpocockuk · 2026-11-23](https://x.com/mattpocockuk/status/2124797717834543167)[67]

> Vercel Board has been lighting my brain on fire for the last few days It's a genius idea, but I think …

**Nestor Valles** [@nstrvs · 2026-11-22](https://x.com/nstrvs/status/2124382714677932267)[68]

> The problem with T3 code UI is that is very overwhelming if you're not related with the features.

**Our reading.** An artifact that is easy for an agent to generate may be awkward for a colleague to revise.

**Try it.** Give a teammate the draft without chat history. Ask them to change one chart label and restore it. Count handoffs back to the author.

[All decisions](#find-a-decision) · [People](voices-index.md)

## Case 18

### Can the agent reproduce the incident?

**Arvid Kahl** [@arvidkahl · 2026-12-07](https://x.com/arvidkahl/status/2130040711286264239)[69]

> Me: "Hey Claude Code, can you take a look at the memory usage of my PHP processes?

**Arvid Kahl** [@arvidkahl · 2026-12-07](https://x.com/arvidkahl/status/2129978960985383130)[70]

> If you give your agents access to your system metrics, APMs, error tracking, and maybe even most of your database on …

**Tom Weiss** [@thetomweiss · 2026-12-07](https://x.com/thetomweiss/status/2130041101700497705)[71]

> It's crazy, I just gave my agent datadog and readonly AWS access and it's able to spot prod issues in no-time.

**behnam** [@baz7c8 · 2026-12-07](https://x.com/baz7c8/status/2129985774753919278)[72]

> agent still needs a way to reproduce the bug first …

**Our reading.** Telemetry narrows a search. It does not establish that a proposed fix works.

**Try it.** Give the agent sanitized traces and a small failing input. Require a failure before the change and a pass afterward under the same load.

[All decisions](#find-a-decision) · [People](voices-index.md)

## Case 19

### When should exploration stop?

**Arvid Kahl** [@arvidkahl · 2026-12-11](https://x.com/arvidkahl/status/2131368232414027900)[73]

> “Exhaustive experimentation” is something agents are really good at.

**Arvid Kahl** [@arvidkahl · 2026-12-07](https://x.com/arvidkahl/status/2130041078740816279)[74]

> It is wild that our ability to produce better software and to get where we want to be is currently only …

**Anragya Salgotra** [@anragya_ · 2026-12-11](https://x.com/anragya_/status/2131368953457091036)[75]

> Agents made compute cheap and insight expensive …

**Cj** [@cjaythecreator · 2026-12-11](https://x.com/cjaythecreator/status/2131372006654525741)[76]

> My agent doesn't get tired either. Unfortunately, my credit card does 😅 …

**Our reading.** Many cheap variants still leave a human with expensive comparisons.

**Try it.** Preselect a held-out case and a spending cap. Stop when two batches fail to beat the incumbent on that case. Keep failures in the log.

[All decisions](#find-a-decision) · [People](voices-index.md)

## Case 20

### Should the work wait?

**Boris Cherny** [@bcherny · 2026-12-17](https://x.com/bcherny/status/2133385146942529738)[77]

> I’ve been calling this phenomenon Tech Credit …

**Boris Cherny** [@bcherny · 2026-11-23](https://x.com/bcherny/status/2124961485801836573)[78]

> A year ago we launched Opus 4.5, the first model to write 100% of my code.

**Boris Cherny** [@bcherny · 2026-12-17](https://x.com/bcherny/status/2133392876956704898)[79]

> Another possible name for this: tech deflation …

**Ethan Mollick** [@emollick · 2026-12-04](https://x.com/emollick/status/2128680012224385359)[80]

> I caused Claude to do an analysis of the changelog, and there is no sign of an acceleration in major launches, …

**Our reading.** A forecast about a future model cannot answer a question about what a customer needs today.

**Try it.** Save a failing task, owner and next review date. Estimate the cost of delay. Do the user interview now even if implementation waits.

[All decisions](#find-a-decision) · [People](voices-index.md)

## Case 21

### Did two research agents independently agree?

[Run the two-reader exercise](../handbook/independent-evidence.md)

**Ethan Mollick** [@emollick · 2026-11-20](https://x.com/emollick/status/2123631539942801732)[81]

> Early fascinating work on how an AI science community would work.

**Ethan Mollick** [@emollick · 2026-11-20](https://x.com/emollick/status/2123632224407048559)[82]

> We don't have enough counterfactuals for how science could be done, after all, there is only one scientific community.

**breadhead** [@Mnbvcxz44111 · 2026-11-20](https://x.com/Mnbvcxz44111/status/2123657420228760014)[83]

> One of the most surprising findings was that one AI could pass specific facts to another without ever writing those facts down.

**ilmAI** [@ilmAI_ · 2026-11-20](https://x.com/ilmAI_/status/2123660457588175243)[84]

> how many 'publicly retracted mistakes' did a human lab catch vs another agent vs the same agent?

**Our reading.** Repeated findings may trace to a shared source or a shared mistake.

**Try it.** Give each reader a separate evidence packet. Ask for the earliest supporting passage. Count common upstream evidence once and preserve negative results.

[All decisions](#find-a-decision) · [People](voices-index.md)

## Case 22

### Where did the saved time go?

[Work through the review-time example](../handbook/review-time.md)

**Ethan Mollick** [@emollick · 2026-11-24](https://x.com/emollick/status/2125098776025080203)[85]

> A secret third point that is not in the paper is that even the most advanced use cases that companies are …

**Ethan Mollick** [@emollick · 2026-11-27](https://x.com/emollick/status/2126345004746707119)[86]

> It may not last for long, but for now you need some level of expertise in a subject to use AI for novel discoveries.

**Ethan Mollick** [@emollick · 2026-11-24](https://x.com/emollick/status/2125098309928812898)[87]

> Two big points from this new Anthropic paper: 1) The most AI value comes from changing the organization 2) There is …

**AI Dev** [@HelgevoldTech · 2026-12-02](https://x.com/HelgevoldTech/status/2128186830621495362)[88]

> I think the headline is that massive productivity gains don’t generalize easily into most real world projects.

**Our reading.** Expert review can move the bottleneck downstream of generation.

**Try it.** Time one case through acceptance. Include corrections and reviewer availability. A faster draft with a later signoff is not a faster delivery.

[All decisions](#find-a-decision) · [People](voices-index.md)

## Case 23

### Can I switch personal agents?

**Ethan Mollick** [@emollick · 2026-11-29](https://x.com/emollick/status/2126883401353544080)[89]

> The personal agents from OpenAI, Google, and Anthropic, as good as they are, are not the main projects of the Labs, …

**Ethan Mollick** [@emollick · 2026-11-29](https://x.com/emollick/status/2126886767760494843)[90]

> Personally, I use Dot and Duet, with Muse running as a backup.

**Jake Mortenson** [@jamortenson · 2026-11-23](https://x.com/jamortenson/status/2124973205169549651)[91]

> Ethan, do you recommend people who use AI for a large number of household tasks + work coding tasks (hit limits …

**Jake Brukhman** [@jbrukh · 2026-12-09](https://x.com/jbrukh/status/2130457713930911966)[92]

> I think most consumers opt for “just works”.

**Our reading.** A familiar interface can conceal dependence on a private store of preferences.

**Try it.** Export a fictional household schedule. Recreate it elsewhere without account access. Check recurring exceptions, not just the next appointment.

[All decisions](#find-a-decision) · [People](voices-index.md)

## Case 24

### Whose preference is this?

**Ethan Mollick** [@emollick · 2026-11-23](https://x.com/emollick/status/2124971840997040163)[93]

> And each model behaves differently as well, so be careful if offered an easy solution to influencing AI preferences.

**Ethan Mollick** [@emollick · 2026-11-23](https://x.com/emollick/status/2124970360445796544)[94]

> But in our research on AI shopping, we discovered that every pattern in agent preferences collapses remarkably easily.

**Peter Steinberger** [@steipete · 2026-12-09](https://x.com/steipete/status/2130723997281403093)[95]

> My agent usually finds and recommends a different vendor and just gets it done.

**Oliver Muellerklein** [@thruechoes · 2026-12-01](https://x.com/thruechoes/status/2127891076887494992)[96]

> problem i have is misattribution pollution …

**Our reading.** An agent may infer a rule from presentation order and later call it yours.

**Try it.** Reverse two fictional vendors and repeat the task. Require a source for each preference. Flag any inferred rule labeled as user policy.

[All decisions](#find-a-decision) · [People](voices-index.md)

## Case 25

### Did the learner understand?

**Ethan Mollick** [@emollick · 2026-11-27](https://x.com/emollick/status/2126142028060795261)[97]

> We have the ability to cheaply provide the equivalent of very good personalized human help in any language to anyone with a cellphone.

**Ethan Mollick** [@emollick · 2026-11-27](https://x.com/emollick/status/2126145634843713846)[98]

> But now we can scale the equivalent!

**Steve Jackman** [@sjeeves · 2026-11-27](https://x.com/sjeeves/status/2126183270669038055)[99]

> I took the Primer's teachback idea and made it for Gemini Skills.

**Ethan Mollick** [@emollick · 2026-11-27](https://x.com/emollick/status/2126147781731480061)[100]

> Ambition is being left to the AI Labs and for-profit startups.

**Our reading.** A plausible simulated lesson can hide a misconception.

**Try it.** Ask the learner to explain a new example without the tutor. Score the explanation against a rubric written before the session.

[All decisions](#find-a-decision) · [People](voices-index.md)

## Case 26

### Which details came from data?

**Andrej Karpathy** [@karpathy · 2026-11-26](https://x.com/karpathy/status/2125779541952246039)[101]

> I asked Claude to populate a Civilization-style game map with real data from the US.

**Yohei** [@yoheinakajima · 2026-11-26](https://x.com/yoheinakajima/status/2125786714455359784)[102]

> awesome! you seem to have 21 of the 199 sim mechanics we found across other sim games at …

**Ethan Mollick** [@emollick · 2026-12-11](https://x.com/emollick/status/2131476060667801840)[103]

> There are little interiors & even skywhales, all conceived of entirely by the AI & done in code.

**Ethan Mollick** [@emollick · 2026-12-12](https://x.com/emollick/status/2131560241426825364)[104]

> prompts, so you can see my incredibly sophisticated approach: build a fantasy town simulator, it should look like a stunning precious …

**Our reading.** A convincing simulation can mix measured inputs with invention.

**Try it.** Pick three visible features. Require a dataset field or an explicit creative label for each. Reject invented geography presented as observation.

[All decisions](#find-a-decision) · [People](voices-index.md)

## Case 27

### Will the benchmark fit my machine?

**Simon Willison** [@simonw · 2026-12-10](https://x.com/simonw/status/2130840885923565868)[105]

> Datasette needs hardly anything, Qwen 4 35B-A3B seems to be using just under 50GB while running a prompt …

**deaglepc** [@DeaglePc · 2026-12-10](https://x.com/DeaglePc/status/2130835852012188142)[106]

> how much RAM does the 35B-A3B need alongside Datasette on a laptop?

**Charlie Marsh** [@charliermarsh · 2026-12-10](https://x.com/charliermarsh/status/2130835595337277510)[107]

> What level of agent are you on? Have you rewritten your allocator in one shot yet?

**Filip Jerzy Pizło** [@filpizlo · 2026-12-10](https://x.com/filpizlo/status/2130850515240304934)[108]

> Vibe-coding a malloc has been on my to-do list.

**Our reading.** Memory use depends on the workload around the model. A clever implementation can fail under ordinary contention.

**Try it.** Replay a small local job alongside its normal companion application. Record peak memory and failures. Do not extrapolate from an idle demo.

[All decisions](#find-a-decision) · [People](voices-index.md)

## Case 28

### Did the model improve or did the tools change?

[Try the four-run comparison](../handbook/model-or-tools.md) · [Worksheet](../practice/model-or-tools.csv)

**Zach Lloyd** [@zachlloydtweets · 2026-12-15](https://x.com/zachlloydtweets/status/2132857929774551472)[109]

> measure performance across models and route accordingly …

**Zach Lloyd** [@zachlloydtweets · 2026-12-13](https://x.com/zachlloydtweets/status/2132158625691078896)[110]

> These are the big problems developers will need to solve in 2027 to let AI coding agents do more of the …

**Dany Stark** [@danystarkq · 2026-12-13](https://x.com/danystarkq/status/2132165357301580083)[111]

> agree on verification first, a reviewer agent that didnt write the code caught most of my fake done claims …

**Alex Volkov** [@altryne · 2026-12-07](https://x.com/altryne/status/2130036352700076484)[112]

> Are the tools part of the original harness or T3?

**Our reading.** A different agent can change the tools a model sees and the checks it runs.

**Try it.** Cross two models with two tool setups on one saved task. Record missing permissions separately. Compare only cells that actually ran.

[All decisions](#find-a-decision) · [People](voices-index.md)

## Case 29

### What counts as productivity?

[Work through the review-time example](../handbook/review-time.md)

**Ethan Mollick** [@emollick · 2026-12-15](https://x.com/emollick/status/2132866483365835141)[113]

> In fields where using AI is the focus, productivity gains can be extreme.

**Ethan Mollick** [@emollick · 2026-12-15](https://x.com/emollick/status/2132867491764572275)[114]

> There is a lot more data in the report that all points in the same direction: AI is massively speeding up …

**Jerason Banes / Architect of Convirgance** [@ClassicGamerTWR · 2026-12-02](https://x.com/ClassicGamerTWR/status/2128096935642902609)[115]

> To be clear: there is NO EVIDENCE that relying on LLM code generation is increasing productivity.

**Jamon** [@jamonholmgren · 2026-11-21](https://x.com/jamonholmgren/status/2124165158797021206)[116]

> I suspect this is going to fall along personality traits more than universal heuristics.

**Our reading.** A team building AI systems and a team shipping reviewed changes may count different units of work.

**Try it.** Compare accepted tasks per reviewer hour over matched weeks. Include reopened tickets. Report the workload before generalizing the result.

[All decisions](#find-a-decision) · [People](voices-index.md)

## Sources

[1] https://x.com/trq212/status/2132202069406994826
[2] https://x.com/poteto/status/2132243920314872156
[3] https://x.com/poteto/status/2132991639727849748
[4] https://x.com/vcoolish/status/2132996655272075271
[5] https://x.com/trq212/status/2127804892097994848
[6] https://x.com/trq212/status/2127804889002566007
[7] https://x.com/zarnab_dev/status/2127809958947561621
[8] https://x.com/petec_19/status/2127806487405707665
[9] https://x.com/poteto/status/2123898792487576021
[10] https://x.com/poteto/status/2130894980352983076
[11] https://x.com/poteto/status/2129624509712138361
[12] https://x.com/poteto/status/2128170764520260001
[13] https://x.com/mattpocockuk/status/2123860812607758629
[14] https://x.com/mattpocockuk/status/2123860597963894965
[15] https://x.com/mattpocockuk/status/2123861012550148104
[16] https://x.com/malefoosterd/status/2124165013023928536
[17] https://x.com/poteto/status/2130042446151045522
[18] https://x.com/zachlloydtweets/status/2128896938829291642
[19] https://x.com/zach_bai/status/2130030482624790637
[20] https://x.com/ZoharEiny/status/2129603322252304652
[21] https://x.com/poteto/status/2127525487660683349
[22] https://x.com/trq212/status/2132210603976782300
[23] https://x.com/theo/status/2128221372392571220
[24] https://x.com/jmarroyo/status/2129673726199284161
[25] https://x.com/trq212/status/2126386932989210714
[26] https://x.com/trq212/status/2126386934918651919
[27] https://x.com/manca1/status/2132866714606194873
[28] https://x.com/fuzz_loop/status/2132873344710021236
[29] https://x.com/simonw/status/2124223349769609407
[30] https://x.com/simonw/status/2124217876777464269
[31] https://x.com/simonw/status/2131497608992678109
[32] https://x.com/emollick/status/2131471744556802165
[33] https://x.com/bcherny/status/2125292098165612585
[34] https://x.com/theo/status/2125708849680384342
[35] https://x.com/theo/status/2124249649947250764
[36] https://x.com/dank_stenty/status/2124302348126245143
[37] https://x.com/bcherny/status/2124961487454384442
[38] https://x.com/bcherny/status/2124961488691740941
[39] https://x.com/h0ick/status/2124989072909189513
[40] https://x.com/nhantrandev96/status/2125110306863300859
[41] https://x.com/hwchase17/status/2130791148344205769
[42] https://x.com/hwchase17/status/2131868348388688226
[43] https://x.com/alexhillman/status/2125590480108802128
[44] https://x.com/etticat/status/2131869615739318466
[45] https://x.com/mattpocockuk/status/2125567797656977783
[46] https://x.com/jason4l5k/status/2125579580048056426
[47] https://x.com/alexhillman/status/2125640180946137239
[48] https://x.com/mattpocockuk/status/2124180407759282627
[49] https://x.com/jxnlco/status/2131467472536781021
[50] https://x.com/jxnlco/status/2131467512302969204
[51] https://x.com/jxnlco/status/2131467509379588455
[52] https://x.com/jxnlco/status/2131467510889447474
[53] https://x.com/steipete/status/2131557701092286643
[54] https://x.com/RhysSullivan/status/2131536602703048843
[55] https://x.com/theo/status/2131572545749160088
[56] https://x.com/imrobertmine/status/2131591437477392465
[57] https://x.com/charliermarsh/status/2132941377189110236
[58] https://x.com/charliermarsh/status/2132942581977723246
[59] https://x.com/atozfg/status/2129630796705353894
[60] https://x.com/jarredsumner/status/2131115038266245306
[61] https://x.com/theo/status/2124367849741545509
[62] https://x.com/theo/status/2123753984569864630
[63] https://x.com/theo/status/2123754193530053110
[64] https://x.com/gsemyong/status/2124387812992794700
[65] https://x.com/steipete/status/2129994391137956216
[66] https://x.com/johansan/status/2130005471470014508
[67] https://x.com/mattpocockuk/status/2124797717834543167
[68] https://x.com/nstrvs/status/2124382714677932267
[69] https://x.com/arvidkahl/status/2130040711286264239
[70] https://x.com/arvidkahl/status/2129978960985383130
[71] https://x.com/thetomweiss/status/2130041101700497705
[72] https://x.com/baz7c8/status/2129985774753919278
[73] https://x.com/arvidkahl/status/2131368232414027900
[74] https://x.com/arvidkahl/status/2130041078740816279
[75] https://x.com/anragya_/status/2131368953457091036
[76] https://x.com/cjaythecreator/status/2131372006654525741
[77] https://x.com/bcherny/status/2133385146942529738
[78] https://x.com/bcherny/status/2124961485801836573
[79] https://x.com/bcherny/status/2133392876956704898
[80] https://x.com/emollick/status/2128680012224385359
[81] https://x.com/emollick/status/2123631539942801732
[82] https://x.com/emollick/status/2123632224407048559
[83] https://x.com/Mnbvcxz44111/status/2123657420228760014
[84] https://x.com/ilmAI_/status/2123660457588175243
[85] https://x.com/emollick/status/2125098776025080203
[86] https://x.com/emollick/status/2126345004746707119
[87] https://x.com/emollick/status/2125098309928812898
[88] https://x.com/HelgevoldTech/status/2128186830621495362
[89] https://x.com/emollick/status/2126883401353544080
[90] https://x.com/emollick/status/2126886767760494843
[91] https://x.com/jamortenson/status/2124973205169549651
[92] https://x.com/jbrukh/status/2130457713930911966
[93] https://x.com/emollick/status/2124971840997040163
[94] https://x.com/emollick/status/2124970360445796544
[95] https://x.com/steipete/status/2130723997281403093
[96] https://x.com/thruechoes/status/2127891076887494992
[97] https://x.com/emollick/status/2126142028060795261
[98] https://x.com/emollick/status/2126145634843713846
[99] https://x.com/sjeeves/status/2126183270669038055
[100] https://x.com/emollick/status/2126147781731480061
[101] https://x.com/karpathy/status/2125779541952246039
[102] https://x.com/yoheinakajima/status/2125786714455359784
[103] https://x.com/emollick/status/2131476060667801840
[104] https://x.com/emollick/status/2131560241426825364
[105] https://x.com/simonw/status/2130840885923565868
[106] https://x.com/DeaglePc/status/2130835852012188142
[107] https://x.com/charliermarsh/status/2130835595337277510
[108] https://x.com/filpizlo/status/2130850515240304934
[109] https://x.com/zachlloydtweets/status/2132857929774551472
[110] https://x.com/zachlloydtweets/status/2132158625691078896
[111] https://x.com/danystarkq/status/2132165357301580083
[112] https://x.com/altryne/status/2130036352700076484
[113] https://x.com/emollick/status/2132866483365835141
[114] https://x.com/emollick/status/2132867491764572275
[115] https://x.com/ClassicGamerTWR/status/2128096935642902609
[116] https://x.com/jamonholmgren/status/2124165158797021206
