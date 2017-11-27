# 제목
## 일어나라
## 한걸음
## 두걸음
```
public static void main(String[] args) {
	 Box1 box = new Box1();
         box.setObj(new Object());
         Object obj = box.getObj();

         box.setObj("hello");
         String str = (String)box.getObj();
         System.out.println(str);

         box.setObj(1);
         int value = (int)box.getObj();
         System.out.println(value);
         System.out.println(value);
         System.out.println(value);
}
```
