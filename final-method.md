### final method

* final 메서드는 자식 클래스에서 부모 클래스의 메서드를 재정의하지 못하게 한다.
* 하지만 클래스에 final이 붙지 않는다면 상속은 가능하므로   
자식 클래스에서 final 메서드의 참조는 가능하다.
* 자식 클래스에서 반드시 부모의 메스드를 기능의 변경없이 사용할 때 final 메서드를 선언한다.

* 부모 클래스
```
package final_.method;

public /*final*/ class Parent { 
	
	
	// fianl 키워드가 클래스에 붙으면 상속 금지, 메서드에 붙으면 오버라이딩 금지
	public void method01() {}
	
	public final void method02() {}

}

```

* 자식 클래스
```
package final_.method;

public class Child extends Parent {

	// 오버라이딩 (alt + shift + s)

	@Override // 어노테이션 오버라이딩이 됬다는 의미
	public void method01() {

		
	}
	
//	public final void method02() {
//		
//	}



}

```