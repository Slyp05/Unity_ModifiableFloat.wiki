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






