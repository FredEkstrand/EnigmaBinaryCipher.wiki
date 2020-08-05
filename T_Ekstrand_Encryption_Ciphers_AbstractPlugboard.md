# AbstractPlugboard Class
 

Abstract base class defining common operations.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Ekstrand.Encryption.Ciphers.AbstractPlugboard<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Ekstrand_Encryption_Ciphers_Plugboard">Ekstrand.Encryption.Ciphers.Plugboard</a><br />
**Namespace:**&nbsp;<a href="N_Ekstrand_Encryption_Ciphers">Ekstrand.Encryption.Ciphers</a><br />**Assembly:**&nbsp;EnigmaBinaryCipher (in EnigmaBinaryCipher.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[SerializableAttribute]
public abstract class AbstractPlugboard : IPlugboard
```

**VB**<br />
``` VB
<SerializableAttribute>
Public MustInherit Class AbstractPlugboard
	Implements IPlugboard
```

**C++**<br />
``` C++
[SerializableAttribute]
public ref class AbstractPlugboard abstract : IPlugboard
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SerializableAttribute>]
type AbstractPlugboard =  
    class
        interface IPlugboard
    end
```

The AbstractPlugboard type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Encryption_Ciphers_AbstractPlugboard_TranspositionSet">TranspositionSet</a></td><td>
Gets or sets the transposition set.</td></tr></table>&nbsp;
<a href="#abstractplugboard-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Encryption_Ciphers_AbstractPlugboard_Clear">Clear</a></td><td>
Clears all settings</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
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
Populates the translation points.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Encryption_Ciphers_AbstractPlugboard_Reset">Reset</a></td><td>
Resets back to its start state.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Encryption_Ciphers_AbstractPlugboard_Transpose">Transpose</a></td><td>
Transposes the specified value.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Ekstrand_Encryption_Ciphers_AbstractPlugboard_ValidateTranslationPoints">ValidateTranslationPoints</a></td><td>
Validates the Translation points.</td></tr></table>&nbsp;
<a href="#abstractplugboard-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected field](media/protfield.gif "Protected field")![Static member](media/static.gif "Static member")</td><td><a href="F_Ekstrand_Encryption_Ciphers_AbstractPlugboard_DUPLICATE_SIDE_A_ENDPOINTS">DUPLICATE_SIDE_A_ENDPOINTS</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")![Static member](media/static.gif "Static member")</td><td><a href="F_Ekstrand_Encryption_Ciphers_AbstractPlugboard_DUPLICATE_SIDE_B_ENDPOINTS">DUPLICATE_SIDE_B_ENDPOINTS</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_Ekstrand_Encryption_Ciphers_AbstractPlugboard_m_SettingsInUse">m_SettingsInUse</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_Ekstrand_Encryption_Ciphers_AbstractPlugboard_m_Translation">m_Translation</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")![Static member](media/static.gif "Static member")</td><td><a href="F_Ekstrand_Encryption_Ciphers_AbstractPlugboard_MINIMUM_TRANSPOSITION_SIZE">MINIMUM_TRANSPOSITION_SIZE</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")![Static member](media/static.gif "Static member")</td><td><a href="F_Ekstrand_Encryption_Ciphers_AbstractPlugboard_TRANSPOSITION_SIZE">TRANSPOSITION_SIZE</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")![Static member](media/static.gif "Static member")</td><td><a href="F_Ekstrand_Encryption_Ciphers_AbstractPlugboard_TRANSPOSITIONERR">TRANSPOSITIONERR</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")![Static member](media/static.gif "Static member")</td><td><a href="F_Ekstrand_Encryption_Ciphers_AbstractPlugboard_TRANSPOSITIONSET_NULL">TRANSPOSITIONSET_NULL</a></td><td /></tr></table>&nbsp;
<a href="#abstractplugboard-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Ekstrand_Encryption_Ciphers">Ekstrand.Encryption.Ciphers Namespace</a><br /><a href="T_Ekstrand_Encryption_Ciphers_IPlugboard">Ekstrand.Encryption.Ciphers.IPlugboard</a><br />