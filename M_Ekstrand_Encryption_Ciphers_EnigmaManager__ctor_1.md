# EnigmaManager Constructor (ICipherParameters)
 

Initializes a new instance of the <a href="T_Ekstrand_Encryption_Ciphers_EnigmaManager">EnigmaManager</a> class.

**Namespace:**&nbsp;<a href="N_Ekstrand_Encryption_Ciphers">Ekstrand.Encryption.Ciphers</a><br />**Assembly:**&nbsp;EnigmaBinaryCipher (in EnigmaBinaryCipher.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public EnigmaManager(
	ICipherParameters param
)
```

**VB**<br />
``` VB
Public Sub New ( 
	param As ICipherParameters
)
```

**C++**<br />
``` C++
public:
EnigmaManager(
	ICipherParameters^ param
)
```

**F#**<br />
``` F#
new : 
        param : ICipherParameters -> EnigmaManager
```


#### Parameters
&nbsp;<dl><dt>param</dt><dd>Type: <a href="T_Ekstrand_Encryption_Ciphers_ICipherParameters">Ekstrand.Encryption.Ciphers.ICipherParameters</a><br />The parameter.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8w0s4024" target="_blank">NullReferenceException</a></td><td>CipherParameters</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>CipherParameters not of type EnigmaBinaryParameters</td></tr></table>

## See Also


#### Reference
<a href="T_Ekstrand_Encryption_Ciphers_EnigmaManager">EnigmaManager Class</a><br /><a href="Overload_Ekstrand_Encryption_Ciphers_EnigmaManager__ctor">EnigmaManager Overload</a><br /><a href="N_Ekstrand_Encryption_Ciphers">Ekstrand.Encryption.Ciphers Namespace</a><br />