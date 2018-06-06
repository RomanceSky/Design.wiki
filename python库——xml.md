[教程](https://docs.python.org/2/library/xml.etree.elementtree.html#tutorial)
```
XML:一种固有的分层数据格式，用树来表示它是最自然的方式。
ET有两个类用于此目的 -  
ElementTree将整个XML文档表示为树，Element表示此树中的单个节点。
ElementTree级别：
    与整个文档的交互（读取和写入文件）通常在ElementTree级别完成。
元素级别：
    与单个XML元素及其子元素的交互是在元素级别完成的。

解析XML

```
完整实例
```
country_data.xml

<?xml version="1.0"?>
<data>
    <country name="Liechtenstein">
        <rank>1</rank>
        <year>2008</year>
        <gdppc>141100</gdppc>
        <neighbor name="Austria" direction="E"/>
        <neighbor name="Switzerland" direction="W"/>
    </country>
    <country name="Singapore">
        <rank>4</rank>
        <year>2011</year>
        <gdppc>59900</gdppc>
        <neighbor name="Malaysia" direction="N"/>
    </country>
    <country name="Panama">
        <rank>68</rank>
        <year>2011</year>
        <gdppc>13600</gdppc>
        <neighbor name="Costa Rica" direction="W"/>
        <neighbor name="Colombia" direction="E"/>
    </country>
</data>

test_xml.py

import xml.etree.ElementTree as ET


def test():
    tree = ET.parse('country_data.xml')
    root = tree.getroot()
    # root = ET.fromstring(root)

    print(root.tag, root.attrib)
    for child in root:
        print(child.tag, child.attrib)


a = test()
print(a)

结果:
(Desginenv) charolimdeMacBook-Air:accounts charolim$ python test_xml.py
data {}
country {'name': 'Liechtenstein'}
country {'name': 'Singapore'}
country {'name': 'Panama'}
None

```


PE8规范
```
1、别名大写
类型别名由简单变量赋值来定义：Url = strdef retry（url：Url，retry_count：int） - > None：...


```