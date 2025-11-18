import java.util.Scanner;

public class entornos {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n1=0,n2=0, r=0;
        System.out.print("Dame un valor para 1: ");
        n1=sc.nextInt();
        System.out.print("Dame un valor para 2: ");
        n2=sc.nextInt();
        r=n1+n2;
        System.out.println("El resultado es: "+r);

    }
}
