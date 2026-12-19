# Python JSON 少儿编程教案（适合小学高年级/初中，零基础Python，45分钟课）
> 学情前提：学生已经会基础变量、列表、字典、print、文件读写；还没复杂循环也没关系，降低难度，重点建立「JSON就是用来存字典/列表的文本」这个认知
> 课程目标：听懂JSON是什么、看懂JSON格式、会用Python内置json模块做两件核心事：**字典 ↔ JSON字符串、字典 ↔ json文件**
> 教具：电脑、Python IDLE / Thonny；案例用学生熟悉的游戏、成绩、宠物数据

## 一、课程基本信息
- 课程名称：Python JSON —— 数据的“快递盒子”
- 课时：45分钟
- 适合年龄：10–14岁
- 前置知识：Python字典dict、列表list、文件open读写
- 教学难点：区分「Python字典（内存里的对象）」和「JSON字符串（文本）」；理解序列化、反序列化（不用背名词，用比喻）
- 教学重点：json.dumps()、json.loads()、json.dump()、json.load() 四个函数

## 二、教学目标
1. 知识目标
   - 知道JSON是一种通用文本格式，很多软件、游戏、网页都在用
   - 看懂JSON的结构：大括号{}、中括号[]、键值对、字符串必须双引号
   - 分清：Python字典、JSON文本、JSON文件三者区别
2. 技能目标
   - 使用 `json.dumps()`：把Python字典 → JSON字符串
   - 使用 `json.loads()`：把JSON字符串 → Python字典
   - 使用 `json.dump()`：把Python字典直接写入json文件
   - 使用 `json.load()`：从json文件读取数据变成Python字典
3. 素养目标
   - 理解数据交换：不同软件之间怎么传递数据
   - 养成规范书写数据的习惯，知道JSON有严格语法（引号、逗号不能乱写）

## 三、教学重难点
✅ 重点：4个json函数的作用、文件读写JSON
⚠️ 难点：
- Python字典可以单引号，JSON**只能双引号**（高频坑点）
- 内存里的数据（字典程序能直接用）≠ 文本字符串（只能看，不能直接当字典用）
- 区分不带s（操作文件 dump/load）、带s（操作字符串 dumps/loads）【超级重点，学生最容易混】

> 记忆口诀（给学生）：
> **s = string 字符串；不带s = file 文件**
> dumps → dump string 转字符串
> loads → load string 读字符串
> dump → 写入文件
> load → 读取文件

## 四、教学流程（45分钟）
### 0. 课前导入（5分钟）【情景引入，孩子好理解】
提问引导：
1. 我们之前写的字典，程序一关，数据就消失了，怎么把【玩家名字、等级、金币】保存下来，下次打开程序还能读？
2. 游戏、小程序怎么保存你的存档？它们大多用JSON！

比喻：
- Python字典 = 你手里的积木（程序内存里，可以直接修改）
- JSON = 积木拍好照片写在纸上的图纸（文本，发给别人，别的电脑也能看懂；纸上图纸不能直接改积木，要先还原成积木）
> 把积木变成图纸 → 序列化
> 把图纸变回积木 → 反序列化

展示一段简单JSON，让学生观察：
```json
{
  "name": "小明",
  "level": 3,
  "gold": 120
}
```
强调规则：
✅ JSON键必须**双引号**
✅ 数字不用引号
✅ 逗号分隔，最后一项不要多余逗号
❌ 不能写单引号（Python字典可以，JSON不行！）

### 1. 知识点1：导入json模块（2分钟）
> JSON不是Python自带关键字，是标准模块，必须先 import json
```python
import json
```
一句话：告诉Python，我们要使用JSON工具箱。

### 2. 知识点2：字典 ↔ JSON字符串（12分钟）
案例：游戏玩家数据
```python
import json
player = {
  "name":"小明",
  "level":3,
  "gold":120
}
```
① dumps：字典 → JSON字符串（积木→图纸文字）
```python
json_str = json.dumps(player)
print(json_str)
print(type(json_str)) # 类型是 str 字符串！
```
拓展美化输出（非常推荐，学生看着舒服）
```python
json_str = json.dumps(player, ensure_ascii=False, indent=2)
print(json_str)
```
讲解参数：
`indent=2` 换行缩进，好看；`ensure_ascii=False` 中文不乱码（必讲！）

② loads：JSON字符串 → 字典（图纸文字→积木）
```python
data = json.loads(json_str)
print(data)
print(type(data)) # dict，可以直接取 data["name"]
```
课堂小练习：让学生尝试打印 data["gold"]

> 课堂踩坑演示：故意写单引号的json字符串，让学生看报错，记住JSON强制双引号。

### 3. 知识点3：字典 ↔ JSON文件（15分钟）【本课核心实操】
#### ① json.dump() 写入json文件（保存存档）
```python
import json
player = {
  "name":"小明",
  "level":3,
  "gold":120
}
# w 写入模式
with open("player.json","w",encoding="utf-8") as f:
  json.dump(player, f, ensure_ascii=False, indent=2)
```
运行后，文件夹多出 player.json 文件，打开可以看到文本。

#### ② json.load() 读取json文件（读取存档）
```python
import json
with open("player.json","r",encoding="utf-8") as f:
  player_data = json.load(f)

print(player_data["name"])
print(player_data["gold"])
```
> 对比区分口诀再重复一遍：
> dump/load → 接收文件对象 f，操作硬盘上的 .json 文件
> dumps/loads → 接收字符串，只在程序内部使用，不碰文件

### 4. 课堂巩固小练习（7分钟）
任务：宠物信息
1. 创建字典：宠物名字、品种、年龄、是否会握手（布尔值）
2. 用dump保存到 pet.json
3. 用load读取，打印宠物名字和年龄

可选拔高：JSON里面放列表（多玩家存档）
```python
players = [
  {"name":"小明","gold":100},
  {"name":"小红","gold":200}
]
```

### 5. 课堂小结 + 易错点复盘（3分钟）
1. JSON是跨软件通用文本格式，用来存结构化数据
2. 4个函数：
   - dumps：字典→json字符串
   - loads：json字符串→字典
   - dump：字典→json文件
   - load：json文件→字典
3. 高频错误清单：
   - JSON用单引号 ❌
   - 忘记 `encoding="utf-8"`，中文乱码
   - dump/load 和 dumps/loads 搞混（有没有s！）
   - json文件最后多写逗号，解析报错

### 6. 课后作业（1分钟布置）
作业：学生自己设计一个【我的图书清单】字典，包含书名、作者、价格，保存到 book.json，再读取打印所有书名。

## 五、板书提纲（上课黑板写）
```
JSON：数据图纸
import json
带s → 字符串 string
json.dumps(字典) → json字符串
json.loads(字符串) → 字典

不带s → 文件 file
json.dump(字典, 文件) 写入json文件
json.load(文件) → 字典

JSON规则：键必须双引号！
```

## 六、拓展说明（老师备用，给接受快的孩子）
- JSON支持的数据类型：字符串、数字、布尔true/false（注意：JSON小写true，Python是True）、列表、字典；**不能直接存图片、函数**
- 简单提：网页接口、小游戏存档、配置文件都在用JSON，为以后爬虫、游戏开发铺垫

## 七、配套测试题（课堂提问用）
1. json.dumps 的作用？
2. 读取json文件用 json.load 还是 json.loads？
3. JSON里面键能不能写单引号？
4. 加什么参数可以让中文正常显示？

如果你需要，我还可以配套准备课堂PPT文案、课堂演示代码、学生任务单。要不要我按这份教案帮你做成配套授课PPT？
