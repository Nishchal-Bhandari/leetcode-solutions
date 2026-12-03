# 344. Reverse String
  
<br>**Problem:** https://leetcode.com/problems/reverse-string/<br>

**Difficulty:** Easy<br>
**Topics:** Two Pointers, String<br>
**Language:** python3<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-03 14:37 local time

**Runtime:** 0 ms (beats 100%)
**Memory:** 23.5 MB (beats 20.23200000000002%)


<!-- leetgit:submissionId=2208513741 codeHash=5b06da07ce854a2fcc2c93b65897ae840ff26bb220947c36776a856a0ddecf8e notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```python3
class Solution:
    def reverseString(self, s: list[str]) -> None:
        """
        Do not return anything, modify s in-place instead.
        """
        s[:]=s[::-1]
        return
```
