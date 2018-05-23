时间：2018-05-23

工作： 

1、题目功能模块多选题模型增加字段判断是单选还是多选题
增加两个字段
true_hint
false_hint

2、给个返回信息，四种情况：Flase返回信息,True返回信息,没选到对的，没选到错的
PE8规范：
类之间空两行
类中的方法之间空一行

3
inbox和notes
模型inbox外键关联lesson
序列化inbox显示字段lesson.name_module.name_course.name

notes外加关联到lesson
也可以外键关联到module和course（不级联的情况下）



