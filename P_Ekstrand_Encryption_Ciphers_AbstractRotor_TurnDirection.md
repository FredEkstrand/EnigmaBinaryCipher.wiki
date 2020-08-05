# AbstractRotor.TurnDirection Property 
 

Gets or sets the turn direction.

**Namespace:**&nbsp;<a href="N_Ekstrand_Encryption_Ciphers">Ekstrand.Encryption.Ciphers</a><br />**Assembly:**&nbsp;EnigmaBinaryCipher (in EnigmaBinaryCipher.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public RotorTurnDirection TurnDirection { get; set; }
```

**VB**<br />
``` VB
Public Property TurnDirection As RotorTurnDirection
	Get
	Set
```

**C++**<br />
``` C++
public:
virtual property RotorTurnDirection TurnDirection {
	RotorTurnDirection get () sealed;
	void set (RotorTurnDirection value) sealed;
}
```

**F#**<br />
``` F#
abstract TurnDirection : RotorTurnDirection with get, set
override TurnDirection : RotorTurnDirection with get, set
```


#### Property Value
Type: <a href="T_Ekstrand_Encryption_Ciphers_RotorTurnDirection">RotorTurnDirection</a><br />RotorTurnDirection enum value.

#### Implements
<a href="P_Ekstrand_Encryption_Ciphers_IRotor_TurnDirection">IRotor.TurnDirection</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a></td><td>Can not change end points while in use. You must Reset first.</td></tr></table>

## See Also


#### Reference
<a href="T_Ekstrand_Encryption_Ciphers_AbstractRotor">AbstractRotor Class</a><br /><a href="N_Ekstrand_Encryption_Ciphers">Ekstrand.Encryption.Ciphers Namespace</a><br />