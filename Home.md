 Welcome to the doctotext wiki!

# Doctotext 介绍
  Doctotext  是一个识别文件类型，并解析出文件内容和文件属性的 c++ 源码

## 支持的文件类型
  DOC, XLS, XLSB, PPT, RTF, ODF (ODT, ODS, ODP),
  OOXML (DOCX, XLSX, PPTX), iWork (PAGES, NUMBERS, KEYNOTE),
  ODFXML (FODP, FODS, FODT), PDF, EML and HTML documents to plain text.

## 注意事项
0. 官方最后更新的版本: doctotext-4.0-20140202 
 
1. 不支持解析嵌套文件,只能获取第一层的文件内容(eml除外)

2. 源码编译过程中会有很多的 #warning TODO: XXX , 这些都是程序中还没有做的
   准备逐步完善的地方

3. doctotext.c 中的解析文件内容的printf 打印最好别修改，因为会造成运行自动化测
    测试时的错误

4. 这个代码是在官方最后更新的版本基础上自己维护的版本
   开发环境是: centos6.5 开发版
     开发工具: eclipse-cpp-Mars Release (4.5.0)