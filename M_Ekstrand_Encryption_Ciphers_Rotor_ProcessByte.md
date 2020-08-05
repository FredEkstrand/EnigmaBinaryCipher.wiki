# Rotor.ProcessByte Method 
 

Processes the byte.

**Namespace:**&nbsp;<a href="N_Ekstrand_Encryption_Ciphers">Ekstrand.Encryption.Ciphers</a><br />**Assembly:**&nbsp;EnigmaBinaryCipher (in EnigmaBinaryCipher.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public override byte ProcessByte(
	byte value,
	bool encode = true
)
```

**VB**<br />
``` VB
Public Overrides Function ProcessByte ( 
	value As Byte,
	Optional encode As Boolean = true
) As Byte
```

**C++**<br />
``` C++
public:
virtual unsigned char ProcessByte(
	unsigned char value, 
	bool encode = true
) override
```

**F#**<br />
``` F#
abstract ProcessByte : 
        value : byte * 
        ?encode : bool 
(* Defaults:
        let _encode = defaultArg encode true
*)
-> byte 
override ProcessByte : 
        value : byte * 
        ?encode : bool 
(* Defaults:
        let _encode = defaultArg encode true
*)
-> byte 
```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a><br />Encoded/decoded byte value</dd><dt>encode (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Bool mode of operation "true" is encode and "false" is decode</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a><br />Returns encoded or decoded byte value

#### Implements
<a href="M_Ekstrand_Encryption_Ciphers_IRotor_ProcessByte">IRotor.ProcessByte(Byte, Boolean)</a><br />

## See Also


#### Reference
<a href="T_Ekstrand_Encryption_Ciphers_Rotor">Rotor Class</a><br /><a href="N_Ekstrand_Encryption_Ciphers">Ekstrand.Encryption.Ciphers Namespace</a><br />