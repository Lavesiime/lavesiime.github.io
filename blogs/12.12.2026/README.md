# Just an item..

As a short addendum to [the last entry](../12.11.2026).. did you ever wonder what happens with Player 2 Tails during the transition? For visibility, let's continue using the edited Scrap Brain Zone Act 3 scene, with the trigger object moved inside camera bounds and all the foreground obstructions removed.

<p align="center">
	<br/>
	<img src="media/1-sbzTails.gif"/>
	<br/>
</p>

that's.. horrifying. Tails watches Sonic become a Ring, and then just.. picks him up, like any other Ring. Not even a moment of pause or regret, he just carries on like nothing even happened..

In other words, only Player 1 gets turned into a Ring; Player 2 gets to stay as-is. None of the Time Attack information from the previous post matters here, as both in the mobile version and _Sonic Origins_, partner characters aren't allowed in Time Attack mode.

Once Tails grabs the ring, you may notice that the Rings counter starts to change, too. However, instead of just increasing by 1 after having collected Sonic, it instead cycles from 0 through 5, looping continuously. What you're seeing here is actually the leftovers of Sonic! Er, kind of..

Once Sonic gets collected by Tails, he goes from a "Ring" to a "Ring Sparkle" object. This Ring Sparkle is a fairly simple object, it just animates for a few moments before it disappears. If we look at its code..

```cs
// Update our animation on a 6-frame timer

// Increase our timer by 1
object.timer++

// Is our timer equal to 6?
if object.timer == 6
	// Reser the timer to 0, and proceed to the next frame
	
	object.timer = 0
	object.frame++
	[...]
end if
```

The value we're seeing in the HUD's Rings counter is actually this Ring Sparkle's animation timer! This is because the player's Rings variable and the Ring Sparkle's timer use the same object variable slot - `object.value0`. The HUD simply draws Player 1's `value0` variable, expecting it to be Player 1's Rings. However, since Player 1 is a Ring Sparkle at this point, that means we show the sparkle's animation timer on the HUD instead.

Astute readers may have noticed that the code above only checks if `object.timer` is _equal_ to 6 in order to progress to the next frame of the animation. In other words, if the timer is greater than 6 in the first place, it'll just keep increasing endlessly without ever moving onto the next phase.. and you can actually observe this in-game, too! If Sonic has 6 Rings or more as he jumps into Final Zone and Tails collects him, then you'll see how the HUD's Rings just keep going up, instead of cycling through the usual 0-5 range.

<p align="center">
	<br/>
	<img src="media/2-sbzNoCap.gif"/>
	<br/>
</p>

As an aside, this behaviour can actually be observed [during a normal playthrough](https://youtu.be/fPq8S4Dk-hU?t=2829)! It's hard to notice and only happens if Tails is quick enough to follow Sonic onto the Springs as he leaves, but you can hear the Ring chime as Tails collects Sonic, as well as notice how the HUD's Rings counter rapidly increases after the Ring chime.
