# Ekstrand.Encryption.Ciphers Namespace

## Classes
&nbsp;<table><tr><th></th><th>Class</th><th>Description</th></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Ekstrand_Encryption_Ciphers_AbstractCipherController">AbstractCipherController</a></td><td>
Abstract base class for cipher operations with the Plugboard, Rotors and Turns</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Ekstrand_Encryption_Ciphers_AbstractPlugboard">AbstractPlugboard</a></td><td>
Abstract base class defining common operations.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Ekstrand_Encryption_Ciphers_AbstractRotor">AbstractRotor</a></td><td>
Abstract base class defining common operations.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Ekstrand_Encryption_Ciphers_AbstractRotorController">AbstractRotorController</a></td><td>
Abstract base class for operation of EntryRotor, Rotors, Reflector, and Turns.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Ekstrand_Encryption_Ciphers_AbstractTurn">AbstractTurn</a></td><td>
Abstract base class defining common operation.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Ekstrand_Encryption_Ciphers_CipherController">CipherController</a></td><td>
Cipher operations encompassing Plugboard, Rotors and Turns</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Ekstrand_Encryption_Ciphers_CryptoException">CryptoException</a></td><td>
Defines cryptografie Exception types.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Ekstrand_Encryption_Ciphers_DataLengthException">DataLengthException</a></td><td>
Data Length Exception</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Ekstrand_Encryption_Ciphers_EndPointPair_2">EndPointPair(T1, T2)</a></td><td>
Defines an end point pair.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Ekstrand_Encryption_Ciphers_EnigmaBinary">EnigmaBinary</a></td><td>
Enigma Binary</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Ekstrand_Encryption_Ciphers_EnigmaBinaryParameters">EnigmaBinaryParameters</a></td><td>
Provide configuration for the Encryption.Ciphers</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Ekstrand_Encryption_Ciphers_EnigmaManager">EnigmaManager</a></td><td>
Responsible for managing: operation, initialization, and configuring: EntryRotor, Rotors, Reflector, Turn, Plugboard, CipherController and RotorController.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Ekstrand_Encryption_Ciphers_EntryRotor">EntryRotor</a></td><td>
Defines EntryRotor operations.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Ekstrand_Encryption_Ciphers_EntryRotorParameters">EntryRotorParameters</a></td><td>
Provide configuration for EntryRotor</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Ekstrand_Encryption_Ciphers_Plugboard">Plugboard</a></td><td>
Defines Plugboard operations.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Ekstrand_Encryption_Ciphers_PlugboardParameters">PlugboardParameters</a></td><td>
Provide configuration for Plugboard</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Ekstrand_Encryption_Ciphers_Reflector">Reflector</a></td><td>
Definedes Reflector operations.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Ekstrand_Encryption_Ciphers_ReflectorParameters">ReflectorParameters</a></td><td>
Provide configuration for Reflector</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Ekstrand_Encryption_Ciphers_Rotor">Rotor</a></td><td>
Defines Rotor operations.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Ekstrand_Encryption_Ciphers_RotorController">RotorController</a></td><td>
Defines RotorControler operations.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Ekstrand_Encryption_Ciphers_RotorParameters">RotorParameters</a></td><td>
Provide configuration for a Rotor</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Ekstrand_Encryption_Ciphers_Turn">Turn</a></td><td>
Defines Turn operations.</td></tr></table>

## Interfaces
&nbsp;<table><tr><th></th><th>Interface</th><th>Description</th></tr><tr><td>![Public interface](media/pubinterface.gif "Public interface")</td><td><a href="T_Ekstrand_Encryption_Ciphers_ICipherController">ICipherController</a></td><td>
Defines methods for cipher controller operations</td></tr><tr><td>![Public interface](media/pubinterface.gif "Public interface")</td><td><a href="T_Ekstrand_Encryption_Ciphers_ICipherParameters">ICipherParameters</a></td><td>
Generic interface used for any Cipher</td></tr><tr><td>![Public interface](media/pubinterface.gif "Public interface")</td><td><a href="T_Ekstrand_Encryption_Ciphers_IEntryRotorParameters">IEntryRotorParameters</a></td><td>
Provide configuraiton for the EntryRotor</td></tr><tr><td>![Public interface](media/pubinterface.gif "Public interface")</td><td><a href="T_Ekstrand_Encryption_Ciphers_IPlugboard">IPlugboard</a></td><td>
Defines methods for Plugboard operations</td></tr><tr><td>![Public interface](media/pubinterface.gif "Public interface")</td><td><a href="T_Ekstrand_Encryption_Ciphers_IReflectorParameters">IReflectorParameters</a></td><td>
Provides configuration settings for a Reflector</td></tr><tr><td>![Public interface](media/pubinterface.gif "Public interface")</td><td><a href="T_Ekstrand_Encryption_Ciphers_IRotor">IRotor</a></td><td>
Defines methods for Rotor operations</td></tr><tr><td>![Public interface](media/pubinterface.gif "Public interface")</td><td><a href="T_Ekstrand_Encryption_Ciphers_IRotorController">IRotorController</a></td><td>
Defines methods for EntryRotor, Rotors, Reflector, and Turns operations</td></tr><tr><td>![Public interface](media/pubinterface.gif "Public interface")</td><td><a href="T_Ekstrand_Encryption_Ciphers_IRotorParameters">IRotorParameters</a></td><td>
Provides configuration settings for a rotor</td></tr><tr><td>![Public interface](media/pubinterface.gif "Public interface")</td><td><a href="T_Ekstrand_Encryption_Ciphers_IStreamCipher">IStreamCipher</a></td><td>
Defining the interface for a stream cipher.</td></tr><tr><td>![Public interface](media/pubinterface.gif "Public interface")</td><td><a href="T_Ekstrand_Encryption_Ciphers_ITurn">ITurn</a></td><td>
Defines methods for Turn operations</td></tr></table>

## Enumerations
&nbsp;<table><tr><th></th><th>Enumeration</th><th>Description</th></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_Ekstrand_Encryption_Ciphers_RotorTurnDirection">RotorTurnDirection</a></td><td>
Rotor Turn Direction</td></tr></table>&nbsp;
