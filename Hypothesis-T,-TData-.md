# Hypothesis&lt;T, TData&gt;

Namespace: JSMBase

```csharp
public sealed class Hypothesis<T, TData> : IHypothesis`2, IJSMObject, IID, JSMBaseC.IIndex, IObjectable
```

#### Type Parameters

`T`<br>

`TData`<br>

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Hypothesis&lt;T, TData&gt;](./jsmbase.hypothesis-2.md)<br>
Implements IHypothesis&lt;T, TData&gt;, [IJSMObject](./jsmbase.ijsmobject.md), [IID](./jsmbase.iid.md), [IIndex](./jsmbasec.iindex.md), [IObjectable](./jsmbase.iobjectable.md)

## Fields

### **_ID**

```csharp
public string _ID;
```

## Properties

### **IsLeaf**

Замкнуто ли пересечение пересечениях

```csharp
public bool IsLeaf { get; set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **Weight**

Вес негативный

```csharp
public double Weight { get; set; }
```

#### Property Value

[Double](https://docs.microsoft.com/en-us/dotnet/api/system.double)<br>

### **WeightOwn**

Вес собственный

```csharp
public double WeightOwn { get; set; }
```

#### Property Value

[Double](https://docs.microsoft.com/en-us/dotnet/api/system.double)<br>

### **Index**

```csharp
public uint Index { get; internal set; }
```

#### Property Value

[UInt32](https://docs.microsoft.com/en-us/dotnet/api/system.uint32)<br>

### **Body**

```csharp
public TData Body { get; set; }
```

#### Property Value

TData<br>

### **ParentList**

```csharp
public List<TData> ParentList { get; private set; }
```

#### Property Value

List&lt;TData&gt;<br>

### **IsRealHyp**

```csharp
public bool IsRealHyp { get; set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **Type**

```csharp
public HypFeatures Type { get; set; }
```

#### Property Value

[HypFeatures](./jsmbase.hypfeatures.md)<br>

### **GainType**

```csharp
public HypGain GainType { get; set; }
```

#### Property Value

[HypGain](./jsmbase.hypgain.md)<br>

### **Object**

```csharp
public object Object { get; }
```

#### Property Value

[Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

### **ID**

```csharp
public string ID { get; private set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

## Constructors

### **Hypothesis(TData)**

```csharp
public Hypothesis(TData ob)
```

#### Parameters

`ob` TData<br>

### **Hypothesis(UInt32, String)**

```csharp
public Hypothesis(uint index, string id)
```

#### Parameters

`index` [UInt32](https://docs.microsoft.com/en-us/dotnet/api/system.uint32)<br>

`id` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

## Methods

### **Intersect(Hypothesis&lt;T, TData&gt;, Hypothesis`2&)**

```csharp
public IntersectResult Intersect(Hypothesis<T, TData> other, Hypothesis`2& newEx)
```

#### Parameters

`other` [Hypothesis&lt;T, TData&gt;](./jsmbase.hypothesis-2.md)<br>

`newEx` [Hypothesis`2&](./jsmbase.hypothesis-2&.md)<br>

#### Returns

[IntersectResult](./jsmbase.intersectresult.md)<br>

### **ToString()**

```csharp
public string ToString()
```

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **Clone(BitArrayBase, IContext)**

```csharp
public IJSMObject Clone(BitArrayBase inner, IContext context)
```

#### Parameters

`inner` [BitArrayBase](./jsmbase.bitarraybase.md)<br>

`context` [IContext](./jsmbase.icontext.md)<br>

#### Returns

[IJSMObject](./jsmbase.ijsmobject.md)<br>

### **AddToParentList(IEnumerable&lt;TData&gt;)**

```csharp
public void AddToParentList(IEnumerable<TData> newList)
```

#### Parameters

`newList` IEnumerable&lt;TData&gt;<br>
