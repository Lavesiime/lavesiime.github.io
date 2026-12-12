# Obscu-Ring..

Consider this my little voice screaming out into the void, here's a random page about a fun little oddity from the mobile version of Sonic 1! This applies to both the original 2013 version, as well as the version in  _Sonic Origins_.

So, in Sonic the Hedgehog 1, the game's penultimate stage is "Scrap Brain Zone" Act 3. Despite its name, however, this stage is more of a Labyrinth Zone Act 4 (which is how it's structered internally, actually!). The main focus right now, however, is how the stage ends...

Namely, as opposed to featuring a Signpost or Animal Capsule like other stages in the game, this level features a special ending of sorts, where Sonic jumps onto some Red Springs, and gets propelled all the way to face off with Robotnik in Final Zone.

<p align="center">
	<br/>
	<img src="media/1-sbz3end.gif"/>
	<br/>
</p>

No act results, just a seamless transition! However.. notice how Sonic goes behind some of the foreground as he goes off the screen? What do you think actually happens to him, during that transition? Let's take a look behind the scenes of this the stage in a level editor, and see if we can find anything..

<p align="center">
	<br/>
	<img src="media/2-sbz3SonLVL.png"/>
	<br/>
</p>

So, after opening this stage in SonLVL-RSDK, we can see that all these Red Springs launch him into a trigger object above the stage. This object, appropriately called "SBZ3 Exit", triggers the screen fade-out and transition that leads into Final Zone. Since the camera bounds can't follow Sonic out of the stage roof, let's go ahead and move the trigger object down.. and while we're at it, let's go ahead and clear up some of the clutter obscuring the foreground, too..

<p align="center">
	<br/>
	<img src="media/2-sbzNoCap.gif"/>
	<br/>
</p>
<br/>
<img src="media/3-sbz3Clean.png"/>
<br/>

Much better! With that out of the way, now we can see just what happens to Sonic once he touches that trigger..

<p align="center">
	<br/>
	<img src="media/4-sbzRing.gif"/>
	<br/>
</p>

Oh! He.. actually becomes a Ring, right as the screen starts fading out! Well, if we're looking for a quick way to make sure the player doesn't do anything as we're fading out.. guess making sure they aren't even a player anymore works!

If we look at the code for this object, located at `Scripts/LZ/SBZ3Exit.txt`, we can see that this isn't just an odd glitch or anything; turning Sonic into a Ring was an intentional move on the developers' part...

```cs
// Check collision with Player 1
BoxCollisionTest(C_TOUCH, object.entityPos, -128, -16, 128, 16, SLOT_PLAYER1, C_BOX, C_BOX, C_BOX, C_BOX)
if checkResult == true
	// If we hit the trigger, turn Player 1 into a ring and remove their input interaction
	player[SLOT_PLAYER1].type = TypeName[Ring]
	player[SLOT_PLAYER1].groupID = TypeName[Blank Object]
	player[SLOT_PLAYER1].controlMode = CONTROLMODE_NONE
	[...]
end if
```

As for why they did this, there could be a handful of reasons. First, as said, it's a sure-fire way to make sure the player doesn't do anything while the screen is fading out. Even if it's unlikely to hit an enemy at this point somehow, it also stops player movement. We wouldn't want Sonic to come landing back down before the screen fully fades out, since he's supposed to be bouncing all the way up to Final Zone. On top of that, this also stops his horizontal movement, so it prevents the camera from sliding a little as we fade out. To play around, let's remove these Ring-conversion lines and then see how the ending plays out..

<p align="center">
	<br/>
	<img src="media/5-sbzNoRing.gif"/>
	<br/>
</p>

As expected, it's not really the craziest thing ever. The camera keeps moving as the screen fades out, but beyond that, it plays out just about the same. It _is_ a bit distracting to have the camera keep moving, but that's not the worst thing ever.

However.. after all that, there is one more situation to keep in mind too:

<p align="center">
	<br/>
	<img src="media/6-sbzTA.gif"/>
	<br/>
</p>

When replaying this stage through Time Attack (whether it be in the mobile version's or _Sonic Origins's_ version), the stage ends with traditional Act Results instead of a special cutscene. As opposed to the normal fade-out in the main game which takes under a second, these Act Results take several seconds to display. During this time where the Act Results are on screen, it would be a shame if Sonic just landed back and continued bouncing around.. speaking of which, let's see what happens when we remove the Ring transformation code again, but now examine the scenario in Time Attack this time..

<p align="center">
	<br/>
	<img src="media/7-sbzTAControl.gif"/>
	<br/>
</p>

Well.. the results speak for themselves. In this case I'm able to continue controlling Sonic, even as the results play out. Even if I wasn't able to control him, he'd still be bouncing up and down on the springs, and being all distracting.. so maybe it's a good thing he gets turned into a Ring, huh?
