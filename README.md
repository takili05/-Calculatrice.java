# -Calculatrice.java
public class Calculatrice {
 public int addition(int a, int b) {
 return a + b;
 }
 public int division(int a, int b) {
 return a / b; // Risque de division par zéro
 }
 public int sommeTableau(int[] tableau) {
 int somme = 0;
 for (int i = 0; i < tableau.length; i++) {
 somme = somme + tableau[i];
 }
 return somme;
 }
 public static void main(String[] args) {
 Calculatrice c = new Calculatrice();
 System.out.println(c.addition(4, 2));
 System.out.println(c.division(4, 0)); // Erreur potentielle
 }
}
