# BaseAlgorithms

Namespace: JSMBase.Algorithm

```csharp
public static class BaseAlgorithms
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [BaseAlgorithms](./jsmbase.algorithm.basealgorithms.md)

## Methods

### **AlgorithmNorris&lt;T, TData&gt;(IEnumerable&lt;TData&gt;, List&lt;Hypothesis&lt;T, TData&gt;&gt;, Hypothesis&lt;T, TData&gt;, SaveMode, CancellationToken, Func&lt;Hypothesis&lt;T, TData&gt;, Boolean&gt;, CustomProgress)**

Алгоритм Норриса

```csharp
public static void AlgorithmNorris<T, TData>(IEnumerable<TData> lstObjectsMain, List<Hypothesis<T, TData>> result, Hypothesis<T, TData> startH, SaveMode sm, CancellationToken ct, Func<Hypothesis<T, TData>, bool> filter, CustomProgress cp)
```

#### Type Parameters

`T`<br>

`TData`<br>

#### Parameters

`lstObjectsMain` IEnumerable&lt;TData&gt;<br>
Список

`result` List&lt;Hypothesis&lt;T, TData&gt;&gt;<br>

`startH` Hypothesis&lt;T, TData&gt;<br>

`sm` [SaveMode](./jsmbase.algorithm.savemode.md)<br>

`ct` [CancellationToken](https://docs.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken)<br>

`filter` Func&lt;Hypothesis&lt;T, TData&gt;, Boolean&gt;<br>

`cp` [CustomProgress](./jsmbasec.customprogress.md)<br>

### **IntersectSets&lt;T, TData&gt;(IEnumerable`1[])**

Общее пересечение для массивов гипотез

```csharp
public static IEnumerable<Hypothesis<T, TData>> IntersectSets<T, TData>(IEnumerable`1[] arr)
```

#### Type Parameters

`T`<br>
Тип

`TData`<br>

#### Parameters

`arr` IEnumerable`1[]<br>
Массивы

#### Returns

IEnumerable&lt;Hypothesis&lt;T, TData&gt;&gt;<br>
Ядро

### **IntersectSetsTwo&lt;T, TData&gt;(IEnumerable`1[])**

Найти множество гипотез встречающихся хотя бы в двух множествах

```csharp
public static IEnumerable<Hypothesis<T, TData>> IntersectSetsTwo<T, TData>(IEnumerable`1[] arr)
```

#### Type Parameters

`T`<br>
Тип

`TData`<br>

#### Parameters

`arr` IEnumerable`1[]<br>
Массив множеств гипотез

#### Returns

IEnumerable&lt;Hypothesis&lt;T, TData&gt;&gt;<br>

### **UnionSets&lt;T, TData&gt;(IEnumerable`1[])**

Найти объединение множеств гипотез

```csharp
public static IEnumerable<Hypothesis<T, TData>> UnionSets<T, TData>(IEnumerable`1[] arr)
```

#### Type Parameters

`T`<br>
Тип

`TData`<br>

#### Parameters

`arr` IEnumerable`1[]<br>
Массив множеств гипотез

#### Returns

IEnumerable&lt;Hypothesis&lt;T, TData&gt;&gt;<br>

