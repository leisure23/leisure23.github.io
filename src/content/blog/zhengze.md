---
title: "正则匹配"
description: "这篇文章是python中的正则匹配基础"
pubDate: 2026-12-02T00:25
tags: [正则匹配, python]
---

## 引入
在分析服务器的回显时,可能会遇到回显极其复杂繁多,而所需内容在神秘小角落的情况,这时候就可以用到正则匹配  

___

## python库
完成**正则匹配**相关功能需要引入`re`库, 这是官方自带的标准库, 不用pip install下载  
```python
import re
```

除了re之外,os（系统操作）、time（时间）、pickle（反序列化）也是官方自带的标准库  

requests（发请求）、aiohttp（异步请求）是需要下载的

___

## 基础规则

### 直接匹配文本
```python
import re
text = "今天天气真好，我去打CTF了。"
result = re.search(r"CTF", text)
print(result)

# <re.Match object; span=(10, 13), match='CTF'>
```
`span`是下标范围,左闭右开,`match`是匹配的内容,`r""`的作用是禁止里面的\转义  

也可以用result.group()直接提取内容`CTF`, 也可以用result.span()提取下标`(10, 13)`  

如果没找到就会返回None

### 通配符
有的时候我们需要的内容是嵌在某些特定的序列里面的, 这时候就可以用到通配符  

常见通配符:  
`.` -> 匹配除了\n换行符之外的任何一个字符,
`\d` -> 匹配任何一个数字,
`\w` -> 匹配一个字母,数字,下划线,
`\s` -> 匹配一个空白符,
`[^<]` -> 不是 `<` 的字符,

`\d`、`\w`、`\s` 如果换成大写，表示匹配非这类字符（如 `\D` 匹配非数字）

### 量词
前面的通配符只能匹配一个字符, 要想多个字符,就要用量词  

常见量词:
`+` -> 出现一次或多次(至少一次)
- 例子：\d+
能匹配：1、123、999999.

`*` -> 出现0次或多次(有就全拿,没有就没有)

`?` -> 出现0次或1次(有或没有,最多一个)
- 例子：https?
  能匹配：http、https。（s 可以有 1 个，也可以没有）。

`{n,m}` -> 精确控制次数
- {6}：必须精确出现 6 次。比如 \d{6} 用来匹配 6 位数的验证码。
{2,5}：出现 2 到 5 次 都行。
{3,}：至少出现 3 次，上不封顶。  

### 分组提取
有的时候再一句内容中有多个信息需要被提取, 就可以用到分组提取  

用括号把信息括起来,就可以达到这种效果  

```python
import re

text = "姓名：张三，年龄：25，学号：123456"
pattern = r"姓名：(.*?)，年龄：(\d+)，学号：(\d+)"

match = re.search(pattern, text)

if match:
    # 0 是特殊的, 代表“不带组号的整个匹配”
    print("group(0):", match.group(0))
    # 输出：姓名：张三，年龄：25，学号：123456

    # 1 对应第一个左括号
    print("group(1):", match.group(1))  # 输出：张三

    # 2 对应第二个左括号
    print("group(2):", match.group(2))  # 输出：25

    # 3 对应第三个左括号
    print("group(3):", match.group(3))  # 输出：123456
```  

___


## 贪婪模式
还记得量词`*`和`+`吗, 前者是匹配零次或多次, 后者是一次或多次, 那么,到底是几次呢?  

Python 正则引擎的默认性格就是**贪婪**, 如果能够匹配多个字符, 那么他就会尽可能的匹配多个字符  

具体的,我想匹配这个`<a>.*</a>`, 文本为`<a>hello</a><a>world</a>`, 那么他就会从第一个匹配到的字符`<a>`开始, 一直吃到字符结尾, 然后在一个一个吐出来,找到最后一个`</a>`,结束, 这个过程的官方名叫**回溯**

`?`加在量词后面,能使这个量词变懒惰, 比如`<a>.*?</a>`, 非贪婪模式下, 从第一个`<a>`开始, 到第一个`</a>`结束  

有一个演示网站可以展示**回溯**这个过程(https://regex101.com/), 有条件可以看看, 我没登录,看不了qaq, 然后让dsh搓了一个简易版html网页[回溯可视化](https://leisure23.github.io/tools/backtrack-visualizer.html), 详见小工具专栏  

___

## re.findall()
使用`re.search()`一次只能找一个,来用`re.findall()`吧,能一次找好多个  

- re.search：找第一个. 只要找到第一个符合的, 就返回一个 Match 对象（需要用 .group() 提取）。

- re.findall：找所有. 扫描整个文本, 把所有符合的全部抠出来. 直接返回一个列表（List）

```python
import re
text = "电话1：13811112222，电话2：13933334444，电话3：15055556666"

# 只能拿到第一个
match = re.search(r"(\d{11})", text)
print(match.group(1)) 
# 输出：13811112222

# 直接返回一个列表，全给你
phones = re.findall(r"(\d{11})", text)
print(phones)
# 输出：['13811112222', '13933334444', '15055556666']
```
接下来是findall的一种易混淆情况
```python
import re

text = "姓名:张三-25, 姓名:李四-30"

print("目标文本:", text)
print("-" * 40)

# 情况 A：正则里没有括号
# 结果：返回一个列表，包含完整匹配到的字符串
res_a = re.findall(r"姓名:.*?-\d+", text)
print("情况 A（无括号）:")
print(res_a)
# 输出: ['姓名:张三-25', '姓名:李四-30']



# 情况 B：正则里有一个括号
# 结果：只提取括号里的内容，返回一维列表
res_b = re.findall(r"姓名:(.*?)-\d+", text)
print("\n情况 B（1个括号）:")
print(res_b)
# 输出: ['张三', '李四']



# 情况 C：正则里有多个括号
# 结果：提取所有括号的内容，返回元组组成的列表
res_c = re.findall(r"姓名:(.*?)-(\d+)", text)
print("\n情况 C（2个括号）:")
print(res_c)
# 输出: [('张三', '25'), ('李四', '30')]
# 如果想进一步处理数据,用for name, age in res_c:
```  

___

## re.sub()
这个语句可以批量更换目标字符串的内容  

re.sub(正则规则, 替换成什么, 目标文本), 我们直接来看下面几个例子

```python
import re

# 如何把所有的空格、换行符全部清空
text = " \n\t 4DSNFHQ7 \n "
clean_code = re.sub(r"\s+", "", text)	# 这个+会将多个空白符当成一个整体
print(clean_code) 
# 输出: 4DSNFHQ7

# 如何把网页源码里的所有 HTML 标签全部去掉
html = "<div>你好</div><p>世界</p>"
plain_text = re.sub(r"<.*?>", "", html)
print(plain_text)
# 输出: 你好世界

# 把脏数据替换成你想要的数据
text = "flag{hacker_123}"
new_text = re.sub(r"hacker", "winner", text)
print(new_text)
# 输出: flag{winner_123}
```

___

## 转义字符
再实际匹配信息的时候, 可能会遇到特殊情况  

如果你在网页里，遇到了一个句号（比如 IP 地址 192.168.1.1），你直接写`.`，正则会把它当成“任意字符”。这就乱套了。  

解决办法呢,就是在正则通配符前加`\`  

```python
import re

# 准备测试文本：里面有真正的 .txt 文件，也有用来搞破坏的 atxt、1txt
text = "文件列表：file1.txt, file2.txt, file3_atxt, file4_1txt, image.jpg"

res_error = re.findall(r".txt", text)
print(res_error)
# 运行结果：['.txt', '.txt', 'atxt', '1txt']

res_correct = re.findall(r"\.txt", text)
print(res_correct)
# 运行结果：['.txt', '.txt']


# 这道题中如何完整提取文件名（带 .txt 后缀）
res_filename = re.findall(r"\w+\.txt", text)
print(res_filename)
# 运行结果：['file1.txt', 'file2.txt']
```

- 注意：在 Python 里写正则，永远别忘了外面套 r""，这样 \. 才能原样传给正则引擎。  

___

## 最后,re.S
很多情况下,网页内容是跨行的,而`.`默认不匹配换行符, 这时候就可以在re.search()内加一个re.S  

```python
import re

text = """<div class="secret">
    flag{this_is_a_test}
</div>"""

print(re.search(r'<div class="secret">(.*?)</div>', text)) 
# 返回 None：因为 . 遇到换行符就停了

print(re.search(r'<div class="secret">(.*?)</div>', text, re.S).group(1).strip())
# 成功匹配：加上了 re.S 就能把空白符包含在里面
# 而后的这个strip(),作用是去除字符串首尾的所有空白符
# 输出: flag{this_is_a_test}
```

对了, [^<]代表不是 < 的字符, 能匹配换行最常用的,就是类似这样的结构`r'<div>([^<]+)</div>'`





