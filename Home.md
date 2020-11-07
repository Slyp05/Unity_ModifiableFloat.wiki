### Description

ModifiableFloat is a custom class intended to mimic a float with the added benefit of being able to modify it concurrently from multiples other classes.

### Why use a ModifiableFloat

Let's say for example that you want to have two MonoBehaviour A and B affecting the value of a Rigidbody gravityScale which start at 1.  
A will increase the gravity by 0.5, and B will multiply the gravity by 2. The intended resulting gravity scale would be:
* if neither A or B is active, 1
* if A only is active, 1.5
* if B only is active, 2
* if both A and B are active, 3

Problem is depending on when you activate and deactivate A and B you may end up with different gravity scale, for example if you were to activate B before A you would end up with a gravityScale of 2.5 (1 * 2 + 0.5) which isn't intended.  
If you then deactivate B you will end up with a gravity of 1.25 (2.5 / 2), etc.


A modifiable float fixes this issue by considering which component made modifications and in which order they should be applied !  
All you would have to do is in a third component (C) do:  
`GetComponent<Rigidbody>().gravityScale = mGravityScale;`  
in A:  
`// activation:  
C.mGravityScale[this] += 0.5f;  
// deactivation:  
--C.mGravityScale[this];`  
and in B:  
`// activation:  
C.mGravityScale[this] *= 2f;  
// deactivation:  
--C.mGravityScale[this];`   

and the result will always be correct independently of when you activate and deactivate A and B

### Content

* ModifiableFloat.cs which define the class
* ModifiableFloatDrawer.cs which define a custom drawer to show a ModifiableFloat in the inspector 

### Usage

TOWRITE

### Known Issues

* Contrary to a float, a ModifiableFloat is a class and is therefore a reference type.
Trying to do:  
`modifiableFloat2 = modifiableFloat1;`  
Won't create a shallow copy of modifiableFloat1 and therefore any change to one of the modifiableFloat will affect the other.  
If you want to duplicate a ModifiableFloat, you should instead do:  
`modifiableFloat2 = new ModifiableFloat(modifiableFloat1);`  

* Also, the drawer doesn't work with null value.
This has the consequence of making ModifiableFloat unusable in a Serialized Array.
I will probably fix this later.

### Author / License

This is all created by Lucas Sarkadi.

It's under a Creative Commons Zero v1.0 Universal licence, meaning it's free to use in any project with no need to ask permission or credits the author.


