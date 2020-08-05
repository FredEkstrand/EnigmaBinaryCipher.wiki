# AbstractTurn.Rotor Property 
 

Gets or sets the rotor.

**Namespace:**&nbsp;<a href="N_Ekstrand_Encryption_Ciphers">Ekstrand.Encryption.Ciphers</a><br />**Assembly:**&nbsp;EnigmaBinaryCipher (in EnigmaBinaryCipher.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public IRotor Rotor { get; set; }
```

**VB**<br />
``` VB
Public Property Rotor As IRotor
	Get
	Set
```

**C++**<br />
``` C++
public:
virtual property IRotor^ Rotor {
	IRotor^ get () sealed;
	void set (IRotor^ value) sealed;
}
```

**F#**<br />
``` F#
abstract Rotor : IRotor with get, set
override Rotor : IRotor with get, set
```


#### Property Value
Type: <a href="T_Ekstrand_Encryption_Ciphers_IRotor">IRotor</a><br />Rotor object

#### Implements
<a href="P_Ekstrand_Encryption_Ciphers_ITurn_Rotor">ITurn.Rotor</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a></td><td>Rotor</td></tr></table>

## See Also


#### Reference
<a href="T_Ekstrand_Encryption_Ciphers_AbstractTurn">AbstractTurn Class</a><br /><a href="N_Ekstrand_Encryption_Ciphers">Ekstrand.Encryption.Ciphers Namespace</a><br />