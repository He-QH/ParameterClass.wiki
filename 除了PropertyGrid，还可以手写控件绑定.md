```
/// <summary>
/// 为控件添加双向数据绑定，并自动记录属性变更日志
/// </summary>
/// <param name="control">要绑定的控件（如 TextBox、ComboBox）</param>
/// <param name="propertyName">控件的属性名（如 "Text"、"SelectedValue"）</param>
/// <param name="dataSource">数据源对象（通常是某个类的实例）</param>
/// <param name="dataMember">数据源的属性名（如 "UserName"、"Age"）</param>
public static void AddBinding(Control control, string propertyName, object dataSource, string dataMember)
{
    // 创建一个新的 Binding 对象，设置双向绑定：
    // - propertyName：绑定到控件的哪个属性（如 TextBox.Text）
    // - dataSource：数据源对象（如某个 Model 实例）
    // - dataMember：数据源的属性名（如 "UserName"）
    // - formattingEnabled = true：允许格式化（如数值、日期格式化）
    // - DataSourceUpdateMode.OnPropertyChanged：当控件值变化时，立即更新数据源（双向绑定的关键）
    Binding bind = new Binding(propertyName, dataSource, dataMember, true, DataSourceUpdateMode.OnPropertyChanged)
    {
        // ControlUpdateMode.OnPropertyChanged：当数据源变化时，立即更新控件（双向绑定的关键）
        ControlUpdateMode = ControlUpdateMode.OnPropertyChanged
    };

    // 绑定 Parse 事件（在 UI 值更新到数据源之前触发，用于自定义转换或记录日志）
    bind.Parse += Bind_Parse;

    // 清除控件现有的绑定（避免重复绑定）
    control.DataBindings.Clear();

    // 添加新的绑定
    control.DataBindings.Add(bind);
}

/// <summary>
/// 当控件的值即将转换并更新到数据源时触发此事件。
/// 用于记录控件属性值变更前后的值，并生成日志。
/// </summary>
/// <param name="sender">触发事件的对象（Binding实例）</param>
/// <param name="e">事件参数，包含新值（e.Value）等信息</param>
private static void Bind_Parse(object sender, ConvertEventArgs e)
{
    try
    {
        // 将发送事件的对象转换为 Binding 对象
        Binding bind = sender as Binding;

        // 获取绑定的数据源对象的类型
        Type type = bind.DataSource.GetType();

        // 获取绑定字段（属性名）的 PropertyInfo，并读取当前值（旧值）
        object oldValue = type.GetProperty(bind.BindingMemberInfo.BindingField)?.GetValue(bind.DataSource);

        // 调用日志记录方法，记录参数变更信息
        AddParameterChangeLog(
            $"{type.Name}.{bind.BindingMemberInfo.BindingField}",  // 参数名（类名.属性名）
            oldValue?.ToString(),                                   // 旧值（原数据源中的值）
            e.Value?.ToString()                                     // 新值（来自控件的新输入）
        );
    }
    catch
    {
        // 捕获所有异常，防止因日志记录失败导致程序崩溃
        // 实际开发中建议记录错误日志，而不是完全忽略异常
    }
}
/// <summary>
/// 添加参数变更日志记录，用于追踪控件与数据源之间的值变化。
/// </summary>
/// <param name="name">参数名称，格式为 "类名.属性名"</param>
/// <param name="oldValue">变更前的旧值</param>
/// <param name="newValue">变更后的新值</param>
public static void AddParameterChangeLog(string name, string oldValue, string newValue)
{
    // 创建一个日志实体对象
    ParameterChangeLog p = new ParameterChangeLog()
    {
        // 设置参数类型（例如：重要、一般等）
        ParameterType = ParameterType.重要,

        // 参数名称，例如：Person.Name
        Name = name,

        // 旧值（变更前）
        OldValue = oldValue,

        // 新值（变更后）
        NewValue = newValue,

        // 当前项目名称（从项目管理器中获取）
        ProjectName = ProjectManager.projectSetting.strProjectName,

        // 是否为全局参数（1 表示是）
        IsGlobal = 1,

        // 修改人（从用户管理器中获取当前用户）
        Modifier = UserManger.strCurrentUser,

        // 修改时间（当前时间）
        UpdateTime = DateTime.Now.ToString(),
    };

    // 将日志实体添加到日志管理器中（例如写入数据库或文件）
    LogManager.AddParameterChangeLog(p);
}
```