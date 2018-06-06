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
完整实例[解析XML]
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
    # child是嵌套的，我们可以通过索引访问特定的子节点：>>> root [0] [1] .text'2008'


a = test()
print(a)

结果:
(Desginenv) charolimdeMacBook-Air:accounts charolim$ python test_xml.py
data {}
country {'name': 'Liechtenstein'}
country {'name': 'Singapore'}
country {'name': 'Panama'}
None
改为：
 def test():
    tree = ET.parse('country_data.xml')
    root = tree.getroot()
    # root = ET.fromstring(root)

    print(root.tag, root.attrib)
    for child in root:
        print(child.tag, child.attrib)
    text = root[0][1].text
    print(text)
    text2 = root[1][2].text
    print(text2)
结果：
data {}
country {'name': 'Liechtenstein'}
country {'name': 'Singapore'}
country {'name': 'Panama'}
2008
59900
None
小结:二维数组我的理解
country  country
 rank=1      rank=2
 year=2008   year=2008
```
完整实例[查找元素]
```

def test():
    tree = ET.parse('country_data.xml')
    root = tree.getroot()
    # root = ET.fromstring(root)
    for neighbor in root.iter('neighbor'):
        print(neighbor.attrib)
    for country in root.findall('country'):
        rank = country.find('rank').text
        name = country.get('name')
        print(name, rank)


a = test()
print(a)

结果
{'name': 'Austria', 'direction': 'E'}
{'name': 'Switzerland', 'direction': 'W'}
{'name': 'Malaysia', 'direction': 'N'}
{'name': 'Costa Rica', 'direction': 'W'}
{'name': 'Colombia', 'direction': 'E'}
Liechtenstein 1
Singapore 4
Panama 68
None
{'name': 'Austria', 'direction': 'E'}
{'name': 'Switzerland', 'direction': 'W'}
{'name': 'Malaysia', 'direction': 'N'}
{'name': 'Costa Rica', 'direction': 'W'}
{'name': 'Colombia', 'direction': 'E'}
Liechtenstein 1
Singapore 4
Panama 68
None

```
完整实例【修改XML文件】
```
ElementTree提供了一种构建XML文档并将其写入文件的简单方法。
ElementTree.write（）方法用于此目的。
一旦创建，可以通过直接**更改其字段**（如Element.text），**添加和修改属性**（Element.set（）方法）以及**添加新的子元素**（例如使用Element.append（））来操作Element对象。）
假设我们想为每个国家的等级添加一个等级，并将更新后的属性添加到rank元素中：>>> for root.iter（'rank'）中的排名：
test_xml.py
import xml.etree.ElementTree as ET


def test():
    tree = ET.parse('country_data.xml')
    root = tree.getroot()
    # root = ET.fromstring(root)
    for rank in root.iter('rank'):
        new_rank = int(rank.text) + 1
        rank.text = str(new_rank)
        rank.set('updated', 'yes')
    s=tree.write('output.xml')
    print(s)
a = test()
print(a)

a = ET.Element('a')

输出的output.xml
<data>
    <country name="Liechtenstein">
        <rank updated="yes">2</rank>
        <year>2008</year>
        <gdppc>141100</gdppc>
        <neighbor direction="E" name="Austria" />
        <neighbor direction="W" name="Switzerland" />
    </country>
    <country name="Singapore">
        <rank updated="yes">5</rank>
        <year>2011</year>
        <gdppc>59900</gdppc>
        <neighbor direction="N" name="Malaysia" />
    </country>
    <country name="Panama">
        <rank updated="yes">69</rank>
        <year>2011</year>
        <gdppc>13600</gdppc>
        <neighbor direction="W" name="Costa Rica" />
        <neighbor direction="E" name="Colombia" />
    </country>
</data>

Element.remove():
我们可以使用elelement .remove()删除元素。假设我们要去除所有排名高于50的国家:
test_xml.py
import xml.etree.ElementTree as ET


def test():
    tree = ET.parse('country_data.xml')
    root = tree.getroot()
    for country in root.findall('country'):
        rank = int(country.find('rank').text)
        if rank > 50:
            root.remove(country)
        tree.write('output.xml')
a = test()
print(a)

a = ET.Element('a')
output.xml
<data>
    <country name="Liechtenstein">
        <rank>1</rank>
        <year>2008</year>
        <gdppc>141100</gdppc>
        <neighbor direction="E" name="Austria" />
        <neighbor direction="W" name="Switzerland" />
    </country>
    <country name="Singapore">
        <rank>4</rank>
        <year>2011</year>
        <gdppc>59900</gdppc>
        <neighbor direction="N" name="Malaysia" />
    </country>
    </data>



```
Building XML documents
```
SubElement() 
a = ET.Element('a')
# ET.Element创建一个根节点，标签为a
b = ET.SubElement(a, 'b')
# ET.SubElement在根节点a下建立子节点
c = ET.SubElement(a, 'c')
d = ET.SubElement(c, 'd')
ET.dump(a)
# 序列化


```

解析XML名称空间
```
country_data.xml
<?xml version="1.0"?>
<actors xmlns:fictional="http://characters.example.com"
        xmlns="http://people.example.com">
    <actor>
        <name>John Cleese</name>
        <fictional:character>Lancelot</fictional:character>
        <fictional:character>Archie Leach</fictional:character>
    </actor>
    <actor>
        <name>Eric Idle</name>
        <fictional:character>Sir Robin</fictional:character>
        <fictional:character>Gunther</fictional:character>
        <fictional:character>Commander Clement</fictional:character>
    </actor>


text_xml.py
import xml.etree.ElementTree as ET


def test():
    root = ET.parse('country_data.xml')
    # root = tree.getroot()
    # root = ET.fromstring(tree)
    # prefix: sometag
    for actor in root.findall('{http://people.example.com}actor'):
        name = actor.find('{http://people.example.com}name')
        print(name.text)
        for char in actor.findall('{http://characters.example.com}character'):
            print (' |-->', char.text)


test()
结果:
John Cleese
 |--> Lancelot
 |--> Archie Leach
Eric Idle
 |--> Sir Robin
 |--> Gunther
 |--> Commander Clement

```

PE8规范
```
1、别名大写
类型别名由简单变量赋值来定义：Url = strdef retry（url：Url，retry_count：int） - > None：...


```
dump函数：http://python3-cookbook-personal.readthedocs.io/zh_CN/latest/c06/p02_read-write_json_data.html
http://www.runoob.com/python/python-json.html
https://www.liaoxuefeng.com/wiki/001374738125095c955c1e6d8bb493182103fac9270762a000/00138683221577998e407bb309542d9b6a68d9276bc3dbe000