# TypeDescriptor
1. TypeDescriptor：System.ComponentModel 命名空间，它提供了一种扩展机制来获取对象的元数据（metadata），包括属性、方法、事件等，并且支持动态添加或修改这些元数据。与直接使用反射相比，TypeDescriptor 提供了更灵活和强大的功能。
1. GetProperties()	获取对象或类型的属性集合（PropertyDescriptorCollection）
1. GetProperties(object)	同上，获取指定对象的属性集合
1. GetProperties(Type)	获取指定类型的属性集合（静态方式）
1. GetConverter()	获取对象的类型转换器（TypeConverter）
1. GetDefaultEvent()	获取默认事件
1. GetDefaultProperty()	获取默认属性
1. GetEditor()	获取指定类型的编辑器（如 UITypeEditor）
1. GetEvents()	获取对象或类型的事件集合
1. AddProvider()	添加一个“自定义描述器”，可以在不改类的前提下，动态修改它的属性、方法等
1. Refresh()	刷新缓存，让修改的描述立即生效


1. TypeDescriptor.GetProperties（对象）：用来获取一个对象中所有属性的详细信息（可以是DLL用反射创建的对象），返回一个 PropertyDescriptorCollection，其中包含对象的所有属性的属性描述符（PropertyDescriptor），每个描述符提供一个属性的信息：属性名（Name）、属性类型（PropertyType）、是否可读/可写（IsReadOnly）、特性（Attribute）（通过 Attributes 获取）、属性的值（通过 GetValue 方法获取）


# PropertyDescriptorCollection
1. PropertyDescriptorCollection类：实现了 ICollection 和 IEnumerable 接口，表示它是一个集合类型；也提供了一个 索引器（Indexer），允许通过属性名（字符串）来查找对应的 PropertyDescriptor（像字典那样）。 



# 索引器：让类也可以像数组或字典一样，用 [ ] 来取值
```
public class MyCollection
{
    private string[] values = { "苹果", "香蕉", "橘子" };

    // 定义一个索引器，通过数字索引访问数组
    public string this[int index]
    {
        get { return values[index]; }
    }
}
```

# TypeDescriptionProvider
1. TypeDescriptionProvider：给一个类型（类）贴一张“动态说明书”，告诉程序这个类型有哪些属性、怎么显示、怎么操作，甚至可以临时修改这些信息！（添加、隐藏、修改属性） 