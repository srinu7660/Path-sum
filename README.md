# Path-sum
class Solution:     def hasPathSum(self,root,t):         if not root:return False         if not root.left and not root.right:return t==root.val         t-=root.val         return self.hasPathSum(root.left,t) or self.hasPathSum(root.right,t)
