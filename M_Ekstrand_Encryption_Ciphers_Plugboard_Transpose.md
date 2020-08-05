# Plugboard.Transpose Method 
 

Transposes the specified value.

**Namespace:**&nbsp;<a href="N_Ekstrand_Encryption_Ciphers">Ekstrand.Encryption.Ciphers</a><br />**Assembly:**&nbsp;EnigmaBinaryCipher (in EnigmaBinaryCipher.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public override byte Transpose(
	byte value
)
```

**VB**<br />
``` VB
Public Overrides Function Transpose ( 
	value As Byte
) As Byte
```

**C++**<br />
``` C++
public:
virtual unsigned char Transpose(
	unsigned char value
) override
```

**F#**<br />
``` F#
abstract Transpose : 
        value : byte -> byte 
override Transpose : 
        value : byte -> byte 
```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a><br />byte value to be transposed</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a><br />Return a transposed byte iff plugboard has a transpose mapping, otherwise; return the given byte

#### Implements
<a href="M_Ekstrand_Encryption_Ciphers_IPlugboard_Transpose">IPlugboard.Transpose(Byte)</a><br />

## See Also


#### Reference
<a href="T_Ekstrand_Encryption_Ciphers_Plugboard">Plugboard Class</a><br /><a href="N_Ekstrand_Encryption_Ciphers">Ekstrand.Encryption.Ciphers Namespace</a><br />