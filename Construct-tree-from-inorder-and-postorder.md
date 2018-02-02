inorder = [9,3,15,20,7]
postorder = [9,15,7,20,3]
```Java
class Solution {
    public TreeNode buildTree(int[] inorder, int[] postorder) {
        return helper(inorder, 0, inorder.length - 1, postorder, 0, postorder.length - 1);
    }
    
    private TreeNode helper(int[] inorder, int inStart, int inEnd, int[] postorder, int postStart, int postEnd){
        if(inStart > inEnd){
            return null;
        }
        
        if(inStart == inEnd){
            return new TreeNode(inorder[inStart]);
        }
        
        int i = inStart;
        for(; i <= inEnd; i++){
            if(inorder[i] == postorder[postEnd]){
                break;
            }
        }
        
        TreeNode root = new TreeNode(postorder[postEnd]);
        root.left = helper(inorder, inStart, i - 1, postorder, postStart, postStart + i - inStart - 1);
        root.right = helper(inorder, i + 1, inEnd, postorder, postStart + i - inStart, postEnd - 1);
        return root;
    }
}
```