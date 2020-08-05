# EnigmaManager.CipherController Property 
 

Gets or sets the cipher controller.

**Namespace:**&nbsp;<a href="N_Ekstrand_Encryption_Ciphers">Ekstrand.Encryption.Ciphers</a><br />**Assembly:**&nbsp;EnigmaBinaryCipher (in EnigmaBinaryCipher.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public ICipherController CipherController { get; set; }
```

**VB**<br />
``` VB
Public Property CipherController As ICipherController
	Get
	Set
```

**C++**<br />
``` C++
public:
property ICipherController^ CipherController {
	ICipherController^ get ();
	void set (ICipherController^ value);
}
```

**F#**<br />
``` F#
member CipherController : ICipherController with get, set

```


#### Property Value
Type: <a href="T_Ekstrand_Encryption_Ciphers_ICipherController">ICipherController</a><br />The cipher controller.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a></td><td>Can not change Cipher Controller while in use. You must call Clear.</td></tr></table>

## See Also


#### Reference
<a href="T_Ekstrand_Encryption_Ciphers_EnigmaManager">EnigmaManager Class</a><br /><a href="N_Ekstrand_Encryption_Ciphers">Ekstrand.Encryption.Ciphers Namespace</a><br />