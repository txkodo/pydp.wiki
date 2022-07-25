# ブロックを使う

ブロックを生成する
```python
block = Block('minecraft:diamond') # Block

block = Block('minecraft:diamond',{'foo':Str('bar')}) # Block

block = Block.customModel('minecraft:diamond',100) # Block
```

ブロックをgiveする
```python
block.Give(1) # Command
```
