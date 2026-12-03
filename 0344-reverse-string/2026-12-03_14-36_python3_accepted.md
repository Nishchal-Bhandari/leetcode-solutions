# 344. Reverse String
  
<br>**Problem:** https://leetcode.com/problems/reverse-string/<br>

**Difficulty:** Easy<br>
**Topics:** Two Pointers, String<br>
**Language:** python3<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-03 14:36 local time

**Runtime:** 1 ms (beats 78.9076%)
**Memory:** 23.3 MB (beats 72.81140000000002%)


<!-- leetgit:submissionId=2208513229 codeHash=67fb7d53d7efd6b9358d94ec750236724b7df8bb524ead1e98c8417d847ed505 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```python3
class Solution:
    def reverseString(self, s: list[str]) -> None:
        """
        Do not return anything, modify s in-place instead.
        """
        s[:]=s[::-1]
        
```
