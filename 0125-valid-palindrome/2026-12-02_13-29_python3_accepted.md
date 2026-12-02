# 125. Valid Palindrome
  
<br>**Problem:** https://leetcode.com/problems/valid-palindrome/<br>

**Difficulty:** Easy<br>
**Topics:** Two Pointers, String<br>
**Language:** python3<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-02 13:29 local time

**Runtime:** 78 ms (beats 5.216900000000002%)
**Memory:** 24 MB (beats 6.267599999999991%)


<!-- leetgit:submissionId=2207745475 codeHash=691ed6a21466387e279f59b21517866953ac8c827fc5033e8ce165571da88186 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```python3
class Solution:
    def isPalindrome(self, s: str) -> bool:

        st=[]
        for i in s:

            print(type(i),i)
            if i.isalnum():
                st.append(i.upper())
        return st==st[::-1]
        
```
