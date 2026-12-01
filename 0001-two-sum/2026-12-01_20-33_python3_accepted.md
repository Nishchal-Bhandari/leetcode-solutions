# 1. Two Sum
  
<br>**Problem:** https://leetcode.com/problems/two-sum/<br>

**Difficulty:** Easy<br>
**Topics:** Array, Hash Table<br>
**Language:** python3<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-01 20:33 local time

**Runtime:** 0 ms (beats 100%)
**Memory:** 20 MB (beats 67.86529999999998%)


<!-- leetgit:submissionId=2207261101 codeHash=e8da56ad564cdf02eb84822803782c3f43d3896b48b9f525d02e5de1d789ebc3 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```python3
class Solution:
    def twoSum(self, nums: list[int], tar: int) -> list[int]:
        li={}
        for i in range(len(nums)):
            req=tar-nums[i]
            if req in li:
                return [li[req],i]

            li[nums[i]]=i
        
            

        
```
