# Description

ModifiableFloat is a custom class intended to mimic a float with the added benefit of being able to modify it concurrently from multiples other classes.

# Why use a ModifiableFloat

Let's say for example that you want to have two MonoBehaviour A and B affecting the value of a Rigidbody gravityScale which start at 1.  
A will increase the scale by 0.5, and B will multiply the scale by 2. The intended resulting gravityScale would be:
* if neither A or B is active, 1
* if A only is active, 1.5
* if B only is active, 2
* if both A and B are active, 3

Problem is depending on when you activate and deactivate A and B you may end up with different gravityScale, for example if you were to activate B before A you would end up with a gravityScale of 2.5 (1 * 2 + 0.5) which isn't intended.  
If you then deactivate B you will end up with a gravityScale of 1.25 (2.5 / 2), etc.


A modifiable float fixes this issue by considering which component made modifications and in which order they should be applied !  
All you would have to do is in a third component (C) do:  
`GetComponent<Rigidbody>().gravityScale = mGravityScale;`  
in A:  
`C.mGravityScale[this] += 0.5f; // activation`  
`--C.mGravityScale[this] // deactivation`  
and in B:  
`C.mGravityScale[this] *= 2f; // activation`  
`--C.mGravityScale[this] // deactivation`  

and the result will always be correct independently of when you activate and deactivate A and B

# Content

* ModifiableFloat.cs which define the class
* ModifiableFloatDrawer.cs which define a custom drawer to show a ModifiableFloat in the inspector 

# How To Use

### Basic Usage
A ModifiableFloat contains a base float, a list of modifiers, and will calculate a float value from them.

You can get/set the base float using **.Base**, and get the computed float using **.Value**.  
You can also implicitly cast a float into a ModifiableFloat (creating a new ModifiableFloat with base set to the float) or implicitly cast a ModifiableFloat into a float (setting the float to be the computed value).  

Modifiers are tied to an object instance and an optional string (useful if you want the same instance to have multiple modifiers).  
This means that trying to apply multiple modifiers with the same object reference and key string will just edit the same modifier to be the last entry.  

You can choose the order of application of modifier, for two modifier with the same order the calculation will be:  
Set then Add/Substract then Multiply/Divide then Modulo then Min/Max and then Custom functions.  

You can create or edit modifiers using methods on the ModifiableFloat instance or using a quick access syntax,  
for example:  
      `mf.Modify_Add(this, "Optionnal Name", 10.5f, 5);`  
  or  `mf[this, "Optionnal Name"].Add(10.5f, 5);`  
  or  `mf[this, "Optionnal Name"] += 10.5f; // no order`  

You can clear all modifiers from a specific object instance by using **.ClearAllMyModifications(**{instance}**)**.  
You may want to do this in a MonoBehaviour:  
`    void OnDisable()`  
    `{`  
        `    modifiableFloat.ClearAllMyModifications(this);`  
    `}`  

### Modifier Types

| Function name | Quick access function | Quick access operator | Description |
| --- | :---: | :---: | --- |
| Modify_Set() | [].Set() | [] = X | Set to X |
| Modify_Add() | [].Add() | [] += X | Add X |
| Modify_Substract() | [].Sub() | [] -= X | Substract X |
| Modify_Multiply() | [].Mul() | [] *= X | Multiply by X |
| Modify_Divide() | [].Div() | [] /= X | Divide by X |
| Modify_Modulo() | [].Mod() | [] %= X | Modulo by X |
| Modify_Minimum() | [].Min() | [] >>= X | Set the value to be at least X |
| Modify_Maximum() | [].Max() | [] <<= X | Set the value to be no more than X |
| Modify_Custom() | [].Cus() | [] \|= Func | Apply a custom function to the value |
| Modify_Clear() | [].Clr() | --[] | Clear the modifier |

### Additional Informations

Reapplying the same exact modifier won't recompute the value. You can therefore spam the same 
modifier every frame.

You can cast the ModifiableFloat into an integer using **.Round**, **.Floor** and **.Ceil**.

You can debug the ModifiableFloat using:  
**.DebugString()**        which will return a string describing how the value was computed  
**.IgnoreModification**   which is a boolean allowing you to ignore all modifiers  
Both accessible with the custom inspector.  

Contrary to a float, a ModifiableFloat is a class and is therefore a reference type.
Trying to do:  
`modifiableFloat2 = modifiableFloat1;`  
Won't create a shallow copy of modifiableFloat1 and therefore any change to one of the ModifiableFloat will affect the other.  
If you want to duplicate a ModifiableFloat, you should instead do:  
`modifiableFloat2 = new ModifiableFloat(modifiableFloat1);`

# Known Issues

* The drawer doesn't work with null value.
This has the consequence of making ModifiableFloat unusable in a Serialized Array.
I will probably fix this later.

# Author / License

This is entirely created by Lucas Sarkadi.

It's under a Creative Commons Zero v1.0 Universal licence, meaning it's free to use in any project with no need to ask permission or credits the author.


