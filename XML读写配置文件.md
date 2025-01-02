# XML读写配置文件：
## 写文件
```
  private void WriteConfig(string key, string value)
        {
            string _configFilePath = Application.StartupPath + "//PortScanConfig.xml";
            try
            {
                XmlDocument doc = new XmlDocument();
                bool fileExists = File.Exists(_configFilePath);
                if (!fileExists)
                {
                    // 如果文件不存在，则创建一个新的XML文档
                    doc.AppendChild(doc.CreateXmlDeclaration("1.0", "utf-8", null));
                    XmlElement root = doc.CreateElement("Configuration");
                    doc.AppendChild(root);
                }
                else
                {
                    // 如果文件存在，则加载现有的XML文档
                    doc.Load(_configFilePath);
                }
                // 检查是否已经存在相同的键
                XmlNode existingNode = doc.SelectSingleNode($"//Configuration/Settings/{key}");
                if (existingNode != null)
                {
                    // 如果存在，则更新值
                    existingNode.InnerText = value;
                }
                else
                {
                    // 如果不存在，则创建新的键值对
                    XmlElement settingsNode = doc.SelectSingleNode("//Configuration/Settings") as XmlElement;
                    if (settingsNode == null)
                    {
                        settingsNode = doc.CreateElement("Settings");
                        doc.DocumentElement?.AppendChild(settingsNode);
                    }
                    settingsNode.AppendChild(doc.CreateElement(key)).InnerText = value;
                }
                // 保存更改
                doc.Save(_configFilePath);
            }
            catch (Exception ex)
            {
                MessageBox.Show($"发生错误: {ex.Message}", "错误", MessageBoxButtons.OK, MessageBoxIcon.Error);
            }
        }
```
## 读文件
```
        private void ReadConfig()
        {
            string xmlFilePath = Application.StartupPath + "//PortScanConfig.xml";
            if (!File.Exists(xmlFilePath))
            {
                return;
            }
            XmlDocument xmlDoc = new XmlDocument();
            xmlDoc.Load(xmlFilePath);
            XmlNodeList nodeList = xmlDoc.DocumentElement.SelectNodes("/Configuration/Settings/*");
            foreach (XmlNode node in nodeList)
            {
                switch (node.Name)
                {
                    case "LastTime":
                        DateTime lastTime = DateTime.Parse(node.InnerText);
                        intervalDay = (DateTime.Now - lastTime).Days;
                        string formattedDate = lastTime.ToString("yyyy-MM-dd HH:mm");
                        if (lastTime.Year == DateTime.Now.Year)
                        {
                            formattedDate = lastTime.ToString("MM-dd HH:mm");
                        }
                        if (lastTime.Day == DateTime.Now.Day)
                        {
                            formattedDate = lastTime.ToString("HH:mm");
                        }
                        if (frmMain != null && !frmMain.IsDisposed)
                        {
                            frmMain.updateLabel(frmMain.lbl_lastTime, $"扫描时间：{formattedDate}");
                        }
                        break;
                    case "TotalPorts":
                        if (frmMain != null && !frmMain.IsDisposed)
                        {
                            frmMain.updateLabel(frmMain.lbl_lastScanCount, $"检测到开放端口数量：{node.InnerText}");
                        }
                        break;
                    case "AbnormalCount":
                        if (frmMain != null && !frmMain.IsDisposed)
                        {
                            frmMain.updateLabel(frmMain.lbl_lastScanAbnormalCount, $"检测到异常端口数量：{node.InnerText}");
                        }
                        break;
                    case "OtherCount":
                        if (frmMain != null && !frmMain.IsDisposed)
                        {
                            frmMain.updateLabel(frmMain.lbl_otherCount, $"扫描其它项目总数量：{node.InnerText}");
                        }
                        break;
                    case "OtherQuentionCount":
                        if (frmMain != null && !frmMain.IsDisposed)
                        {
                            frmMain.updateLabel(frmMain.lbl_otherQuesCount, $"检测到其它项目异常数量：{node.InnerText}");
                        }
                        break;
                    case "FixQuentionCount":
                        if (frmMain != null && !frmMain.IsDisposed)
                        {
                            frmMain.updateLabel(frmMain.lbl_fixQuesCount, $"已修复的异常项目数量：{node.InnerText}");
                        }
                        break;
                }
            }
        }
```