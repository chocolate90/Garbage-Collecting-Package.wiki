### Garbage Collecting

1. 객체를 생성하는데 사용되는 키워드는 new지만 생성된 객체를 메모리에서 해제시키는 키워드는 없다.
2. 자바에서는 자바가상머신(JVM)이 알아서 메모리 관리를 해주며, 이를 Garbage Collecting이라 한다.
3. 객체가 더이상 프로그램에서 사용되지 않으면 Garbage Collector가 스스로 판단해서 메모리를 해제하고 수거한다.

```
public class MainClass {
	
	public static void main(String[] args) {
		
		pen p;
		
		for(int i = 0; i <= 100000000; i++) {
			p = new pen();
		}
		
	}
}
``` 