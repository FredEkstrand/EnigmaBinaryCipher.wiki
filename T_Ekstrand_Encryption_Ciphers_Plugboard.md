# Plugboard Class
 

Defines Plugboard operations.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_Ekstrand_Encryption_Ciphers_AbstractPlugboard">Ekstrand.Encryption.Ciphers.AbstractPlugboard</a><br />&nbsp;&nbsp;&nbsp;&nbsp;Ekstrand.Encryption.Ciphers.Plugboard<br />
**Namespace:**&nbsp;<a href="N_Ekstrand_Encryption_Ciphers">Ekstrand.Encryption.Ciphers</a><br />**Assembly:**&nbsp;EnigmaBinaryCipher (in EnigmaBinaryCipher.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[SerializableAttribute]
public class Plugboard : AbstractPlugboard
```

**VB**<br />
``` VB
<SerializableAttribute>
Public Class Plugboard
	Inherits AbstractPlugboard
```

**C++**<br />
``` C++
[SerializableAttribute]
public ref class Plugboard : public AbstractPlugboard
```

**F#**<br />
``` F#
[<SerializableAttribute>]
type Plugboard =  
    class
        inherit AbstractPlugboard
    end
```

The Plugboard type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Encryption_Ciphers_Plugboard__ctor">Plugboard()</a></td><td>
Initializes a new instance of the Plugboard class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Encryption_Ciphers_Plugboard__ctor_1">Plugboard(EndPointPair(Byte, Byte)[])</a></td><td>
Initializes a new instance of the Plugboard class.</td></tr></table>&nbsp;
<a href="#plugboard-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Encryption_Ciphers_AbstractPlugboard_TranspositionSet">TranspositionSet</a></td><td>
Gets or sets the transposition set.
 (Inherited from <a href="T_Ekstrand_Encryption_Ciphers_AbstractPlugboard">AbstractPlugboard</a>.)</td></tr></table>&nbsp;
<a href="#plugboard-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Encryption_Ciphers_Plugboard_Clear">Clear</a></td><td>
Clears all settings
 (Overrides <a href="M_Ekstrand_Encryption_Ciphers_AbstractPlugboard_Clear">AbstractPlugboard.Clear()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Ekstrand_Encryption_Ciphers_AbstractPlugboard_PopulateTransulationPoints">PopulateTransulationPoints</a></td><td>
Populates the translation points.
 (Inherited from <a href="T_Ekstrand_Encryption_Ciphers_AbstractPlugboard">AbstractPlugboard</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Encryption_Ciphers_AbstractPlugboard_Reset">Reset</a></td><td>
Resets back to its start state.
 (Inherited from <a href="T_Ekstrand_Encryption_Ciphers_AbstractPlugboard">AbstractPlugboard</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Encryption_Ciphers_Plugboard_Transpose">Transpose</a></td><td>
Transposes the specified value.
 (Overrides <a href="M_Ekstrand_Encryption_Ciphers_AbstractPlugboard_Transpose">AbstractPlugboard.Transpose(Byte)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Ekstrand_Encryption_Ciphers_AbstractPlugboard_ValidateTranslationPoints">ValidateTranslationPoints</a></td><td>
Validates the Translation points.
 (Inherited from <a href="T_Ekstrand_Encryption_Ciphers_AbstractPlugboard">AbstractPlugboard</a>.)</td></tr></table>&nbsp;
<a href="#plugboard-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_Ekstrand_Encryption_Ciphers_AbstractPlugboard_m_SettingsInUse">m_SettingsInUse</a></td><td> (Inherited from <a href="T_Ekstrand_Encryption_Ciphers_AbstractPlugboard">AbstractPlugboard</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_Ekstrand_Encryption_Ciphers_AbstractPlugboard_m_Translation">m_Translation</a></td><td> (Inherited from <a href="T_Ekstrand_Encryption_Ciphers_AbstractPlugboard">AbstractPlugboard</a>.)</td></tr></table>&nbsp;
<a href="#plugboard-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Ekstrand_Encryption_Ciphers">Ekstrand.Encryption.Ciphers Namespace</a><br /><a href="T_Ekstrand_Encryption_Ciphers_AbstractPlugboard">Ekstrand.Encryption.Ciphers.AbstractPlugboard</a><br />