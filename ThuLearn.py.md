## 网络学堂基本元素结构

- 学期
    Semester
    - 课程集
        yeild Course:courses

- 课程
    Course
    - 课程名
        str:name
    - 课程id号
        int:id
    - 课程作业集
        yeild Work:works
    - 课程通知集
        yeild Message:messages
    - 课程文件集
        yield CourseFile:files[^1]

- 课程作业
    Work
    - 作业id       
        int:id
    - 作业名称
        str:title
    - 作业描述
        str:details
    - 作业附件
        str:file (file download link)
    - 开始时间      
        str:start_time yyyy-mm-dd
    - 结束时间
        str:end_time yyyy-mm-dd

- 课程通知
    Message
    - 标题
        str:title
    - 内容
        str:content
    - 时间
        str:time yyyy-mm-dd

- 课程文件
    #TODO
