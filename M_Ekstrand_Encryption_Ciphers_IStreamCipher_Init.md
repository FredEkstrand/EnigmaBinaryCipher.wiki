# IStreamCipher.Init Method 
 

Initialize the cipher.

**Namespace:**&nbsp;<a href="N_Ekstrand_Encryption_Ciphers">Ekstrand.Encryption.Ciphers</a><br />**Assembly:**&nbsp;EnigmaBinaryCipher (in EnigmaBinaryCipher.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
void Init(
	bool forEncryption,
	ICipherParameters parameters
)
```

**VB**<br />
``` VB
Sub Init ( 
	forEncryption As Boolean,
	parameters As ICipherParameters
)
```

**C++**<br />
``` C++
void Init(
	bool forEncryption, 
	ICipherParameters^ parameters
)
```

**F#**<br />
``` F#
abstract Init : 
        forEncryption : bool * 
        parameters : ICipherParameters -> unit 

```


#### Parameters
&nbsp;<dl><dt>forEncryption</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true the cipher is initialized for encryption, if false for decryption.</dd><dt>parameters</dt><dd>Type: <a href="T_Ekstrand_Encryption_Ciphers_ICipherParameters">Ekstrand.Encryption.Ciphers.ICipherParameters</a><br />The key and other data required by the cipher.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>If the parameters argument is inappropriate.</td></tr></table>

## See Also


#### Reference
<a href="T_Ekstrand_Encryption_Ciphers_IStreamCipher">IStreamCipher Interface</a><br /><a href="N_Ekstrand_Encryption_Ciphers">Ekstrand.Encryption.Ciphers Namespace</a><br />