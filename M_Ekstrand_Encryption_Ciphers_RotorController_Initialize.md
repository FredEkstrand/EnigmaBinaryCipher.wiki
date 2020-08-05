# RotorController.Initialize Method 
 

Initializer this instance.

**Namespace:**&nbsp;<a href="N_Ekstrand_Encryption_Ciphers">Ekstrand.Encryption.Ciphers</a><br />**Assembly:**&nbsp;EnigmaBinaryCipher (in EnigmaBinaryCipher.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public override void Initialize()
```

**VB**<br />
``` VB
Public Overrides Sub Initialize
```

**C++**<br />
``` C++
public:
virtual void Initialize() override
```

**F#**<br />
``` F#
abstract Initialize : unit -> unit 
override Initialize : unit -> unit 
```


#### Implements
<a href="M_Ekstrand_Encryption_Ciphers_IRotorController_Initialize">IRotorController.Initialize()</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a></td><td>Rotor and Turn Collection count do not match.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8w0s4024" target="_blank">NullReferenceException</a></td><td>Reflector or EntryRotor</td></tr></table>

## See Also


#### Reference
<a href="T_Ekstrand_Encryption_Ciphers_RotorController">RotorController Class</a><br /><a href="N_Ekstrand_Encryption_Ciphers">Ekstrand.Encryption.Ciphers Namespace</a><br />