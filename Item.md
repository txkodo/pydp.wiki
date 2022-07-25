# アイテムを使う

アイテムを生成する
```python
item = Item('minecraft:diamond') # Item

item = Item('minecraft:diamond',{'foo':Str('bar')}) # Item

item = Item.customModel('minecraft:diamond',100) # Item
```

アイテムをgiveする
```python
item.Give(1) # Command
```
