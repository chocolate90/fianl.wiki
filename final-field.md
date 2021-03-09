### final

* final 키워드는 클래스, 메서드, 변수에 적용되며 abstract와 동시에 사용될 수 없다.
* final 클래스의 경우에는 상속이 안된다.
* final 메서드는 오버라이딩 할 수 없다.
* final 변수는 값을 변경할 수 없다.

* 라이브러리 클래스
```
package final_.field;

public class Person {

	/*
	 *  final 변수는 값이 대입되명 변경할 수 없기 때문에 반드시 초기화를 해야한다.
	 *  1. 직접초기화
	 *  2. 생성자를 통한 초기화
	 */
	
	public final String nation = "대한민국";
	public final String ssn;
	
	public  String name;
	
	public Person(String ssn, String name) {
		this.ssn = ssn;
		this.name = name;
	}
}

```

* 메인클래스
```
package final_.field;

public class PersonMain {

	public static void main(String[] args) {
		
		Person p1 = new Person("123123", "김시민");
		
//		p1.nation = "미국";
//		p1.ssn = "12322";
		
		System.out.println(p1.nation);
		
		
		Person p2 = new Person("123", "권율");
		
		System.out.println(p1.ssn);
		System.out.println(p2.ssn);
		
//		final int a = 1;
		
	}
}

```