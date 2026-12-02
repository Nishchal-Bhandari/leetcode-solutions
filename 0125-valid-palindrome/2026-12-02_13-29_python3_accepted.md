# 125. Valid Palindrome
  
<br>**Problem:** https://leetcode.com/problems/valid-palindrome/<br>

**Difficulty:** Easy<br>
**Topics:** Two Pointers, String<br>
**Language:** python3<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-02 13:29 local time

**Runtime:** 9 ms (beats 48.840500000000006%)
**Memory:** 24 MB (beats 6.267599999999991%)


<!-- leetgit:submissionId=2207745674 codeHash=079ca31f8583c18293072e313f26770a54eb08bb65b585deb5c71f65119c594d notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```python3
class Solution:
    def isPalindrome(self, s: str) -> bool:
        st=[]
        for i in s:
            if i.isalnum():
                st.append(i.upper())
        return st==st[::-1]
        
```
