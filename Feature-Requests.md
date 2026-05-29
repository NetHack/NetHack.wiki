146. ### Suggestion for Medusa
[Xaleth](https://github.com/Xaleth)
 opened [on Oct 19, 2018](https://github.com/NetHack/NetHack/issues/146#issue-371942443)

Since Medusa is said to be a Gorgon, she is a winged creature with venomous snakes crawling in her head. I don't think NetHack has that, so I suggest that there be water mocassins on her head and around her (she can be bald if water mocassins are genocided and the game produces a message saying "You have a strange feeling that Medusa doesn't look right." or something like that). Also she can be a flying creature like crows and/or ravens on the same level.
https://github.com/NetHack/NetHack/issues/146

208. ### autosave (and quit) each N turns.
[ostrosablin](https://github.com/ostrosablin)
opened [on Aug 6, 2019](https://github.com/NetHack/NetHack/issues/208#issue-477273562)

I propose to add a new option with a parameter, such as:
`OPTIONS=autosave:500`
Probably, the most logical and simple way to implement this is as a countdown timer. When game is launched, autosave option value becomes a turn countdown until save-and-quit. Then, when turn countdown reaches 0 - game waits for a safe opportunity to save (that is, when game is not mid-turn and saving won't cancel an important prompt) and then automatically does save-and-quit. Such feature won't require any changes to save format and would be very useful.
https://github.com/NetHack/NetHack/issues/208

296. ### Wishable Non-Artifact Permalight
[Vivit-R](https://github.com/Vivit-R)
opened [on Feb 4, 2020](https://github.com/NetHack/NetHack/issues/296#issue-560124619)

Currently, the only forms of permanent light are magic lamps and Sunsword. As a source of wishes, magic lamps cannot be wished for, and Sunsword is an artifact with a chance to blast you. Astral vision provides a similar effect, but is only obtainable from a quest artifact. But a simple permanent light source hardly seems like an unreasonable wish.

IMO, SlashEM's magic candle is a very elegant solution. Perhaps add that?
https://github.com/NetHack/NetHack/issues/296

310. ### Add Weight column to inventory screen
[koolraap](https://github.com/koolraap)
opened [on Mar 1, 2020](https://github.com/NetHack/NetHack/issues/310#issue-573532920)

I'd like to add an option to have a weight column on the inventory screen. I implemented this ages ago in a long-lost branch, I'm happy to do so again if the PR will get accepted.

My rationale is it's nuts not knowing what weighs what, your character must know, why not have some hints? Especially when encumbered, it'd be nice knowing which suit of armor weighs the most.

I'll make it optional, off by default. My lost code didn't account for hallucination, I guess it should.

Any thoughts?
https://github.com/NetHack/NetHack/issues/310

