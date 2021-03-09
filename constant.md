### 상수 (static final)

* 자바에서는 불변의 값을 저장하는 필드를 상수(constant)라고 부른다.
* 상수는 객체마다 저장할 필요가 없는 공용성을 가져야 하며   
여러가지 값으로 초기화될 수 없기 때문에 static과 final을 동시에 선언한다.
* 상수의 이름은 대문자로 작성하고 연결된 단어라면 _ 를 사용한다.

```
package constant;

public class Const {

	public static final double PI = 3.14;
	public static final int O2 = 16;
	public static final long EARTH_RADIUS = 6400;
	public static final String URL = "www.coding404.com";
	
	public static void main(String[] args) {
		
		System.out.println(Const.PI);
	}
}

```