# 217. Contains Duplicate
  
<br>**Problem:** https://leetcode.com/problems/contains-duplicate/<br>

**Difficulty:** Easy<br>
**Topics:** Array, Hash Table, Sorting<br>
**Language:** python3<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-02 13:00 local time

**Runtime:** 11 ms (beats 92.11210000000001%)
**Memory:** 33.1 MB (beats 36.72080000000008%)


<!-- leetgit:submissionId=2207730592 codeHash=29d2a9c30e858c39f8ae6b84d6a851454676e1da10c92a8bcafc392aec57ea31 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```python3
class Solution:
    def containsDuplicate(self, nums: list[int]) -> bool:
        num1=set(nums)
        return not len(nums)==len(num1)
        
```
