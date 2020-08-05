# EntryRotorParameters.SubstitutionSet Property 
 

Gets or sets the substitution set.

**Namespace:**&nbsp;<a href="N_Ekstrand_Encryption_Ciphers">Ekstrand.Encryption.Ciphers</a><br />**Assembly:**&nbsp;EnigmaBinaryCipher (in EnigmaBinaryCipher.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public EndPointPair<byte, byte>[] SubstitutionSet { get; set; }
```

**VB**<br />
``` VB
Public Property SubstitutionSet As EndPointPair(Of Byte, Byte)()
	Get
	Set
```

**C++**<br />
``` C++
public:
virtual property array<EndPointPair<unsigned char, unsigned char>^>^ SubstitutionSet {
	array<EndPointPair<unsigned char, unsigned char>^>^ get () sealed;
	void set (array<EndPointPair<unsigned char, unsigned char>^>^ value) sealed;
}
```

**F#**<br />
``` F#
abstract SubstitutionSet : EndPointPair<byte, byte>[] with get, set
override SubstitutionSet : EndPointPair<byte, byte>[] with get, set
```


#### Property Value
Type: <a href="T_Ekstrand_Encryption_Ciphers_EndPointPair_2">EndPointPair</a>(<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>, <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>)[]<br />The substitution set.

#### Implements
<a href="P_Ekstrand_Encryption_Ciphers_IEntryRotorParameters_SubstitutionSet">IEntryRotorParameters.SubstitutionSet</a><br />

## See Also


#### Reference
<a href="T_Ekstrand_Encryption_Ciphers_EntryRotorParameters">EntryRotorParameters Class</a><br /><a href="N_Ekstrand_Encryption_Ciphers">Ekstrand.Encryption.Ciphers Namespace</a><br />