# ICipherController.ProcessByte Method 
 

Encode/Decode given byte

**Namespace:**&nbsp;<a href="N_Ekstrand_Encryption_Ciphers">Ekstrand.Encryption.Ciphers</a><br />**Assembly:**&nbsp;EnigmaBinaryCipher (in EnigmaBinaryCipher.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
byte ProcessByte(
	byte value,
	bool encode = true
)
```

**VB**<br />
``` VB
Function ProcessByte ( 
	value As Byte,
	Optional encode As Boolean = true
) As Byte
```

**C++**<br />
``` C++
unsigned char ProcessByte(
	unsigned char value, 
	bool encode = true
)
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

```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a><br />Byte value to be encoded/decoded</dd><dt>encode (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Boolean `true` to encode and `false` to decode.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a><br />Return an encoded/decoded byte

## See Also


#### Reference
<a href="T_Ekstrand_Encryption_Ciphers_ICipherController">ICipherController Interface</a><br /><a href="N_Ekstrand_Encryption_Ciphers">Ekstrand.Encryption.Ciphers Namespace</a><br />