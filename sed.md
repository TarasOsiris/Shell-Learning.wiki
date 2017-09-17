What is it?

Sed is the ultimate **s**tream **ed**itor.

# s for substitution

---

Substitute `day` for `night` in the `oldfile.txt` and write output into `newfile.txt`

```sh
# 1
sed s/day/night/ <oldfile.txt >newfile.txt

# 2 the same
sed s/day/night/ oldfile.txt >newfile.txt

# 3
echo day | sed s/day/night/ 

# 4 Proper syntax (best practices) ALWAYS USE QUOTES!
sed 's/day/night/' oldfile.txt >newfile.txt
```

## Example Explained

`sed 's/one/ONE/' <file`

| Part | Explanation |
|-|-|
| `s`	  | Substitute command |
| `/../../` |	  Delimiter | 
| `one`	  | Regular Expression Pattern Search Pattern |
| `ONE`	  | Replacement string |

---

# Using `&` as the matched string

`&` will become the matched string

`sed 's/[a-z]*/(&)/' <old >new` - put parentheses around first found word

---

Double the first found number

Input: `echo "123 abc" | sed 's/[0-9]*/& &/'`

Input: `echo "123 abc" | sed 's/[0-9][0-9]*/& &/'` - make sure we match a number
Output: `123 123 abc`
