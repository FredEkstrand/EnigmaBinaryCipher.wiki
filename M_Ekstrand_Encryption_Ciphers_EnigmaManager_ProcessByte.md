# EnigmaManager.ProcessByte Method 
 

Processes the byte.

**Namespace:**&nbsp;<a href="N_Ekstrand_Encryption_Ciphers">Ekstrand.Encryption.Ciphers</a><br />**Assembly:**&nbsp;EnigmaBinaryCipher (in EnigmaBinaryCipher.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public byte ProcessByte(
	byte value,
	bool encrypted = true
)
```

**VB**<br />
``` VB
Public Function ProcessByte ( 
	value As Byte,
	Optional encrypted As Boolean = true
) As Byte
```

**C++**<br />
``` C++
public:
unsigned char ProcessByte(
	unsigned char value, 
	bool encrypted = true
)
```

**F#**<br />
``` F#
member ProcessByte : 
        value : byte * 
        ?encrypted : bool 
(* Defaults:
        let _encrypted = defaultArg encrypted true
*)
-> byte 

```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a><br />The value.</dd><dt>encrypted (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />`bool``true` to encrypt or `false` to decrypt</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a><br />Return encrypted byte

## See Also


#### Reference
<a href="T_Ekstrand_Encryption_Ciphers_EnigmaManager">EnigmaManager Class</a><br /><a href="N_Ekstrand_Encryption_Ciphers">Ekstrand.Encryption.Ciphers Namespace</a><br />