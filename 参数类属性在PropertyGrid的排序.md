##  不同属性按序号排序（筛选）
继承ExpandableObjectConverter，ExpandableObjectConverter是一个 类型转换器（TypeConverter的子类）主要用途是 让复杂对象在属性网格（如  PropertyGrid）中以可展开的形式显示。其中有GetPropertiesSupported方法，确定是否支持展开；有PropertyDescriptorCollection方法，可以用于筛选、排序属性。
在这个类中筛选有排序标签的属性，然后根据这些属性的标签序号和属性名称进行排序。

###  第一步：定义排序标签类
```
[AttributeUsage(AttributeTargets.Property)]//规定这个标签只能用于属性
public class SortAttribute : Attribute
{
    public int Order { get; }

    public SortAttribute(int order)
    {
        Order = order;
    }
}
```


###  第二步：定义排序类
```
public class PropertySorter : ExpandableObjectConverter
{
    // 1. 告诉 PropertyGrid：支持获取属性集合
    public override bool GetPropertiesSupported(ITypeDescriptorContext context)
    {
        return true;
    }
// 2. 获取属性，并排序
    public override PropertyDescriptorCollection GetProperties(
        ITypeDescriptorContext context,object value,Attribute[] attributes)
    {
        // 获取对象的所有属性
        PropertyDescriptorCollection properties =TypeDescriptor.GetProperties(value, attributes);

        // 按照 SortAttribute 的序号排序
        var sortedProperties = properties .Cast<PropertyDescriptor>() .OrderBy(p =>
            {
                var sort = p.Attributes[typeof(SortAttribute)]
                    as SortAttribute;

                return sort != null ? sort.Order : int.MaxValue;
            })
            .ThenBy(p => p.Name)
            .ToArray();

        // 返回排序后的属性集合
        return new PropertyDescriptorCollection(sortedProperties);
}
```

###  第三步：将排序类关联到参数类
```
[TypeConverter(typeof(PropertySorter))]//告诉 PropertyGrid 使用 PropertySorter 处理 MySetting 的属性
public class MySetting
{
    [Sort(2)]
    public int Port { get; set; }

    [Sort(1)]
    public string IP { get; set; }

    [Sort(3)]
    public int Timeout { get; set; }
}
```
# 定义比较类
继承 IComparable 接口， IComparable 接口有一个CompareTo 方法，CompareTo 方法返回一个整数，表示当前对象与另一个对象的大小关系，返回值小于 0	，当前对象小于另一个对象；等于 0，当前对象等于另一个对象；大于 0	，当前对象大于另一个对象。



# Sort方法需要IComparable 接口
ArrayList 的 Sort 方法可以对 ArrayList 中的元素进行排序。前提是ArrayList 中的元素类型实现了 IComparable 接口，那么 Sort 方法会使用这些元素的 CompareTo 方法来进行排序。如果没有实现 IComparable 接口，将会导致一个 InvalidOperationException异常。