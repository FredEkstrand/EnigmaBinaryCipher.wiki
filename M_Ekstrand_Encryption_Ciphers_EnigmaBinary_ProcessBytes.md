# EnigmaBinary.ProcessBytes Method 
 

Process a block of bytes from `input` putting the result into `output`.

**Namespace:**&nbsp;<a href="N_Ekstrand_Encryption_Ciphers">Ekstrand.Encryption.Ciphers</a><br />**Assembly:**&nbsp;EnigmaBinaryCipher (in EnigmaBinaryCipher.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public void ProcessBytes(
	byte[] input,
	int inOff,
	int length,
	byte[] output,
	int outOff
)
```

**VB**<br />
``` VB
Public Sub ProcessBytes ( 
	input As Byte(),
	inOff As Integer,
	length As Integer,
	output As Byte(),
	outOff As Integer
)
```

**C++**<br />
``` C++
public:
virtual void ProcessBytes(
	array<unsigned char>^ input, 
	int inOff, 
	int length, 
	array<unsigned char>^ output, 
	int outOff
) sealed
```

**F#**<br />
``` F#
abstract ProcessBytes : 
        input : byte[] * 
        inOff : int * 
        length : int * 
        output : byte[] * 
        outOff : int -> unit 
override ProcessBytes : 
        input : byte[] * 
        inOff : int * 
        length : int * 
        output : byte[] * 
        outOff : int -> unit 
```


#### Parameters
&nbsp;<dl><dt>input</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />The input byte array.</dd><dt>inOff</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The offset into `input` where the data to be processed starts.</dd><dt>length</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The number of bytes to be processed.</dd><dt>output</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />The output buffer the processed bytes go into.</dd><dt>outOff</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The offset into `output` the processed data starts at.</dd></dl>

#### Implements
<a href="M_Ekstrand_Encryption_Ciphers_IStreamCipher_ProcessBytes">IStreamCipher.ProcessBytes(Byte[], Int32, Int32, Byte[], Int32)</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a></td><td>You must call Init(...) before processing blocks</td></tr><tr><td><a href="T_Ekstrand_Encryption_Ciphers_DataLengthException">DataLengthException</a></td><td>Input buffer too short. or Output buffer too short.</td></tr></table>

## See Also


#### Reference
<a href="T_Ekstrand_Encryption_Ciphers_EnigmaBinary">EnigmaBinary Class</a><br /><a href="N_Ekstrand_Encryption_Ciphers">Ekstrand.Encryption.Ciphers Namespace</a><br />