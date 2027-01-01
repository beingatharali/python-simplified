# Shallow Copy vs Deep Copy

**AThar Ali** • github.com/beingatharali/learn-python-with-athar

## Golden Rule
- **Shallow copy** = sirf bahar wala dabba naya, andar wale dabbe shared.
- **Deep copy** = bahar bhi naya, andar ke saare dabbe bhi naye.

## Assignment copy nahi hai
```python
a = [1, 2, 3]
b = a
b.append(4)
print(a)  # [1, 2, 3, 4]
```

## Shallow Copy
`copy.copy(a)`, `a.copy()`, `a[:]`, `list(a)` — sab shallow hain.
```python
import copy
a = [[1, 2], [3, 4]]
s = copy.copy(a)
s[0].append(99)
print(a)  # [[1, 2, 99], [3, 4]]
```

## Deep Copy
```python
import copy
a = [[1, 2], [3, 4]]
d = copy.deepcopy(a)
d[1].append(88)
print(a)  # [[1, 2], [3, 4]]  safe!
```

## Kab kaunsi?
- Flat data (sirf number/string) → shallow, fast hai.
- Nested list/dict aur original safe rakhna hai → deep, lekin slow aur zyada memory.

## Interview Traps
- `a[:]` deep copy nahi, shallow hai.
- `[[0]*3]*3` mein teeno rows ek hi list hain; sahi: `[[0]*3 for _ in range(3)]`.
- Tuple mein `.copy()` nahi hota, lekin tuple ke andar ki list badal sakti hai.

## Ek line mein jawab
"Shallow copy sirf top-level object ki copy banata hai, nested objects shared rehte hain; deep copy poori nested structure ki independent copy banata hai."
