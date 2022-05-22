使用插件注册合成表拥有极强的拓展和更多功能!如有需要请查阅[开发人员Developer](https://github.com/lanzhi6/BluestarCraft/wiki/开发人员Developer)

Use plugin to register recipe has strong expansion and more functions!​If necessary, please refer to[开发人员Developer](https://github.com/lanzhi6/BluestarCraft/wiki/开发人员Developer)

# 打开高级工作台Open crafting table
 1. 制作高级工作台(4个钻石一个工作台)
 1. Make a advanced crafting table(Four diamonds and one crafting table)

  ![高级工作台](https://user-images.githubusercontent.com/90564167/169694365-e72b5f19-9288-47c7-b20a-e960bebc9388.png)

 2. 用高级工作台点击工作台,即可打开高级工作台界面
 2. click crafting tables whith the advanced crafting table to open the advanced crafting table GUI

  ![工作台GUI](https://user-images.githubusercontent.com/90564167/169694661-9025859d-e52a-44a8-b14e-92c2f19dd183.gif)

 3. 像普通工作台那样合成
 3. Use it like common crafting table

# 配置文件内注册合成表Register in configuration
 1. 打开```plugins\BluestarCraft\recipe.yml```
 1. Open ```plugins\BluestarCraft\recipe.yml```
```yaml
#这是默认的文件This is the default
shaped: #有序的合成表shaped recipe
  recipe1: #合成表名称,不能重名Recipe's name,​cannot duplicate name
    shape: #5*5的合成表,可以不满5行 5*5recipe,can have less than 5
      - '  a'
      - ' aaa'
      - 'aaaaa'
      - ' aaa'
      - '  a'
    result: 'minecraft:diamond_block' #合成结果 The result
    amount: 2 #结果的数量 the amount of result
    ingredient:
      a: 'minecraft:diamond' #合成表中的物品解释 Item of character in result
shapeless: #无序的 shapeless recipe
  recipe2: #名字name
    ingredient: #所需物品和数量 Needed item and amount
      diamond: 20
    result: 'minecraft:diamond_block' #合成结果 The result
    amount: 5 #结果的数量 the amount of result
  abcd: .....
  dcba: .....
```




