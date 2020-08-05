# IStreamCipher Interface
 

Defining the interface for a stream cipher.

**Namespace:**&nbsp;<a href="N_Ekstrand_Encryption_Ciphers">Ekstrand.Encryption.Ciphers</a><br />**Assembly:**&nbsp;EnigmaBinaryCipher (in EnigmaBinaryCipher.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public interface IStreamCipher
```

**VB**<br />
``` VB
Public Interface IStreamCipher
```

**C++**<br />
``` C++
public interface class IStreamCipher
```

**F#**<br />
``` F#
type IStreamCipher =  interface end
```

The IStreamCipher type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Encryption_Ciphers_IStreamCipher_AlgorithmName">AlgorithmName</a></td><td>
The name of the algorithm this cipher implements.</td></tr></table>&nbsp;
<a href="#istreamcipher-interface">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Encryption_Ciphers_IStreamCipher_Init">Init</a></td><td>
Initialize the cipher.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Encryption_Ciphers_IStreamCipher_ProcessBytes">ProcessBytes</a></td><td>
Process a block of bytes from `input` putting the result into `output`.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Encryption_Ciphers_IStreamCipher_Reset">Reset</a></td><td>
Reset the cipher to the same state as it was after the last init (if there was one).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Encryption_Ciphers_IStreamCipher_ReturnByte">ReturnByte</a></td><td>
encrypt/decrypt a single byte returning the result.</td></tr></table>&nbsp;
<a href="#istreamcipher-interface">Back to Top</a>

## See Also


#### Reference
<a href="N_Ekstrand_Encryption_Ciphers">Ekstrand.Encryption.Ciphers Namespace</a><br />