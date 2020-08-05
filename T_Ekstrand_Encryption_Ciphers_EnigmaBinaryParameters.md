# EnigmaBinaryParameters Class
 

Provide configuration for the Encryption.Ciphers


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Ekstrand.Encryption.Ciphers.EnigmaBinaryParameters<br />
**Namespace:**&nbsp;<a href="N_Ekstrand_Encryption_Ciphers">Ekstrand.Encryption.Ciphers</a><br />**Assembly:**&nbsp;EnigmaBinaryCipher (in EnigmaBinaryCipher.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[SerializableAttribute]
public class EnigmaBinaryParameters : ICipherParameters
```

**VB**<br />
``` VB
<SerializableAttribute>
Public Class EnigmaBinaryParameters
	Implements ICipherParameters
```

**C++**<br />
``` C++
[SerializableAttribute]
public ref class EnigmaBinaryParameters : ICipherParameters
```

**F#**<br />
``` F#
[<SerializableAttribute>]
type EnigmaBinaryParameters =  
    class
        interface ICipherParameters
    end
```

The EnigmaBinaryParameters type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Encryption_Ciphers_EnigmaBinaryParameters__ctor">EnigmaBinaryParameters</a></td><td>
Initializes a new instance of the EnigmaBinaryParameters class.</td></tr></table>&nbsp;
<a href="#enigmabinaryparameters-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Encryption_Ciphers_EnigmaBinaryParameters_CipherController">CipherController</a></td><td>
Gets or sets the cipher controller.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Encryption_Ciphers_EnigmaBinaryParameters_EntryRotor">EntryRotor</a></td><td>
Gets or sets the EntryRotor</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Encryption_Ciphers_EnigmaBinaryParameters_EntryRotorParameters">EntryRotorParameters</a></td><td>
Gets or sets the entry rotor parameters.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Encryption_Ciphers_EnigmaBinaryParameters_Plugboard">Plugboard</a></td><td>
Gets or sets the plugboard.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Encryption_Ciphers_EnigmaBinaryParameters_PlugboardParameters">PlugboardParameters</a></td><td>
Gets or sets the plugboard parameters.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Encryption_Ciphers_EnigmaBinaryParameters_Reflector">Reflector</a></td><td>
Gets or sets the reflector.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Encryption_Ciphers_EnigmaBinaryParameters_ReflectorParameters">ReflectorParameters</a></td><td>
Gets or sets the reflector parameters.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Encryption_Ciphers_EnigmaBinaryParameters_RotorController">RotorController</a></td><td>
Gets or sets the rotor controller.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Encryption_Ciphers_EnigmaBinaryParameters_RotorParameters">RotorParameters</a></td><td>
Gets the rotor parameters collection.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Encryption_Ciphers_EnigmaBinaryParameters_Rotors">Rotors</a></td><td>
Gets the rotor collection</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Encryption_Ciphers_EnigmaBinaryParameters_Turns">Turns</a></td><td>
Gets the turns collection.</td></tr></table>&nbsp;
<a href="#enigmabinaryparameters-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#enigmabinaryparameters-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Ekstrand_Encryption_Ciphers">Ekstrand.Encryption.Ciphers Namespace</a><br /><a href="T_Ekstrand_Encryption_Ciphers_ICipherParameters">Ekstrand.Encryption.Ciphers.ICipherParameters</a><br />