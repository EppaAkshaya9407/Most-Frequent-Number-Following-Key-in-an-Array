# Most-Frequent-Number-Following-Key-in-an-Array
class Solution:
    def mostFrequent(self, nums: list[int], key: int) -> int:
        n=len(nums)
        d={}
        for i in range(n-1):
            if nums[i]==key:
                r=nums[i+1]
                if r in d:
                    d[r]+=1
                else:
                    d[r]=1
        return max(d,key=d.get)
