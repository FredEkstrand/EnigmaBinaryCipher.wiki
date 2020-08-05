# IRotor Interface
 

Defines methods for Rotor operations

**Namespace:**&nbsp;<a href="N_Ekstrand_Encryption_Ciphers">Ekstrand.Encryption.Ciphers</a><br />**Assembly:**&nbsp;EnigmaBinaryCipher (in EnigmaBinaryCipher.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public interface IRotor
```

**VB**<br />
``` VB
Public Interface IRotor
```

**C++**<br />
``` C++
public interface class IRotor
```

**F#**<br />
``` F#
type IRotor =  interface end
```

The IRotor type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Encryption_Ciphers_IRotor_Cycled">Cycled</a></td><td>
Gets a value indicating whether this IRotor is cycled.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Encryption_Ciphers_IRotor_Incrementation">Incrementation</a></td><td>
Gets the incrementation.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Encryption_Ciphers_IRotor_NextRotor">NextRotor</a></td><td>
Gets or sets the next rotor.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Encryption_Ciphers_IRotor_Position">Position</a></td><td>
Gets current position of the rotor.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Encryption_Ciphers_IRotor_StartPosition">StartPosition</a></td><td>
Gets or sets the start position.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Encryption_Ciphers_IRotor_SubstitutionSet">SubstitutionSet</a></td><td>
Gets or sets the substitution set.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Encryption_Ciphers_IRotor_TurnDirection">TurnDirection</a></td><td>
Gets or sets the turn direction.</td></tr></table>&nbsp;
<a href="#irotor-interface">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Encryption_Ciphers_IRotor_Clear">Clear</a></td><td>
Clear all settings</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Encryption_Ciphers_IRotor_ProcessByte">ProcessByte</a></td><td>
Encode/Decode byte</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Encryption_Ciphers_IRotor_Reset">Reset</a></td><td>
Resets back to its start state.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Encryption_Ciphers_IRotor_Turn">Turn</a></td><td>
Turn a rotor</td></tr></table>&nbsp;
<a href="#irotor-interface">Back to Top</a>

## See Also


#### Reference
<a href="N_Ekstrand_Encryption_Ciphers">Ekstrand.Encryption.Ciphers Namespace</a><br />