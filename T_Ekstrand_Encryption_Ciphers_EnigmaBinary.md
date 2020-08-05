# EnigmaBinary Class
 

Enigma Binary


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Ekstrand.Encryption.Ciphers.EnigmaBinary<br />
**Namespace:**&nbsp;<a href="N_Ekstrand_Encryption_Ciphers">Ekstrand.Encryption.Ciphers</a><br />**Assembly:**&nbsp;EnigmaBinaryCipher (in EnigmaBinaryCipher.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[SerializableAttribute]
public class EnigmaBinary : IStreamCipher
```

**VB**<br />
``` VB
<SerializableAttribute>
Public Class EnigmaBinary
	Implements IStreamCipher
```

**C++**<br />
``` C++
[SerializableAttribute]
public ref class EnigmaBinary : IStreamCipher
```

**F#**<br />
``` F#
[<SerializableAttribute>]
type EnigmaBinary =  
    class
        interface IStreamCipher
    end
```

The EnigmaBinary type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Encryption_Ciphers_EnigmaBinary__ctor">EnigmaBinary</a></td><td>
Initializes a new instance of the EnigmaBinary class.</td></tr></table>&nbsp;
<a href="#enigmabinary-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Encryption_Ciphers_EnigmaBinary_AlgorithmName">AlgorithmName</a></td><td>
Gets the name of the algorithm.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Encryption_Ciphers_EnigmaBinary_CipherController">CipherController</a></td><td>
Gets or sets the cipher controller.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Encryption_Ciphers_EnigmaBinary_EntryRotor">EntryRotor</a></td><td>
Gets or sets the entry rotor.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Encryption_Ciphers_EnigmaBinary_IsPartialBlockOkay">IsPartialBlockOkay</a></td><td>
Indicates whether this cipher can handle partial blocks.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Encryption_Ciphers_EnigmaBinary_Plugboard">Plugboard</a></td><td>
Gets or sets the plugboard.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Encryption_Ciphers_EnigmaBinary_Reflector">Reflector</a></td><td>
Gets or sets the reflector.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Encryption_Ciphers_EnigmaBinary_RotorController">RotorController</a></td><td>
Gets or sets the rotor controller.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Encryption_Ciphers_EnigmaBinary_Rotors">Rotors</a></td><td>
Gets the rotor collection.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Encryption_Ciphers_EnigmaBinary_Turns">Turns</a></td><td>
Gets the turn collection.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Encryption_Ciphers_EnigmaBinary_Version">Version</a></td><td>
Gets the version.</td></tr></table>&nbsp;
<a href="#enigmabinary-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Encryption_Ciphers_EnigmaBinary_Init">Init</a></td><td>
Initialize the cipher.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Encryption_Ciphers_EnigmaBinary_ProcessBytes">ProcessBytes</a></td><td>
Process a block of bytes from `input` putting the result into `output`.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Encryption_Ciphers_EnigmaBinary_Reset">Reset</a></td><td>
Reset the cipher to the same state as it was after the last init (if there was one).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Encryption_Ciphers_EnigmaBinary_ReturnByte">ReturnByte</a></td><td>
encrypt/decrypt a single byte returning the result.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Encryption_Ciphers_EnigmaBinary_ReturnConfiguration">ReturnConfiguration</a></td><td>
Returns the current configuration of the EnigmaBinary</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#enigmabinary-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_Ekstrand_Encryption_Ciphers_EnigmaBinary_m_SettingsInUse">m_SettingsInUse</a></td><td>
Guard from changing settings while in use. Force user to use reset.</td></tr></table>&nbsp;
<a href="#enigmabinary-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Ekstrand_Encryption_Ciphers">Ekstrand.Encryption.Ciphers Namespace</a><br /><a href="T_Ekstrand_Encryption_Ciphers_IStreamCipher">Ekstrand.Encryption.Ciphers.IStreamCipher</a><br />