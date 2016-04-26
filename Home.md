//Programma creato da Marti Cagna, Luca Pitzoi e Giovanni Brebbia. Iniziato il 23 aprile 2016.
#include<stdio.h>  //include la libreria standard input output del c.

int main () { /*inizio della funzione main (principale)*/

  int a, b, operazione; //dichiarazione delle variabii senza inizializzarle.
  int scelta; //dichiarazione della variabile scelta.
  int totale=0, i, ultimo=0; //dichiarazione delle variabili per il while.

  printf("WELLAAAAAA!!! asco dimme che te serve?\n");
  scanf("%d",&scelta);

  if(scelta == 1){

        printf("Ciao ciccio cosa vuoi fare?\n"); //stampa un output formattato a schermo.
        scanf("%d",&operazione);/*Acquisisce dallo standard imput un valore.*/

        if (operazione <= 0 || operazione > 5) { //controlla se la condizione è verificata.
                printf("la tua scelta non è valida, il valore non c'è\n");
                return 0;//termina la funzione restituendo il valore.
        }

        printf("Bravo ciccio hai azzeccato il numero giusto!!!\n\n");

        printf("ciao scrivi per favore il primo numero!!!\n");
        scanf("%d",&a);

        printf("ciao ti disburbo ancora per favore anche il secondo numero!!!\n");
        scanf("%d",&b);

        if (operazione == 1){
                printf("La somma é %d\n",a+b);
                return 0;
        }

        if (operazione == 2){ 
                printf("La differenza é %d\n",a-b);
                return 0;
        }

        if (operazione == 3){ 
                printf("Il prodotto é %d\n",a*b);
                return 0;
        }

        if (operazione == 4){ 
                printf("Il quoziente é %d\n",a/b);
                return 0;
        }

        if (operazione == 5){
                printf("Il resto è %d\n", a%b);
        }

        return 0; 
  } 
  else if (scelta == 2) {

        printf("Ciao Ciccio hai scelto di calcolare la media.\n\n\n");

        while (ultimo >= 0) { //inizio del while. Finchè ultimo >= 0, ripeti il calcolo.

        printf("Scrivi il numero\n"); 

        scanf("%d",&ultimo); //acquisisci un valore decimale intero e assegnalo alla variabile ultimo.
        totale = ultimo+totale;
        i++;

}



        if (i<=0) {
                printf("Brutto coglione\n");
                return 0;
}
        else {
                printf("Il risultato è %d\n",totale/i);
                return 0;
        }

  }
else {

 printf("guardati un bel porno!\n ecco il link giusto:\n http://it.xhamster.com/\n");
 return 0;

 }

}

