# 26. Remove Duplicates from Sorted Array
  
<br>**Problem:** https://leetcode.com/problems/remove-duplicates-from-sorted-array/<br>

**Difficulty:** Easy<br>
**Topics:** Array, Two Pointers<br>
**Language:** python3<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-03 14:32 local time

**Runtime:** 0 ms (beats 100%)
**Memory:** 20.6 MB (beats 6.969399999999984%)


<!-- leetgit:submissionId=2208510952 codeHash=01b57fe316a92a25d8ad8f30904cf41505ab356743192199384b67eabae7088b notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```python3
class Solution:
    def removeDuplicates(self, nums: list[int]) -> int:
        li=list(set(nums))
        li.sort()
        nums[:len(li)]=li
        
        return len(li)
        
```
