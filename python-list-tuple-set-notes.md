# List vs Tuple vs Set

**AThar Ali** • github.com/beingatharali/learn-python-with-athar

## Golden Rule
- **List** = badalne wala dabba, order ke saath. `[]`
- **Tuple** = band dabba, order ke saath, badal nahi sakte. `()`
- **Set** = unique items ka dabba, bina order ke. `{}`

## List
```python
fruits = ["apple", "banana"]
fruits.append("mango")   # badal sakte hain
print(fruits[0])         # index se milta hai
```
- Mutable hai, duplicates allowed, index hota hai.
- Jab data badalta rahe aur order matter kare.

## Tuple
```python
point = (10, 20)
# point[0] = 99  # TypeError: tuple badal nahi sakte
```
- Immutable hai, duplicates allowed, index hota hai.
- Jab data fixed ho, jaise coordinates, ya dict ki key banana ho.

## Set
```python
nums = {1, 2, 2, 3}
print(nums)  # {1, 2, 3} duplicate gaya
```
- Mutable hai, duplicates nahi, index nahi hota.
- Jab unique items chahiye ya membership check fast chahiye.

## Comparison Table
| Point | List | Tuple | Set |
|---|---|---|---|
| Mutable | Haan | Nahi | Haan |
| Order | Haan | Haan | Nahi |
| Duplicates | Haan | Haan | Nahi |
| Index | Haan | Haan | Nahi |
| Dict key ban sakta hai | Nahi | Haan (agar andar sab immutable) | Nahi (frozenset haan) |

## Interview Traps
- `a = (1)` tuple nahi, sirf number 1 hai. Tuple ke liye comma chahiye: `(1,)`.
- Khali set `{}` nahi hota, woh dict hai. Khali set = `set()`.
- Set mein list nahi daal sakte, kyunki list unhashable hai.
- Tuple immutable hai, lekin uske andar ki list badal sakti hai.

## Ek line mein jawab
"List mutable aur ordered hai, tuple immutable aur ordered hai, set unique items rakhta hai bina order ke."
