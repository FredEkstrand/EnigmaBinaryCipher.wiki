# EndPointPair(*T1*, *T2*) Class
 

Defines an end point pair.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Ekstrand.Encryption.Ciphers.EndPointPair(T1, T2)<br />
**Namespace:**&nbsp;<a href="N_Ekstrand_Encryption_Ciphers">Ekstrand.Encryption.Ciphers</a><br />**Assembly:**&nbsp;EnigmaBinaryCipher (in EnigmaBinaryCipher.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[SerializableAttribute]
public class EndPointPair<T1, T2>
where T1 : Object, IComparable<T1>, IComparable

```

**VB**<br />
``` VB
<SerializableAttribute>
Public Class EndPointPair(Of T1 As {Object, IComparable(Of T1), IComparable}, T2)
```

**C++**<br />
``` C++
[SerializableAttribute]
generic<typename T1, typename T2>
where T1 : Object, IComparable<T1>, IComparable
public ref class EndPointPair
```

**F#**<br />
``` F#
[<SerializableAttribute>]
type EndPointPair<'T1, 'T2 when 'T1 : Object and IComparable<'T1> and IComparable> =  class end
```


#### Type Parameters
&nbsp;<dl><dt>T1</dt><dd>The type of the EndPointPair's first component.</dd><dt>T2</dt><dd>The type of the EndPointPair's second component.</dd></dl>&nbsp;
The EndPointPair(T1, T2) type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Encryption_Ciphers_EndPointPair_2__ctor">EndPointPair(T1, T2)()</a></td><td>
Initializes a new instance of the EndPointPair(T1, T2) class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Encryption_Ciphers_EndPointPair_2__ctor_1">EndPointPair(T1, T2)(T1, T2)</a></td><td>
Initializes a new instance of the EndPointPair(T1, T2) class.</td></tr></table>&nbsp;
<a href="#endpointpair(*t1*,-*t2*)-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Encryption_Ciphers_EndPointPair_2_SideA">SideA</a></td><td>
Gets the value of the current EndPointPair<T1, T2> object's sideA component.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Encryption_Ciphers_EndPointPair_2_SideB">SideB</a></td><td>
Gets the value of the current EndPointPair<T1, T2> object's sideB component.</td></tr></table>&nbsp;
<a href="#endpointpair(*t1*,-*t2*)-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Encryption_Ciphers_EndPointPair_2_CompareTo">CompareTo(Object)</a></td><td>
An object to compare with this instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Encryption_Ciphers_EndPointPair_2_CompareTo_1">CompareTo(T1)</a></td><td>
A T1 to compare with this instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#endpointpair(*t1*,-*t2*)-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Ekstrand_Encryption_Ciphers">Ekstrand.Encryption.Ciphers Namespace</a><br />