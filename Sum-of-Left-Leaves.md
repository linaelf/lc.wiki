Iterative, preorder traversal + left child is leaf.
```Java
class Solution {
    public int sumOfLeftLeaves(TreeNode root) {
        if(root == null) return 0;
        
        int sum = 0;
        Stack<TreeNode> stack = new Stack<>();
        TreeNode current = root;
        while(current != null || !stack.isEmpty()){
            if(current != null){
                if(current.left != null && 
                  current.left.left == null && current.left.right == null){
                    sum += current.left.val;
                }
                
                if(current.right != null){
                    stack.push(current.right);
                }
                current = current.left;
            }else{
                current = stack.pop();
            }
        }
        
        return sum;
    }
}
```