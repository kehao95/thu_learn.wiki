## 网络学堂基本元素结构

|元素|标识符|类型|
|--:|:--|:--|
|<br>|
|**学期**|Semester|class|
|课程集|courses|yeild Course|
|<br>|
|**课程**|Course|class|
| 名 |name| str|
| id号  |id| int|
| 作业集 |works| yeild Work|
| 通知集 |messages| yeild Message|
| 文件集 |files| yield CourseFile|
|<br>|
| **课程作业**|Work|class|
| id|id|int|
| 名称|title|str|
| 描述|details|str|
| 附件|file |str (file download link)|
| 开始时间|start_time|str (yyyy-mm-dd)|
| 结束时间|end_time|str (yyyy-mm-dd)|
|<br>|
| **课程通知**| Message|   class|
| 标题|title|        str|
| 内容|content|        str|
| 时间|time|        str (yyyy-mm-dd)|
|<br>|
| **课程文件**| TODO||
