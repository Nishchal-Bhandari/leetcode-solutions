# 242. Valid Anagram
  
<br>**Problem:** https://leetcode.com/problems/valid-anagram/<br>

**Difficulty:** Easy<br>
**Topics:** Hash Table, String, Sorting<br>
**Language:** python3<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-01 20:21 local time

**Runtime:** 900 ms (beats 5.1487000000000105%)
**Memory:** 19.4 MB (beats 70.73519999999999%)


<!-- leetgit:submissionId=2207252685 codeHash=a8459a63d2bca49e89d42da07001278d45561634de9331527c3841b63ada5033 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```python3
class Solution:
    def isAnagram(self, s: str, t: str) -> bool:
        if len(s)!=len(t):
            return False
        # li=[]
        # for i in s:
        #     li.append(i)
        # for i in t:
        #     if i in li:
        #         li.remove(i)
        # return not li
        for i in s:
            if s.count(i)!=t.count(i):
                return False

        return True
        
```
