### HashMap, construct: O(n*k^2), read: O(1), space: O(n*k^3)
所有的"prefix#suffix"都放入map。
```Java
class WordFilter {

    Map<String, Integer> map;
    int maxW = 0;
    
    public WordFilter(String[] words) {
        map = new HashMap<>();
        maxW = words.length - 1;
        
        for(int i = 0; i < words.length; i++){
            for(int j = 0; j <= words[i].length(); j++){
                String prefix = words[i].substring(0, j);
                for(int k = words[i].length(); k >= 0; k--){
                    String suffix = words[i].substring(k);
                    String key = prefix + "#" + suffix;
                    map.put(key, Math.max(i, map.getOrDefault(key, -1)));
                }
            }
        }
    }
    
    public int f(String prefix, String suffix) {
        if(prefix.length() == 0 && suffix.length() == 0){
            return maxW;
        }
        
        return map.getOrDefault(prefix + "#" + suffix, -1);
    }
}
```
### Trie tree, construct: O(n*k^2), filter: O(k), space: O(n*k)
Trie存的是所有"prefix#suffix"的组合的前缀。
```Java
class WordFilter {

    static class TrieNode{
        TrieNode[] next = new TrieNode[27];
        int w = -1;
    }
    
    TrieNode root = new TrieNode();
    
    public WordFilter(String[] words) {
       for(int w = 0; w < words.length; w++){
           String word = words[w];
           char[] prefix = (word + "#" + word).toCharArray();
          
           for(int i = 0; i <= word.length(); i++){
               // put prefix[i, end] into trie tree
               TrieNode node = root;
               for(int j = i; j < prefix.length; j++){
                   int idx = prefix[j] == '#' ? 26 : prefix[j] - 'a';
                   if(node.next[idx] == null){
                       node.next[idx] = new TrieNode();
                   }
                   node = node.next[idx];
                   node.w = w;
               }
           }
       }
    }
    
    public int f(String prefix, String suffix) {
        char[] chars = (suffix + "#" + prefix).toCharArray();
        
        TrieNode node = root;
        for(int i = 0; i < chars.length; i++){
            int idx = chars[i] == '#' ? 26 : chars[i] - 'a';
            if(node.next[idx] == null){
                return -1;
            }
            
            node = node.next[idx];
        }
        
        return node.w;
    }
}
```