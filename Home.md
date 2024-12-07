# 参数类

```
    
     namespace PortScanPlugin
{
    [XmlInclude(typeof(PortScanSetting))]//指定在XML序列化或反序列化过程中需要包含的类型
    public class PortScanSetting
    {

        private double _intervalDay;
        private int _tempPort;
        private int _showMode;
        private int _tempWhiteList;

        ////要求不序列化Speed属性
        //[XmlIgnore]
        //public int Speed { get; set; }
        [Category("临时端口"), Description("管理员临时开放的端口"), DisplayName("TempPort")]
        public int TempPort
        {
            get { return _tempPort; }
            set
            {
                if (value < 0)
                {
                    throw new ArgumentException("TempPort cannot be less than 0.");
                }
                else if (value > 65535)
                {
                    throw new ArgumentException("TempPort cannot be greater than 65535.");
                }
                _tempPort = value;
            }
        }

        [Category("参数设置"), Description("对本地端口扫描的间隔时间，单位天"), DisplayName("IntervalTime")]
        public double IntervalTime
        {
            get { return _intervalDay; }
            set
            {
                if (value < 0)
                {
                    throw new ArgumentException("IntervalTime cannot be less than 0.");
                }
                _intervalDay = value;
            }
        }
       
        [Category("参数设置"), Description("0:显示占用端口进程名称，1:显示占用端口进程文件路径"), DisplayName("ShowMode")]
        public int ShowMode
        {
            get { return _showMode; }
            set
            {
                if (value != 0 && value != 1)
                {
                    throw new ArgumentException("ShowMode must be either 0 or 1.");
                }
                _showMode = value;
            }
        }
        [Category("操作白名单"), Description("0:显示占用端口进程名称，1:显示占用端口进程文件路径"), DisplayName("TempWhiteList")]
        public int TempWhiteList
        {
            get { return _tempWhiteList;}
            set
            {
                if (value < 0)
                {
                    throw new ArgumentException("TempWhiteList cannot be less than 0.");
                }
                else if (value > 65535)
                {
                    throw new ArgumentException("TempWhiteList cannot be greater than 65535.");
                }
                _tempWhiteList = value;
            }
        }
        public PortScanSetting()
        {
            _intervalDay = 1;
            _tempPort = 0;
            _showMode = 0;
            _tempWhiteList = 0;
        }
        static string configFileFolder;
        static PortScanSetting()
        {
            configFileFolder = Path.Combine(Application.StartupPath+ "\\PortScanPlugin");
        }
        public static PortScanSetting Load()
        {
            PortScanSetting pDoc = new PortScanSetting();
            try
            {
                pDoc = XMLSerializationHelper.ReadFromFile<PortScanSetting>(configFileFolder, true);
            }
            catch (Exception ex)
            {
                MessageBox.Show("加载插件库：PortScanPlugin 配置信息时出现异常:" + ex.Message);
            }
            return pDoc;
        }
        public bool Save()
        {
            return XMLSerializationHelper.SaveToFile(configFileFolder, this, true);
        }
    }
}
```




## 参数和界面交互
在界面上放一个PropertyGrid控件，然后设置控件绑定的对象是参数类的对象：propertyGrid1.SelectedObject = setting;





## 序列化类
```
 class XMLSerializationHelper{
        /// <summary>
        /// 从XML文件通过反序列初始化对象
        /// </summary>
        /// <typeparam name="T">对象类型</typeparam>
        /// <param name="filePath">XML文件路径</param>
        /// <param name="autoGenerateFileName">是否自动根据类名生成文件名，如果为True则filePath参数为参数所在文件夹路径</param>
        /// <returns>泛型对象</returns>
        public static T ReadFromFile<T>(string filePath, bool autoGenerateFileName = false) where T : new()
        {
            T t = default(T);
            XmlSerializer xmlSerializer = new XmlSerializer(typeof(T));
            try
            {
                if (autoGenerateFileName)
                    filePath = Path.Combine(filePath, (typeof(T)).Name + ".xml");
                if (!File.Exists(filePath))
                {
                    //MessageBox.Show($"文件所在路径:{filePath} 不存在");
                    t = new T();
                    return t;
                }
                using (FileStream fsReader = File.OpenRead(filePath))
                {
                    t = (T)xmlSerializer.Deserialize(fsReader);
                }
            }
            catch (Exception ex)
            {
                MessageBox.Show($"Load File:{filePath} Content Error:{ex.Message}");
                t = new T();
            }
            return t;
        }
        /// <summary>
        /// 将对象序列化到XML文件
        /// </summary>
        /// <typeparam name="T">对象类型</typeparam>
        /// <param name="filePath">XML文件路径</param>
        /// <param name="t">对象实体</param>
        /// <param name="autoGenerateFileName">是否自动根据类名生成文件名，如果为True则filePath参数为参数所在文件夹路径</param>
        /// <returns></returns>
        public static bool SaveToFile<T>(string filePath, T t, bool autoGenerateFileName = false)
        {
            try
            {
                if (!Directory.Exists(autoGenerateFileName ? filePath : Path.GetDirectoryName(filePath)))
                {
                    Directory.CreateDirectory(autoGenerateFileName ? filePath : Path.GetDirectoryName(filePath));
                }
                if (autoGenerateFileName)
                    filePath = Path.Combine(filePath, (typeof(T)).Name + ".xml");

                using (FileStream fsWriter = new FileStream(filePath, FileMode.Create, FileAccess.Write, FileShare.None, 2048, FileOptions.WriteThrough))
                {
                    XmlSerializer xmlSerializer = new XmlSerializer(typeof(T));
                    xmlSerializer.Serialize(fsWriter, t);
                    fsWriter.Flush();
                }
               
                return true;
            }
            catch (Exception ex)
            {
                MessageBox.Show($"Save File:{filePath} Content Error:{ex.Message}");
            }
            return false;
        }
    }
```








## 通过不同的子路径，为不同的产品生成不同的类对象
```
 private static string configFileFolder;
    private string recipeName;

    static PortScanSetting()
    {
        configFileFolder = Path.Combine(Application.StartupPath, "\\PortScanPlugin");
    }

    public static PortScanSetting Load(string recipeName)
    {
        PortScanSetting pDoc = new PortScanSetting { recipeName = recipeName };
        try
        {
            pDoc = XMLSerializationHelper.ReadFromFile<PortScanSetting>(GetRecipeFolderPath(recipeName), true);
        }
        catch (Exception ex)
        {
            MessageBox.Show("加载插件库：PortScanPlugin 配置信息时出现异常:" + ex.Message);
        }
        return pDoc;
    }

    public bool Save()
    {
        return XMLSerializationHelper.SaveToFile(GetRecipeFolderPath(recipeName), this, true);
    }

    private string GetRecipeFolderPath(string recipeName)
    {
        return Path.Combine(configFileFolder, recipeName);
    }
```








## 记录参数变化
### 方法一：

在属性的set中调用LogChange方法
```
 public int Value
    {
        get { return _value; }
        set
        {
            if (_value != value)
            {
                LogChange($"Value changed from {_value} to {value}");
                _value = value;
            }
        }
    }
 private void LogChange(string message)
    {
        // 这里可以实现日志记录逻辑，例如写入文件或发送到日志服务器
        Console.WriteLine(message);
    }
```


### 方法二：

在PropertyGrid控件的值发生改变的事件中记录log
```
private void propertyGrid1_PropertyValueChanged(object sender, PropertyValueChangedEventArgs e)
{
    // 获取属性名、旧值和新值
    var changedProperty = e.ChangedItem.PropertyDescriptor.Name;
    var oldValue = e.OldValue;
    var newValue = e.ChangedItem.Value;

    // 在这里实现你的日志记录逻辑
    Console.WriteLine($"Property '{changedProperty}' changed from: {oldValue} to: {newValue}");
}
```


## 最后，如果有多个产品，且有的参数相同，有的参数不同，则通过继承参数类的方法
