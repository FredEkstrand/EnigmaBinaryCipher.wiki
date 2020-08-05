# IPlugboard.TranspositionSet Property 
 

Gets or sets the transposition set.

**Namespace:**&nbsp;<a href="N_Ekstrand_Encryption_Ciphers">Ekstrand.Encryption.Ciphers</a><br />**Assembly:**&nbsp;EnigmaBinaryCipher (in EnigmaBinaryCipher.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
EndPointPair<byte, byte>[] TranspositionSet { get; set; }
```

**VB**<br />
``` VB
Property TranspositionSet As EndPointPair(Of Byte, Byte)()
	Get
	Set
```

**C++**<br />
``` C++
property array<EndPointPair<unsigned char, unsigned char>^>^ TranspositionSet {
	array<EndPointPair<unsigned char, unsigned char>^>^ get ();
	void set (array<EndPointPair<unsigned char, unsigned char>^>^ value);
}
```

**F#**<br />
``` F#
abstract TranspositionSet : EndPointPair<byte, byte>[] with get, set

```


#### Property Value
Type: <a href="T_Ekstrand_Encryption_Ciphers_EndPointPair_2">EndPointPair</a>(<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>, <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>)[]<br />Array of EndPointPair<byte, byte>

## See Also


#### Reference
<a href="T_Ekstrand_Encryption_Ciphers_IPlugboard">IPlugboard Interface</a><br /><a href="N_Ekstrand_Encryption_Ciphers">Ekstrand.Encryption.Ciphers Namespace</a><br />