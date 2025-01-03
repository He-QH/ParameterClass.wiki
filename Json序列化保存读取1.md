XML的序列化如果存在特殊字符时，会导致配置文件的参数全部丢失，Json没有这个问题
```
  public   class DemoClass
    {
        int _number;
       
        public int Number
        {
            get
            {
                return _number;
            }
            set { _number = value; }
        }
        [JsonIgnore]
        public string Test { get; set; }

        public Summary SummaryA { get; set; }
        public enum Summary
        {
            Cold, Cool, Warm, Hot
        }
        public DemoClass()
        {
            Number = 1;
            Test = "ASD";
            SummaryA = Summary.Hot;
        }
        /// <summary>
        /// 将对象序列化为JSON并保存到文件
        /// </summary>
        /// <param name="obj">要序列化的对象</param>
        /// <param name="filePath">文件路径</param>
        public static bool SaveObjectToFile<T>(T t, string filePath) where T : new()
        {
            try
            {
                // 确保 t 不是 null，以避免序列化 null 对象
                if (t == null)
                {
                    throw new ArgumentNullException(nameof(t), $"无法序列化 {typeof(T).Name} 类型的 null 对象");
                }
                // 检查文件路径是否为空或无效
                if (string.IsNullOrWhiteSpace(filePath))
                {
                    throw new ArgumentException("文件路径不能为空或仅包含空白字符", nameof(filePath));
                }
                if (!File.Exists(filePath))
                {
                    Directory.CreateDirectory(filePath);
                }
                // 序列化对象 t 到 JSON 字符串，并使用缩进格式使字符串更易读。
                string jsonString = JsonConvert.SerializeObject(t, Formatting.Indented);

                // 将 JSON 字符串写入文件。
                File.WriteAllText(filePath, jsonString);

                return true;
            }
            catch (Exception ex)
            {
                // 显示错误信息给用户，并返回 false 表示保存失败。
                MessageBox.Show("保存到文件失败: " + ex.Message);
                return false;
            }
        }

        /// <summary>
        /// 从文件中读取JSON并反序列化为对象
        /// </summary>
        /// <typeparam name="T">目标对象类型</typeparam>
        /// <param name="filePath">文件路径</param>
        /// <returns>反序列化后的对象</returns>
        public static T LoadObjectFromFile<T>(string filePath) where T : new()
        {
            T t = default(T);
            try
            {
                // 检查文件路径是否为空或无效
                if (string.IsNullOrWhiteSpace(filePath))
                {
                    throw new ArgumentException("文件路径不能为空或仅包含空白字符", nameof(filePath));
                }
                if (!File.Exists(filePath))
                {
                    throw new ArgumentException($"文件不存在: {filePath}", nameof(filePath));
                   
                }
                else
                {
                    string jsonString = File.ReadAllText(filePath );
                    return JsonConvert.DeserializeObject<T>(jsonString);
                }
            }
            catch (Exception ex)
            {
                MessageBox.Show("读取文件失败: " + ex.Message);
                t = new T();
            }
            return t;
        }
        private static string configFileFolder= Path.Combine(Application.StartupPath, "DemoClass");
        public static DemoClass Load(string recipeName)
        {
            DemoClass demoClass=new DemoClass ();
            try
            {
                demoClass = LoadObjectFromFile<DemoClass>(GetRecipeFolderPath(recipeName));
            }
            catch (Exception ex)
            {
                MessageBox.Show("加载参数对象失败："  + ex.Message);
            }
            return demoClass;
        }
        public bool Save(string recipeName)
        {
            return SaveObjectToFile(this, GetRecipeFolderPath(recipeName));
        }
        static string GetRecipeFolderPath(string recipeName)
        {
            return Path.Combine(configFileFolder, recipeName+".json");
        }
    }
```