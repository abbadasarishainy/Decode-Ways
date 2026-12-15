# Decode-Ways
Decode Ways 
class Solution(object):
    def numDecodings(self, s):
        if not s or s[0] == "0":
            return 0
        prev2 = 1
        prev1 = 1
        for i in range(1, len(s)):
            cur = 0
            if s[i] != "0":
                cur += prev1
            if s[i-1] != "0" and 10 <= int(s[i-1:i+1]) <= 26:
                cur += prev2
            prev2, prev1 = prev1, cur
        return prev1