```Java
class Solution {
    public List<String> fullJustify(String[] words, int maxWidth) {
        List<String> results = new ArrayList<>();
        if(words == null || words.length == 0){
            return results;
        }
        
        for(int end = 0; end < words.length;){
            List<String> row = new ArrayList<>();
            int rowsize = 0;
            while(end < words.length && 
            rowsize + row.size() + words[end].length() <= maxWidth){
                rowsize += words[end].length();
                row.add(words[end]);
                end++;
            }
            
            StringBuilder sb = new StringBuilder(row.get(0));
            if(row.size() == 1 || end == words.length){
                for(int i = 1; i < row.size(); i++){
                    sb.append(' ').append(row.get(i));
                }
                
                addSpace(sb, maxWidth - sb.length());
            }else{
                int spaces = maxWidth - rowsize;
                int ave = spaces / (row.size() - 1);
                int leftOver = spaces - ave * (row.size() - 1);
                
                for(int i = 1; i < row.size(); i++){
                    addSpace(sb, ave + (i <= leftOver ? 1 : 0));
                    sb.append(row.get(i));
                }
            }
            results.add(sb.toString());
        }
        
        return results;
    }
    
    private void addSpace(StringBuilder sb, int count){
        while(count-- > 0){
            sb.append(' ');
        }
    }
}
```