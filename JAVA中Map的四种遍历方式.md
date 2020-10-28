> # Entry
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
> # entrySet
* entrySet是java中的键-值对的集合，Set里面的类型是Map.Entry
* 一般可以通过map.entrySet得到
*  entrySet实现了Set接口，里面存放的是键值对
```java
Set<Map.Entry<String,String>> entryse = map.entrySet();
 for(Map.Entry<String,String> entry:entryse){
  entry.getKey();
  entry.getValue();
}
```
> # 四种遍历Map的方式
```java
public static void main(String args[]){
   Map<String,String> map = new HashMap<String,String>();
   map.put("1","value1");
   map.put("2","value2")
   map.put("3","value3")    

  //第一种，普遍使用，二次取值
  System.out.println("通过Map.keySet来遍历key和value");
  for(String key:map.keySet()){
    System.out.println("key=" +key + "and value=" + map.get(key));
  }    
  
 //第二种
```java
 System.out.println("通过Map.entrySet使用iterator来遍历key和value");
 Iterator<Map.Entry<String,String>> it = map.entrySet().iterator();
 while(it.hasNext()){
  Map.Entry<String,String> entry = it.next();
  System.out.println("key=" +entry.getKey() + "and value" +entry.getValue());
 }
}
  //第三种,推荐，尤其是容量较大的时候
 System.out.println("通过Map.entrySet遍历key和value");
 for (Map.Entry<String,String> entry : map.entrySet()){
  System.out.println("key=" +entry.getKey() + " value = "+entry.getValue());
 }
 
 //第四种
 System.out.println("通过Map.values()遍历所有的value，但不能遍历key");
 for（String v：map.values()）{
  System.out.println("values= " +v);
 }
```