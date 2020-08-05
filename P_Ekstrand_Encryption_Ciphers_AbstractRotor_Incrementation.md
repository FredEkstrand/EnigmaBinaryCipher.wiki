# AbstractRotor.Incrementation Property 
 

Gets or Sets the incrementation of the rotor.

**Namespace:**&nbsp;<a href="N_Ekstrand_Encryption_Ciphers">Ekstrand.Encryption.Ciphers</a><br />**Assembly:**&nbsp;EnigmaBinaryCipher (in EnigmaBinaryCipher.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public virtual int Incrementation { get; set; }
```

**VB**<br />
``` VB
Public Overridable Property Incrementation As Integer
	Get
	Set
```

**C++**<br />
``` C++
public:
virtual property int Incrementation {
	int get ();
	void set (int value);
}
```

**F#**<br />
``` F#
abstract Incrementation : int with get, set
override Incrementation : int with get, set
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />The incrementation.

#### Implements
<a href="P_Ekstrand_Encryption_Ciphers_IRotor_Incrementation">IRotor.Incrementation</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a></td><td>Can not change end points while in use. You must Reset first.</td></tr></table>

## See Also


#### Reference
<a href="T_Ekstrand_Encryption_Ciphers_AbstractRotor">AbstractRotor Class</a><br /><a href="N_Ekstrand_Encryption_Ciphers">Ekstrand.Encryption.Ciphers Namespace</a><br />