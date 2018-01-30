```Java
public class Solution {
    public RandomListNode copyRandomList(RandomListNode head) {
        if(head == null) return head;
        
        // add copy exactally after node
        RandomListNode p = head;
        while(p != null){
            RandomListNode copy = new RandomListNode(p.label);
            RandomListNode next = p.next;
            p.next = copy;
            copy.next = next;
            p = next;
        }
        
        // point copy's random
        p = head;
        while(p != null){
            if(p.random != null){
                p.next.random = p.random.next;
            }
            p = p.next.next;
        }
        
        // take copy list off
        RandomListNode dummy = new RandomListNode(-1);
        RandomListNode pc = dummy;
        p = head;
        while(p != null){
            RandomListNode next = p.next.next;
            pc.next = p.next;
            pc = pc.next;
            pc.next = null;
            
            p.next = next;
            p = p.next;
        }
        
        return dummy.next;
    }
}
```