## Introduction:

To change the character name displayed during the game in your Discord profile, use `string ExtraChar.getCharacterName(u8 xtrachar)` function.

This function will also automatically display your character's name, along with the number of emeralds collected, so that apart from specifying the name, you don't need anything else.

## Usage example:

Return a `string` with the name to check with your character ID.

```javascript
// Returns the name of active Extra character.
function string ExtraChar.getCharacterName(u8 xtrachar)
{
	// Shadow's check
	if (xtrachar == 0x05)
		return "Shadow"
	
	// Call the base function
	return base.ExtraChar.getCharacterName(xtrachar)
}
```
<figure><img src="https://i.imgur.com/IJG2ZJJ.png" alt=""><figcaption></figcaption></figure>

---

# Force To Update

|        Description: |
| --- |
| Optional special function, for characters, with combinations (partner) support |

**_NOTE:_** This is a special, optional feature. Use only if you know what you're doing.

## Introduction:

You can also force a Discord RPC update for non-Extra characters, but for character partners [[1]](#1), like _Extra Slot Ray_.

To do this, use `bool ExtraChar.RPCManager.checkForceToUpdate()` function.

### Usage example:

Return `true` for the states when the Discord RPC needs to be updated. For example, _Extra Slot Ray_ can be a partner for Sonic, Knuckles, and for _Extra Slot Mighty_.

```javascript
// The function forcibly updates the Discord RPC.
function bool ExtraChar.RPCManager.checkForceToUpdate()
{
	// Only for main game
	if (global.game_mode == 0x8c)
	{
		if (global.characters == CHARS_SONIC_AND_TAILS && (Ray_Partner == 0x01 || Ray_Partner == 0x04))
			return true
		else if ((useKnucklesAndTails || global.characters == CHARS_KNUCKLES_AND_TAILS) && (Ray_Partner == 0x02 || Ray_Partner == 0x04))
			return true
	}
	
	// Call the base function
	return base.ExtraChar.RPCManager.checkForceToUpdate()
}
```

Now, when the RPC is updated for the partner character, we need to specify the name displayed in your profile. Just add the same checks as in the forced update function, for `string ExtraChar.getCharacterName(u8 xtrachar)`, but return the name of your character in combination.

```javascript
// Only for main game
if (global.game_mode == 0x8c)
{
	if (global.characters == CHARS_SONIC_AND_TAILS && (Ray_Partner == 0x01 || Ray_Partner == 0x04))
		return "Sonic & Ray"
	else if ((useKnucklesAndTails || global.characters == CHARS_KNUCKLES_AND_TAILS) && (Ray_Partner == 0x02 || Ray_Partner == 0x04))
		return "Knuckles & Ray"
}
```

### Usage example:

```javascript
// Returns the name of active Extra character.
function string ExtraChar.getCharacterName(u8 xtrachar)
{
	// Ray's check
	if (xtrachar == 0x02) // As active Extra character
		return "Ray"
	
	// Only for main game
	if (global.game_mode == 0x8c) // As Partner character
	{
		if (global.characters == CHARS_SONIC_AND_TAILS && (Ray_Partner == 0x01 || Ray_Partner == 0x04))
			return "Sonic & Ray"
		else if ((useKnucklesAndTails || global.characters == CHARS_KNUCKLES_AND_TAILS) && (Ray_Partner == 0x02 || Ray_Partner == 0x04))
			return "Knuckles & Ray"
	}
	
	// Call the base function
	return base.ExtraChar.getCharacterName(xtrachar)
j
```

<figure><img src="https://i.imgur.com/16R60u1.png" alt=""><figcaption></figcaption></figure>

<a id="1">[1]</a> 
The partner system is not part of the framework at the moment, but it is in the plans for updating in the future.


Custom move
n this section, I'm gonna guide you on how to add a custom ability to your character. We'll do this by giving them a double jump. The final code will be at the bottom of the page.

## Contents

1. [Change the `push` to `true`](#1-change-the-push-to-true)
2. [Add the checks for control lock, competition mode, and when going super/hyper](#2-add-the-checks-for-control-lock-competition-mode-and-when-going-superhyper)
3. [Add the force that'll make your character go up](#3-add-the-force-thatll-make-your-character-go-up)
4. [Add a check for when your underwater](#4-add-a-check-for-when-your-underwater)
5. [The finished code](#5-the-completed-code)

## 1. Change the `push` to `true`
```diff
//@ Original function taken from sonic3air_dev/scripts/maingame/character/character.lemon
function void ExtraChar.pressedJumpInMidAir_charX()
{

-	push(false)
+	push(true) // Change this to 'false' to do one of the base game characters actions
	return
}
```
This makes it so that the ES character doesn't use any of the base game character's moves

## 2. Add the checks for control lock, competition mode, and when going super/hyper
```diff
//@ Original function taken from sonic3air_dev/scripts/maingame/character/character.lemon
function void ExtraChar.pressedJumpInMidAir_charX()
{
+	char.flags &= ~char.flag.CONTROL_LOCK // Removes control lock after rolling then jumping
+#if  STANDALONE
+	// Blocks the ability from being used in competition mode
+	if (competition_mode.active)
+		return
+#else
+	if (Character.performSuperTransformation()) // Here so that your character can still go super
+		return
+#endif
+
	push(true) // Change this to 'false' to do one of the base game characters actions
	return
}
```

## 3. Add the force that'll make your character go up
```diff
//@ Original function taken from sonic3air_dev/scripts/maingame/character/character.lemon
function void ExtraChar.pressedJumpInMidAir_charX()
{
	char.flags &= ~char.flag.CONTROL_LOCK // Remove control lock
#if  STANDALONE
	// Blocks the ability from being used in competition mode
	if (competition_mode.active)
		return
#else
	if (Character.performSuperTransformation()) // Here so that your character can still go super
		return
#endif

+	char.double_jump_state = 1 // Prevents the move from being spamable
+
+	playSound(SFX_JUMP) // Plays the jump sound
+
+	if (super.active)
+		char.velocity.y = -0x680	// Slightly increasing double jump height for Super
+	else
+		char.velocity.y = -0x580
+
+	char.jumping = 0 // Clear this flag to prevent the move from being spamable

	push(true) // Change this to 'false' to do one of the base game characters actions
	return
}
```
If you want to have some difference from Super and Hyper forms, you'd do `super.active == 1` for Super forms and `super.active == 0xff` for Hyper forms. `super.active` means the changes for the super form will apply no mater the form. Tails works similarly, but you'd use `super.active.tails` instead

## 4. Add a check for when your underwater
```diff
//@ Original function taken from sonic3air_dev/scripts/maingame/character/character.lemon
function void ExtraChar.pressedJumpInMidAir_charX()
{
	char.flags &= ~char.flag.CONTROL_LOCK // Remove control lock
#if  STANDALONE
	// Blocks the ability from being used in competition mode
	if (competition_mode.active)
		return
#else
	if (Character.performSuperTransformation()) // Here so that your character can still go super
		return
#endif

	char.double_jump_state = 1 // Prevents the move from being spamable

	playSound(SFX_JUMP) // Plays the jump sound

	if (super.active)
		char.velocity.y = -0x680	// Slightly increasing double jump height for Super
	else
		char.velocity.y = -0x580

+	// Abilities will sometimes need to be nerfed when underwater
+	if (char.flags & char.flag.UNDERWATER)
+		char.velocity.y = char.velocity.y / 2

	char.jumping = 0 // Clear this flag to prevent the move from being spamable

	push(true) // Change this to 'false' to do one of the base game characters actions
	return
}
```

## 5. The completed code
```c++
//@ Original function taken from sonic3air_dev/scripts/maingame/character/character.lemon
function void ExtraChar.pressedJumpInMidAir_charX()
{
	char.flags &= ~char.flag.CONTROL_LOCK // Remove control lock
#if  STANDALONE
	// Blocks the ability from being used in competition mode
	if (competition_mode.active)
		return
#else
	if (Character.performSuperTransformation()) // Here so that your character can still go super
		return
#endif

	char.double_jump_state = 1 // Prevents the move from being spamable

	playSound(SFX_JUMP) // Plays the jump sound

	if (super.active)
		char.velocity.y = -0x680	// Slightly increasing double jump height for Super
	else
		char.velocity.y = -0x580

	// Abilities will sometimes need to be nerfed when underwater
	if (char.flags & char.flag.UNDERWATER)
		char.velocity.y = char.velocity.y / 2

	char.jumping = 0 // Clear this flag to prevent the move from being spamable

	push(true) // Change this to 'false' to do one of the base game characters actions
	return
}

Competition
```
|By default, extra characters are not available for selection in Competition mode, so you need to manually enable it.|
|----------------------------------------------------------------------------------|
<img src="https://i.imgur.com/mnvYac6.png" alt="https://i.imgur.com/mnvYac6.png" width="40px" />  

</aside>

To enable your character for selection in Competition mode, use the `bool ExtraChar.CompetitionMode.isCharacterAvailable(u8 xtrachar)` function.

## Usage example:

Return `true` to check with your character’s ID to enable it for the Competition mode.

```jsx
// Sets the availability status of the character for selection in the Competition menu.
function bool ExtraChar.CompetitionMode.isCharacterAvailable(u8 xtrachar)
{
	// Character check
	if (xtrachar == 0x0X)
		return true
	
	// Call the base function
	return base.ExtraChar.CompetitionMode.isCharacterAvailable(xtrachar)
}
```

---

To set up custom physics for your character, use the `void ExtraChar.CompetitionMode.Character.setupPhysics(u8 xtrachar, u16 speedcap, u16 acceleration, u16 deceleration)` function.

## Usage example:

```cpp
// Sets physics in Competition mode for Extra characters.
function void ExtraChar.CompetitionMode.Character.setupPhysics(u8 xtrachar, u16 speedcap, u16 acceleration, u16 deceleration)
{
	// Character's physics
	if (xtrachar == 0x0X)
	{
		speedcap = 0x04c0
		acceleration = 0x001c
		deceleration = 0x0070
	}

	// Call the base function
	base.ExtraChar.CompetitionMode.Character.setupPhysics(xtrachar, speedcap, acceleration, deceleration)
}
```

## Analysis:

```cpp
// Sets physics in Competition mode for Extra characters.
function void ExtraChar.CompetitionMode.Character.setupPhysics(u8 xtrachar, u16 speedcap, u16 acceleration, u16 deceleration)
{
    // Call the base function
    base.ExtraChar.CompetitionMode.Character.setupPhysics(xtrachar, speedcap, acceleration, deceleration)
}
```

Add this function to your mod with a call to the base function. Then add a check of the variable `xtrachar` equal to the ID of your character. No additional checks are required here, such as which player `A` or `B` chose an extra character, the framework has already taken care of this.

> Also, never return. You only change the values, below, additional calculations occur in the called base function. When you return, your physics will be broken.
> 

Next, let’s analyze variables such as `speedcap`, `acceleration`, and `deceleration`.

`speedcap` is the value corresponding to the maximum running speed of the character. This value increases by two when receiving the *“Speed Boots”* bonus, and decreases by half when *“Slow Boots”*.`acceleration` is the acceleration power of the character. No matter how large the value is set for it, it will always be limited to the `speedcap` value.`deceleration` is the power of slowing down your character.

The more values are set, the greater the effect it will give. Experiment! By default, if you don’t specify physics for your character, Sonic physics will be used.