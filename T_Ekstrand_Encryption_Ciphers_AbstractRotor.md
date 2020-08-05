# AbstractRotor Class
 

Abstract base class defining common operations.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Ekstrand.Encryption.Ciphers.AbstractRotor<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Ekstrand_Encryption_Ciphers_EntryRotor">Ekstrand.Encryption.Ciphers.EntryRotor</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Ekstrand_Encryption_Ciphers_Reflector">Ekstrand.Encryption.Ciphers.Reflector</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Ekstrand_Encryption_Ciphers_Rotor">Ekstrand.Encryption.Ciphers.Rotor</a><br />
**Namespace:**&nbsp;<a href="N_Ekstrand_Encryption_Ciphers">Ekstrand.Encryption.Ciphers</a><br />**Assembly:**&nbsp;EnigmaBinaryCipher (in EnigmaBinaryCipher.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[SerializableAttribute]
public abstract class AbstractRotor : IRotor
```

**VB**<br />
``` VB
<SerializableAttribute>
Public MustInherit Class AbstractRotor
	Implements IRotor
```

**C++**<br />
``` C++
[SerializableAttribute]
public ref class AbstractRotor abstract : IRotor
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SerializableAttribute>]
type AbstractRotor =  
    class
        interface IRotor
    end
```

The AbstractRotor type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Encryption_Ciphers_AbstractRotor_Cycled">Cycled</a></td><td>
Gets a value indicating whether this <a href="T_Ekstrand_Encryption_Ciphers_IRotor">IRotor</a> has cycled.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Encryption_Ciphers_AbstractRotor_Incrementation">Incrementation</a></td><td>
Gets or Sets the incrementation of the rotor.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Encryption_Ciphers_AbstractRotor_NextRotor">NextRotor</a></td><td>
Gets or sets the next rotor.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Encryption_Ciphers_AbstractRotor_Position">Position</a></td><td>
Gets the current position of the rotor.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Encryption_Ciphers_AbstractRotor_StartPosition">StartPosition</a></td><td>
Gets or sets the start position.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Encryption_Ciphers_AbstractRotor_SubstitutionSet">SubstitutionSet</a></td><td>
Gets or sets the substitution set.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Encryption_Ciphers_AbstractRotor_TurnDirection">TurnDirection</a></td><td>
Gets or sets the turn direction.</td></tr></table>&nbsp;
<a href="#abstractrotor-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Encryption_Ciphers_AbstractRotor_Clear">Clear</a></td><td>
Clear all settings</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Ekstrand_Encryption_Ciphers_AbstractRotor_HasCycled">HasCycled</a></td><td>
Determines whether this instance has cycled.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Ekstrand_Encryption_Ciphers_AbstractRotor_PopulateTransulationPoints">PopulateTransulationPoints</a></td><td>
Populates the Translation points.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Encryption_Ciphers_AbstractRotor_ProcessByte">ProcessByte</a></td><td>
Encode/Decode byte</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Encryption_Ciphers_AbstractRotor_Reset">Reset</a></td><td>
Resets back to its start state.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Encryption_Ciphers_AbstractRotor_Turn">Turn</a></td><td>
Turn a rotor</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Ekstrand_Encryption_Ciphers_AbstractRotor_ValidateTransulationPoints">ValidateTransulationPoints</a></td><td>
Validates the Translation points.</td></tr></table>&nbsp;
<a href="#abstractrotor-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected field](media/protfield.gif "Protected field")![Static member](media/static.gif "Static member")</td><td><a href="F_Ekstrand_Encryption_Ciphers_AbstractRotor_ARRAYSIZENOT256">ARRAYSIZENOT256</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")![Static member](media/static.gif "Static member")</td><td><a href="F_Ekstrand_Encryption_Ciphers_AbstractRotor_DUPLICATE_SIDE_A_ENDPOINTS">DUPLICATE_SIDE_A_ENDPOINTS</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")![Static member](media/static.gif "Static member")</td><td><a href="F_Ekstrand_Encryption_Ciphers_AbstractRotor_DUPLICATE_SIDE_B_ENDPOINTS">DUPLICATE_SIDE_B_ENDPOINTS</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")![Static member](media/static.gif "Static member")</td><td><a href="F_Ekstrand_Encryption_Ciphers_AbstractRotor_ELEMENT_SIZE">ELEMENT_SIZE</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")![Static member](media/static.gif "Static member")</td><td><a href="F_Ekstrand_Encryption_Ciphers_AbstractRotor_INCREMENTATION">INCREMENTATION</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")![Static member](media/static.gif "Static member")</td><td><a href="F_Ekstrand_Encryption_Ciphers_AbstractRotor_INCREMENTATION_VALUE">INCREMENTATION_VALUE</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")![Static member](media/static.gif "Static member")</td><td><a href="F_Ekstrand_Encryption_Ciphers_AbstractRotor_LAST_POSITION">LAST_POSITION</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_Ekstrand_Encryption_Ciphers_AbstractRotor_m_LstPosition">m_LstPosition</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_Ekstrand_Encryption_Ciphers_AbstractRotor_m_SettingsInUse">m_SettingsInUse</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_Ekstrand_Encryption_Ciphers_AbstractRotor_m_Translation">m_Translation</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")![Static member](media/static.gif "Static member")</td><td><a href="F_Ekstrand_Encryption_Ciphers_AbstractRotor_START_POSITION">START_POSITION</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")![Static member](media/static.gif "Static member")</td><td><a href="F_Ekstrand_Encryption_Ciphers_AbstractRotor_STARTPOINT_VALUE">STARTPOINT_VALUE</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")![Static member](media/static.gif "Static member")</td><td><a href="F_Ekstrand_Encryption_Ciphers_AbstractRotor_SUBSTITUTIONSET_NULL">SUBSTITUTIONSET_NULL</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")![Static member](media/static.gif "Static member")</td><td><a href="F_Ekstrand_Encryption_Ciphers_AbstractRotor_SUBSTITUTIONSETERR">SUBSTITUTIONSETERR</a></td><td /></tr></table>&nbsp;
<a href="#abstractrotor-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Ekstrand_Encryption_Ciphers">Ekstrand.Encryption.Ciphers Namespace</a><br /><a href="T_Ekstrand_Encryption_Ciphers_IRotor">Ekstrand.Encryption.Ciphers.IRotor</a><br />