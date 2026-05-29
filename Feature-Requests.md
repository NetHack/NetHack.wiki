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

359. ### Rename the Scroll of Genocide to something else
[webbedspace](https://github.com/webbedspace)
opened [on Jun 11, 2020](https://github.com/NetHack/NetHack/issues/359#issue-637110008)

This choice of word has existed in the game for decades, since Jay Fenlason's Hack 1.0 circa 1985, and gone essentially entirely unquestioned. It was never a good or ethical name, and it should never have been chosen. Genocide is not and never was a distant historical nightmare: it is happening now, throughout the world, in Myanmar, in India, in China, in the United States, in my home of Australia, and many other nations I could list. It is not "merely" systemic and deliberate mass-murder, as this game object depicts, but state-enacted systemic destruction, neglect and suppression of entire schools of culture, science, literature, truth, of everything that makes us human. It is a crime against all humanity, and should never be presented as a tool, or a toy, in any game or narrative setting, fantasy or otherwise.

I'm not bothering to suggest that the scroll's effect itself be removed, as I believe the scroll represents genocide in such a reductionist, sickeningly absurd fashion that it otherwise wouldn't be legible as genocide without the word itself providing a forced preconception - and also because I believe the weight of unthinking historical inertial will act against such a request. I also don't care what alternative name you choose – though I'll remark that since this scroll very specifically affects classes of monsters, and there are many scrolls of the form " monster", something like "delete class" or "erase class" could come to mind.

I (Leon Arnott) am not new to NetHack or its codebase, and have made very minor contributions throughout the 00's that have merited my name's listing in the Guidebook, so rest assured this is not a request made by a genuine outsider with no visible good faith.

Finally, I would like to pre-emptively respond to the anticipated response that NetHack is a game replete with criminal and disgusting acts presented humorously, juxtaposed with the player's own frequent comical demise. Yes, I am aware of the game's overall tone, but in my eyes if you can't see the vast chasm of weight and importance separating cannibalism, non-consensual sex, animal cruelty, and so forth from the act of genocide, then I deeply question your sincere motivation to developing and stewarding an entertainment product for humans.
https://github.com/NetHack/NetHack/issues/359


