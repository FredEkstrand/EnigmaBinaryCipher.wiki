# AbstractTurn.NextTurn Property 
 

Gets or sets the next turn.

**Namespace:**&nbsp;<a href="N_Ekstrand_Encryption_Ciphers">Ekstrand.Encryption.Ciphers</a><br />**Assembly:**&nbsp;EnigmaBinaryCipher (in EnigmaBinaryCipher.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public ITurn NextTurn { get; set; }
```

**VB**<br />
``` VB
Public Property NextTurn As ITurn
	Get
	Set
```

**C++**<br />
``` C++
public:
virtual property ITurn^ NextTurn {
	ITurn^ get () sealed;
	void set (ITurn^ value) sealed;
}
```

**F#**<br />
``` F#
abstract NextTurn : ITurn with get, set
override NextTurn : ITurn with get, set
```


#### Property Value
Type: <a href="T_Ekstrand_Encryption_Ciphers_ITurn">ITurn</a><br />Next Turn object

#### Implements
<a href="P_Ekstrand_Encryption_Ciphers_ITurn_NextTurn">ITurn.NextTurn</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a></td><td>Rotor</td></tr></table>

## See Also


#### Reference
<a href="T_Ekstrand_Encryption_Ciphers_AbstractTurn">AbstractTurn Class</a><br /><a href="N_Ekstrand_Encryption_Ciphers">Ekstrand.Encryption.Ciphers Namespace</a><br />