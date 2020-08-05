# EnigmaBinary.Init Method 
 

Initialize the cipher.

**Namespace:**&nbsp;<a href="N_Ekstrand_Encryption_Ciphers">Ekstrand.Encryption.Ciphers</a><br />**Assembly:**&nbsp;EnigmaBinaryCipher (in EnigmaBinaryCipher.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public void Init(
	bool forEncryption = true,
	ICipherParameters parameters = null
)
```

**VB**<br />
``` VB
Public Sub Init ( 
	Optional forEncryption As Boolean = true,
	Optional parameters As ICipherParameters = Nothing
)
```

**C++**<br />
``` C++
public:
virtual void Init(
	bool forEncryption = true, 
	ICipherParameters^ parameters = nullptr
) sealed
```

**F#**<br />
``` F#
abstract Init : 
        ?forEncryption : bool * 
        ?parameters : ICipherParameters 
(* Defaults:
        let _forEncryption = defaultArg forEncryption true
        let _parameters = defaultArg parameters null
*)
-> unit 
override Init : 
        ?forEncryption : bool * 
        ?parameters : ICipherParameters 
(* Defaults:
        let _forEncryption = defaultArg forEncryption true
        let _parameters = defaultArg parameters null
*)
-> unit 
```


#### Parameters
&nbsp;<dl><dt>forEncryption (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Initialize for encryption if true, for decryption if false.</dd><dt>parameters (Optional)</dt><dd>Type: <a href="T_Ekstrand_Encryption_Ciphers_ICipherParameters">Ekstrand.Encryption.Ciphers.ICipherParameters</a><br />The key or other data required by the cipher.</dd></dl>

#### Implements
<a href="M_Ekstrand_Encryption_Ciphers_IStreamCipher_Init">IStreamCipher.Init(Boolean, ICipherParameters)</a><br />

## See Also


#### Reference
<a href="T_Ekstrand_Encryption_Ciphers_EnigmaBinary">EnigmaBinary Class</a><br /><a href="N_Ekstrand_Encryption_Ciphers">Ekstrand.Encryption.Ciphers Namespace</a><br />