# Python Methods Interview Notes
## append, insert, extend, remove, pop, discard, union, intersection, difference, update
### List • Tuple • Set • Frozenset • Dictionary

## Golden Rule (Interview mein ye bolna)
- **Jo method original ko badalta hai (in-place), woh aam taur par `None` return karta hai.**
  append, insert, extend, remove, discard, update → **None**
- **Jo method kuch nikaal kar deta hai ya naya banata hai, woh value return karta hai.**
  pop → nikli hui value | union, intersection, difference → **naya set**

## Kahan kya hota hai — Ek Nazar Mein

| Method | List | Tuple | Set | Frozenset | Dictionary | Return |
|---|---|---|---|---|---|---|
| append(x) | ✅ end mein 1 item | ❌ | ❌ (add use karo) | ❌ | ❌ | None |
| insert(i, x) | ✅ index par | ❌ | ❌ | ❌ | ❌ | None |
| extend(iterable) | ✅ saare items | ❌ | ❌ (update) | ❌ | ❌ | None |
| add(x) | ❌ | ❌ | ✅ 1 item | ❌ | ❌ | None |
| remove(x) | ✅ value se, na mile to ValueError | ❌ | ✅ value se, na mile to KeyError | ❌ | ❌ (pop/del) | None |
| discard(x) | ❌ | ❌ | ✅ value se, na mile to chup (no error) | ❌ | ❌ | None |
| pop() | ✅ last ya index se, value return | ❌ | ✅ koi bhi ek, value return | ❌ | ✅ key se, value return | **Value** |
| update(...) | ❌ (extend) | ❌ | ✅ kai items add | ❌ | ✅ key-value add/change | None |
| union / \| | ❌ | ❌ | ✅ naya set | ✅ naya frozenset | ❌ (dict mein `\|` Python 3.9+) | **Naya set** |
| intersection / & | ❌ | ❌ | ✅ common items | ✅ | ❌ | **Naya set** |
| difference / - | ❌ | ❌ | ✅ sirf pehle wale | ✅ | ❌ | **Naya set** |

## List — Badalne wali list (Mutable, Ordered)
```python
nums = [1, 2]
nums.append(3)        # [1, 2, 3]      ek item end mein, return None
nums.insert(0, 0)     # [0, 1, 2, 3]   index 0 par ghusaya, return None
nums.extend([4, 5])   # [0,1,2,3,4,5]  iterable ke saare items, return None
nums.append([6, 7])   # [..., [6, 7]]  poori list ek item ban gayi! (interview trap)
nums.remove(0)        # value 0 hataya, return None; na mile to ValueError
x = nums.pop()        # last item nikla aur x mein mila (value return)
y = nums.pop(0)       # index 0 wala nikla aur y mein mila
```
- append vs extend: append = **ek dabba** rakha (list bhi ek dabba), extend = **dabba khol kar saaman** rakha.
- remove value se hatata hai, pop index se nikaal kar deta hai.

## Tuple — Pakki list (Immutable, Ordered)
- append, insert, extend, remove, pop — **kuch nahi hota**, kyunki tuple badalta hi nahi.
- Naya chahiye to naya banao: `t = t + (4,)` ya `t = (*t, 4)`
- Interview line: "Tuple immutable hai, isliye uske paas sirf count() aur index() hain."

## Set — Unique items (Mutable, Unordered)
```python
s = {1, 2, 3}
s.add(4)              # {1,2,3,4}  ek item, return None (append nahi hota set mein)
s.update([5, 5, 6])   # {1..6}     kai items, duplicate ignore, return None
s.remove(6)           # hataya, return None; na mile to KeyError
s.discard(99)         # na mile to bhi chup, koi error nahi, return None
x = s.pop()           # koi bhi ek item nikla, value return (order fix nahi!)
```
- remove vs discard: **remove = gussa karta hai (error), discard = shaant rehta hai.**
- Set mein insert/append nahi, kyunki set mein order/index hota hi nahi.

## Set Operations — Naya set banta hai, purana nahi badalta
```python
a = {1, 2, 3}; b = {3, 4}
a.union(b)         # {1,2,3,4}  sab mila kar        a | b
a.intersection(b)  # {3}        sirf common        a & b
a.difference(b)    # {1,2}      a mein hai, b mein nahi   a - b
# a aur b waise ke waise rahe — ye methods value (naya set) return karte hain
a.update(b)        # a khud badal gaya {1,2,3,4}, return None
```
- union/intersection/difference = **naya set return**, update = **original badla, None return**.

## Frozenset — Jama hua set (Immutable Set)
- add, remove, discard, pop, update — **kuch nahi**, kyunki frozen hai.
- union, intersection, difference — **hote hain**, naya frozenset return karte hain.
- Fayda: dictionary ki key ya dusre set ke andar use ho sakta hai (hashable hai).

## Dictionary — Key-Value jodi (Mutable)
```python
d = {"name": "AThar"}
d["city"] = "Bangalore"        # naya key add / purana change
d.update({"age": 30})          # kai key-value ek saath, return None
x = d.pop("age")               # key hataya, value x mein mili
y = d.pop("xyz", None)         # key na ho to default None, error nahi
del d["city"]                  # key hataya, kuch return nahi
```
- Dictionary mein append/insert/extend/remove/discard nahi hote.
- pop key se hota hai; bina default ke missing key par KeyError.

## Interview Traps (yeh pakka poochha jata hai)
1. `x = [1,2].append(3)` → x = **None** hai, list nahi!
2. `append([4,5])` list ko ek item banata hai, `extend([4,5])` items alag-alag jodta hai.
3. Set ka `pop()` koi bhi item de sakta hai — "last" bolna galat hai.
4. `remove` error deta hai, `discard` nahi — sirf set mein discard hota hai.
5. `union` naya set deta hai, `update` purane ko badal kar None deta hai.
6. Tuple aur frozenset immutable hain — badalne wale methods hi nahi hain.
7. Dictionary `pop` mein default de do to KeyError se bach jaoge.

## Ek Line Mein Yaad Rakho
**Badla to None, nikla ya naya bana to value.**
