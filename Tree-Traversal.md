Preorder
```Java
class Solution {
    public List<Integer> preorderTraversal(TreeNode root) {
        List<Integer> results = new ArrayList<>();
        if(root == null) return results;
        
        Stack<TreeNode> stack = new Stack<>();
        TreeNode current = root;
        
        while(current != null || !stack.isEmpty()){
            if(current == null){
                current = stack.pop();
                continue;
            }
            
            results.add(current.val);
            if(current.right != null)
                stack.push(current.right);
            current = current.left;
        }
        
        return results;
    }
}
```
Inorder
```Java
class Solution {
    public List<Integer> inorderTraversal(TreeNode root) {
        List<Integer> results = new LinkedList<>();
        
        Stack<TreeNode> stack = new Stack<>();
        TreeNode current = root;
        
        while(current != null || !stack.isEmpty()){
            if(current != null){
                stack.push(current);
                current = current.left;
            }else{
                current = stack.pop();
                results.add(current.val);
                current = current.right;
            }
        }
        
        return results;
        
    }
}
```
Postorder
```Java
class Solution {
    public List<Integer> postorderTraversal(TreeNode root) {
        List<Integer> results = new LinkedList<>();
        
        Stack<TreeNode> stack = new Stack<>();
        TreeNode current = root;
        
        while(current != null || !stack.isEmpty()){
            if(current != null){
                if(current.right != null){
                    stack.push(current.right);
                }
                stack.push(current);
                current = current.left;
            }else{
                current = stack.pop();
                if(stack.isEmpty() || stack.peek() != current.right){// visit
                    results.add(current.val);
                    current = null;
                }else{// visit right first
                    TreeNode right = stack.pop();
                    stack.push(current);
                    current = right;
                }
            }
        }
        
        return results;
    }
}
```