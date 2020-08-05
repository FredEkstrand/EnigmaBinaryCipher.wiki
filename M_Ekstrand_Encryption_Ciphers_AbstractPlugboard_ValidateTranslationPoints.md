# AbstractPlugboard.ValidateTranslationPoints Method 
 

Validates the Translation points.

**Namespace:**&nbsp;<a href="N_Ekstrand_Encryption_Ciphers">Ekstrand.Encryption.Ciphers</a><br />**Assembly:**&nbsp;EnigmaBinaryCipher (in EnigmaBinaryCipher.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
protected void ValidateTranslationPoints(
	EndPointPair<byte, byte>[] values
)
```

**VB**<br />
``` VB
Protected Sub ValidateTranslationPoints ( 
	values As EndPointPair(Of Byte, Byte)()
)
```

**C++**<br />
``` C++
protected:
void ValidateTranslationPoints(
	array<EndPointPair<unsigned char, unsigned char>^>^ values
)
```

**F#**<br />
``` F#
member ValidateTranslationPoints : 
        values : EndPointPair<byte, byte>[] -> unit 

```


#### Parameters
&nbsp;<dl><dt>values</dt><dd>Type: <a href="T_Ekstrand_Encryption_Ciphers_EndPointPair_2">Ekstrand.Encryption.Ciphers.EndPointPair</a>(<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>, <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>)[]<br />An array of EndPointPair<byte, byte></dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a></td><td /></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td /></tr></table>

## See Also


#### Reference
<a href="T_Ekstrand_Encryption_Ciphers_AbstractPlugboard">AbstractPlugboard Class</a><br /><a href="N_Ekstrand_Encryption_Ciphers">Ekstrand.Encryption.Ciphers Namespace</a><br />