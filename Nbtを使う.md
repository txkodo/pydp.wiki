# NBT
storage / block / entity のnbtを操作するクラス群

# パス操作
通常のminecraftのNbtパスには型はないが、pydpでのNbtパスは特定の型の値のみが入るものとして扱う

## nbtのルートパス得る
ルートパスはnbtの一番上の親となる要素で、必ずCompound型になる

ルートパスは StorageNbt / EntityNbt / BlockNbt を用いて生成する

```python
root_storage = StorageNbt('foo:bar')
root_block   = BlockNbt(Position.World(0,0,0))
root_entity  = EntityNbt(EntitySelector.S())
```

## Compoundの子要素にアクセスする
Compound型のデータはdictに似ており、文字列をキーに子要素にアクセスできる

子要素にアクセスする時にキーとともに子要素の型を明示する必要がある

```python
i = root['i',Int]
lb = root['lb',List[Byte]]
lc = root['lc',Compound]
```

Compoundの場合のみ子要素の型を省略できる
```python
c:Compound = root['a']
```

子要素のキーを省略した場合キーが自動生成される
```python
s:Compound = root[Short]
```

条件を満たす子Compound要素にアクセスする (例: foo:bar a{buz:1b})
```python
c:Compound = root.childMatch('a',Compound({'buz':Byte(1)}))
```

## List\Arrayの子要素にアクセスする
List[T]/IntArray/ByteArray型のデータはlistに似ており、数字をキーに子要素にアクセスできる

子要素の型は固定であるためキーだけでアクセスできる
```python
b = lb[0]
```

子要素のすべてにアクセスする (例: foo:bar a.b[])
```python
b = lb.all()
```

条件を満たす子Compound要素のすべてにアクセスする (例: foo:bar a.b[{buz:1b}])
```python
b = lb.filterAll(Compound({'buz':Byte(1)}))
```

# データ操作
nbtパスのデータを得る、代入するといった操作ができる

各操作はコマンド/サブコマンドとなる

## 同じ型の値を代入する

Int型にはIntとValue[Int]型がsetできる
```python
a:Int
b:Int
value:Value[Int] = Int(100)
a.Set(value) # Command
b.Set(a) # Command
```

## 値が等しいか確認する
```python
a:Int
a.isMatch(Int(100)) # ConditionSubCommand
b.notMatch(Int(100)) # ConditionSubCommand
```

## コマンドの結果を代入する
コマンドの実行結果/成功をnbtに代入する

数値型のnbtのみ有効
```python
a:Int
a.storeResult(1)  + Command.Say(hello) # SubCommand + Command -> Command
a.storeSuccess(1) + Command.Say(hello) # SubCommand + Command -> Command
```

# Nbt値

## Value[T]
T型のnbtの値を表すクラス

T型のコンストラクタに適切な値を渡すことで得られる

Valueインスタンスを直接生成しないこと

```python
# 100b
a:Value[Byte] = Byte(100)

# "Hello"
b:Value[Str] = Str("Hello")

# [10,20,30]
c:Value[List[Int]] = List[Int]([Int(10),Int(20),Int(30)])

# [10,20,30]
c:Value[Compound] = Compound({"a":Str("A"),"b":Int(10)})
```