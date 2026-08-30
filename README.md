

# SillyTavern 角色卡转换工具

这是一个基于Streamlit的工具，用于在SillyTavern的PNG角色卡和JSON文件之间进行转换。

## 功能

- **PNG转JSON**：从SillyTavern格式的PNG角色卡中提取JSON数据
- **JSON转PNG**：将JSON数据嵌入PNG图像，创建SillyTavern格式的角色卡
- **替换角色卡图片**：保留角色数据的同时替换角色卡的图像
- **编辑角色卡**：修改JSON数据、查找替换文本、清空creator相关信息

## 安装与使用

1. 确保已安装Python 3.7+
2. 安装依赖项：
   ```
   pip install -r requirements.txt
   ```
3. 运行应用程序：
   ```
   streamlit run app.py
   ```
4. 在浏览器中访问应用（通常是 http://localhost:8501）

## 技术细节

该应用基于对SillyTavern角色卡格式的分析，支持以下技术特性：

- 支持SillyTavern的v2(chara)和v3(ccv3)格式
- 使用PNG的tEXt块存储Base64编码的角色数据
- 保留原始图像质量
- 兼容SillyTavern的角色卡导入/导出功能

## 工作原理

SillyTavern的角色卡使用PNG的tEXt数据块来存储角色信息：

1. **读取过程**：
   - 解析PNG文件，找到tEXt块
   - 提取keyword为"chara"或"ccv3"的文本块
   - Base64解码文本内容，得到JSON字符串

2. **写入过程**：
   - 创建或使用现有PNG图像
   - 将角色数据JSON字符串Base64编码
   - 添加keyword为"chara"和"ccv3"的tEXt块到图像中
   - 保存为PNG格式

## 注意事项

- 确保JSON数据符合SillyTavern的角色卡格式要求
- 上传的图片将被转换为PNG格式
- 处理大图像时可能需要一些时间
