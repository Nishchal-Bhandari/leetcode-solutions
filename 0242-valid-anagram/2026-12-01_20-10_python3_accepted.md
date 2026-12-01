# 242. Valid Anagram
  
<br>**Problem:** https://leetcode.com/problems/valid-anagram/<br>

**Difficulty:** Easy<br>
**Topics:** Hash Table, String, Sorting<br>
**Language:** python3<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-01 20:10 local time

**Runtime:** 790 ms (beats 5.1487000000000105%)
**Memory:** 19.5 MB (beats 28.708199999999998%)


<!-- leetgit:submissionId=2207245803 codeHash=0128d90269e9b94d8fab570cdd722c8df16714d717ffcbf6901903c10790a2a5 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```python3
class Solution:
    def isAnagram(self, s: str, t: str) -> bool:
        if len(s)!=len(t):
            return False
        li=[]
        for i in s:
            li.append(i)
        for i in t:
            if i in li:
                li.remove(i)

        return not li
        
```
