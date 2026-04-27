# ejercicios-de-java
import java.util.Scanner;
public class Main 
{
    public Static void Main(String[]args)
    {
      Scanner s=new Scanner(System.in);
      int numero1= s.nextint();
      int numero2= s.nextint();
      int numero3= s.nextint();
    }

    public Static int Calcularpromedio (int numero1, int numero2, int numero 3) 
    {
       int promedio=(numero1+numero2+numero3)/3;
       return promedio;
    } 
     
    public Static int Calcularproducto(int numero1,int numero2,int numero3)
    {   
        int producto=(numero1 * numero2 * numero3);
        return producto;
    }

    public Static int suma(int numero1,int numero2,int numero3)
    {
          int suma=(numero1 + numero2 + numero3);
          return suma;
    }

    public Static int mayor(int numero1, int numero2, int numero3)
    {
       if(numero1 > numero2 || numero1 > numero3)
       {
          System.out.println("el"+ numero1+"es mayor que"+numero2)
       }else:
          System.out.println("el"+ numero1+"es mayor que"+numero3)

       if( numero2 > numero1 || numero2 > numero3) 
       {
          System.out.println("el"+numero2+"es mayor que"+numero1)
       } else:
          System.out.println("el"+numero2+"es mayor que"+numero3)    

        if(numero3 > numero1 || numero3 > numero2) 
        {
           System.out.println("el"+numero3+"es mayor que"+ numero1)
        }else
            System.out.println("el"+numero3+"es mayor que"+numero2)
    } 

    public Static int menor(int numero1, int numero2, int numero3)
    {
       if(numero1 < numero2 || numero1 < numero3)
       {
          System.out.println("el"+ numero1+"es menor que"+numero2)
       }else:
          System.out.println("el"+ numero1+"es menor que"+numero3)

       if( numero2 < numero1 || numero2 < numero3) 
       {
          System.out.println("el"+numero2+"es mayor que"+numero1)
       } else:
          System.out.println("el"+numero2+"es menor que"+numero3)    

        if(numero3 < numero1 || numero3 < numero2) 
        {
           System.out.println("el"+numero3+"es menor que"+ numero1)
        }else
            System.out.println("el"+numero3+"es menor que"+numero2)
    }
}      
