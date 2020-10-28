# Entry
* Map中采用Entry内部类来表示一个映射项，映射项包含key和value，       
* 每一个键值对也就是一个Entry         
* Map.Entry里面包含了getKey()和getValue()方法
```java  
Iterator<Map.Entry<Integer,Integer>> it = map.entrySet().iterator();
   while(it.hasNext()){
       Map.Entry<Integer,Integer> entry =  it.next();
       int key = entry.getKey();
       int value = entry.getValue();
   }
```