# EnigmaBinary.ReturnByte Method 
 

encrypt/decrypt a single byte returning the result.

**Namespace:**&nbsp;<a href="N_Ekstrand_Encryption_Ciphers">Ekstrand.Encryption.Ciphers</a><br />**Assembly:**&nbsp;EnigmaBinaryCipher (in EnigmaBinaryCipher.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public byte ReturnByte(
	byte input
)
```

**VB**<br />
``` VB
Public Function ReturnByte ( 
	input As Byte
) As Byte
```

**C++**<br />
``` C++
public:
virtual unsigned char ReturnByte(
	unsigned char input
) sealed
```

**F#**<br />
``` F#
abstract ReturnByte : 
        input : byte -> byte 
override ReturnByte : 
        input : byte -> byte 
```


#### Parameters
&nbsp;<dl><dt>input</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a><br />the byte to be processed.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a><br />the result of processing the input byte.

#### Implements
<a href="M_Ekstrand_Encryption_Ciphers_IStreamCipher_ReturnByte">IStreamCipher.ReturnByte(Byte)</a><br />

## See Also


#### Reference
<a href="T_Ekstrand_Encryption_Ciphers_EnigmaBinary">EnigmaBinary Class</a><br /><a href="N_Ekstrand_Encryption_Ciphers">Ekstrand.Encryption.Ciphers Namespace</a><br />