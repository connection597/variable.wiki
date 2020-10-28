# 정수형과 실수형
## int/float/double
package variable;

public class VariableEx1 {

	public static void main(String[] args) {
		int a ; // 정수형 int에 a 선언
		a = 10; // a의 값을 10
		System.out.println("a = " + a);
		
		a = 20;
		System.out.println("a = " + a);
		System.out.println("a + a= " + (a+a));
		
		int b = 30; 
		System.out.println("b = " + b);
		
		float f; //실수형 float선언
		f= 0.12345678945689f; //실수형을 쓸때 식별자로 f를 써준다
		System.out.println("f = " + f);
		
		double d;
		d = 0.12345678912345689456789;
		System.out.println("d = " + d);
		

	}

}