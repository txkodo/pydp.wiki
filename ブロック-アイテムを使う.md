# ブロック/アイテムを使う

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

# ブロックを使う

ブロックを生成する

```python
block = Block('minecraft:oak_log') # Block

block = Block('minecraft:oak_log',blockstates={'axis':'x'}) # Block

block = Block('minecraft:',nbt={'Command':Str('say hello')}) # Block
```

ブロックを設置する
```python
block.SetBlock(Position.World(0,0,0)) # Command
```

ブロックを検証する
```python
block.IfBlock(Position.World(0,0,0)) # ConditionSubCommand
```