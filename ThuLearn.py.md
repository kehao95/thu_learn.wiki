## 网络学堂基本元素结构



|元素|标识符|类型|
|--:|:--|:--|
|<br>|
|**学期**|Semester|class|
|课程集|courses|yeild Course|
|<br>|
|**课程**|Course|class|
| 课程名 |name| str|
| 课程id号  |id| int|
| 课程作业集 |works| yeild Work|
| 课程通知集 |messages| yeild Message|
| 课程文件集 |files| yield CourseFile|
|<br>|
| **课程作业**|Work|class|
| 作业id|id|int|
| 作业名称|title|str|
| 作业描述|details|str|
| 作业附件|file |str (file download link)|
| 作业开始时间|start_time|str (yyyy-mm-dd)|
| 作业结束时间|end_time|str (yyyy-mm-dd)|
|<br>|
| **课程通知**| Message|   class|
| 通知标题|title|        str|
| 通知内容|content|        str|
| 通知时间|time|        str (yyyy-mm-dd)|
|<br>|
| **课程文件**| TODO||
