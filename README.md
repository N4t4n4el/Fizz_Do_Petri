# Fizz_Do_Petri
Trabalho do Petri de Recursividade


Codigo top

package RicardoTrabalho;
import java.util.Scanner;


public class Teste2Ricardo {


   public static void main(String[] args) {


       int[] vetor = new int[receberTamanhoDoVetor()];


       guardarValorDoVetor(vetor, 0);


       exibirVetor(vetor, 0);
   }


   public static void guardarValorDoVetor(int[] vetor, int i) {
       if (i == vetor.length) {
           return;
       } else {
           vetor[i] = i + 1;


           guardarValorDoVetor(vetor, i + 1);
       }
   }


   public static void exibirVetor(int[] vetor, int i) {
       if (i == vetor.length) {
           return;
       }
       System.out.println("vetor[" + i + "] = " + vetor[i]);
       exibirVetor(vetor, i + 1);
   }


   public static int receberTamanhoDoVetor() {
       Scanner sc = new Scanner(System.in);
       System.out.print("Informe o tamanho que deseja para seu vetor: ");
       int n = sc.nextInt();
       while (n <= 0) {
           System.out.println("Número inválido Digite novamente: ");
           n = sc.nextInt();
       }
       return n;
   }
}
