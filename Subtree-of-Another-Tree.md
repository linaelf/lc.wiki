正确表达一棵树的方法:#+l+r。
```Java
class Solution {
    public boolean isSubtree(TreeNode s, TreeNode t) {
        if(t == null) return true;
        if(s == null) return false;
        
        return serialize(s).contains(serialize(t));
    }
    
    private String serialize(TreeNode root){
        if(root == null) return "null";
        return "#:" + root.val 
               + "l:" + serialize(root.left) 
               + "r:" + serialize(root.right);
    }
}
```