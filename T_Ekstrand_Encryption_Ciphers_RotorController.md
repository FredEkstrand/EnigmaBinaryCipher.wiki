# RotorController Class
 

Defines RotorControler operations.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_Ekstrand_Encryption_Ciphers_AbstractRotorController">Ekstrand.Encryption.Ciphers.AbstractRotorController</a><br />&nbsp;&nbsp;&nbsp;&nbsp;Ekstrand.Encryption.Ciphers.RotorController<br />
**Namespace:**&nbsp;<a href="N_Ekstrand_Encryption_Ciphers">Ekstrand.Encryption.Ciphers</a><br />**Assembly:**&nbsp;EnigmaBinaryCipher (in EnigmaBinaryCipher.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[SerializableAttribute]
public class RotorController : AbstractRotorController
```

**VB**<br />
``` VB
<SerializableAttribute>
Public Class RotorController
	Inherits AbstractRotorController
```

**C++**<br />
``` C++
[SerializableAttribute]
public ref class RotorController : public AbstractRotorController
```

**F#**<br />
``` F#
[<SerializableAttribute>]
type RotorController =  
    class
        inherit AbstractRotorController
    end
```

The RotorController type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Encryption_Ciphers_RotorController__ctor">RotorController</a></td><td>
Initializes a new instance of the RotorController class.</td></tr></table>&nbsp;
<a href="#rotorcontroller-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Encryption_Ciphers_AbstractRotorController_EntryRotor">EntryRotor</a></td><td>
Gets or sets the entry rotor.
 (Inherited from <a href="T_Ekstrand_Encryption_Ciphers_AbstractRotorController">AbstractRotorController</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Encryption_Ciphers_AbstractRotorController_Reflector">Reflector</a></td><td>
Gets or sets the reflector.
 (Inherited from <a href="T_Ekstrand_Encryption_Ciphers_AbstractRotorController">AbstractRotorController</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Encryption_Ciphers_AbstractRotorController_Rotors">Rotors</a></td><td>
Gets the collection of rotors
 (Inherited from <a href="T_Ekstrand_Encryption_Ciphers_AbstractRotorController">AbstractRotorController</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Encryption_Ciphers_AbstractRotorController_Turns">Turns</a></td><td>
Gets or sets the turns.
 (Inherited from <a href="T_Ekstrand_Encryption_Ciphers_AbstractRotorController">AbstractRotorController</a>.)</td></tr></table>&nbsp;
<a href="#rotorcontroller-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Encryption_Ciphers_RotorController_Clear">Clear</a></td><td>
Clears all settings for this controller
 (Overrides <a href="M_Ekstrand_Encryption_Ciphers_AbstractRotorController_Clear">AbstractRotorController.Clear()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Encryption_Ciphers_RotorController_Initialize">Initialize</a></td><td>
Initializer this instance.
 (Overrides <a href="M_Ekstrand_Encryption_Ciphers_AbstractRotorController_Initialize">AbstractRotorController.Initialize()</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Encryption_Ciphers_RotorController_ProcessByte">ProcessByte</a></td><td>
Encoding/Decoding of byte.
 (Overrides <a href="M_Ekstrand_Encryption_Ciphers_AbstractRotorController_ProcessByte">AbstractRotorController.ProcessByte(Byte, Boolean)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Encryption_Ciphers_RotorController_Reset">Reset</a></td><td>
Resets its components back to their start state.
 (Overrides <a href="M_Ekstrand_Encryption_Ciphers_AbstractRotorController_Reset">AbstractRotorController.Reset()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#rotorcontroller-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_Ekstrand_Encryption_Ciphers_AbstractRotorController_m_Initialized">m_Initialized</a></td><td> (Inherited from <a href="T_Ekstrand_Encryption_Ciphers_AbstractRotorController">AbstractRotorController</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_Ekstrand_Encryption_Ciphers_AbstractRotorController_m_Rotors">m_Rotors</a></td><td>
The rotor collection
 (Inherited from <a href="T_Ekstrand_Encryption_Ciphers_AbstractRotorController">AbstractRotorController</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_Ekstrand_Encryption_Ciphers_AbstractRotorController_m_Turns">m_Turns</a></td><td>
The turn collection
 (Inherited from <a href="T_Ekstrand_Encryption_Ciphers_AbstractRotorController">AbstractRotorController</a>.)</td></tr></table>&nbsp;
<a href="#rotorcontroller-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Ekstrand_Encryption_Ciphers">Ekstrand.Encryption.Ciphers Namespace</a><br /><a href="T_Ekstrand_Encryption_Ciphers_AbstractRotorController">Ekstrand.Encryption.Ciphers.AbstractRotorController</a><br />