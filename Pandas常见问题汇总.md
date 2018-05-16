import pandas as pd

### 1.  csv文件保存

- 问题1：直接pd.to_csv('filename.csv')保存中文内容后，使用pd.read()读取报utf-8解析错误。
    * 用pd.to_csv('filename.csv',encoding='utf-8')保存，pd.read_csv('filename.csv',encoding='utf-8')读取。