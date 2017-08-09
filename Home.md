/*
 ============================================================================
 Name        : Aula01.c
 Author      : 
 Version     :
 Copyright   : Your copyright notice
 Description : Hello World in C, Ansi-style
 ============================================================================
 */

#include <stdio.h>


int main(void) {


	setbuf(stdout, NULL);

	/*	int x;

		double y;

		x = 45;
		y = x++;

		//imprimir só texto
		printf("Testando 1 2 3\n");

		//imprimir só variável
		printf("%d", x);

		//imprimir texto e variável
		printf("\nA variável x possui valor = %d e y = %.2f", x, y);

		//Inclusão de valor em x
		printf("\nDigite o valor de x: ");
         scanf ("%d", &x);

         printf ("O valor da variável é: %d", x);*/


	int  repeticao, termo, cont = 0;

	char menu;

	for (repeticao = 0; ;repeticao++) {

		printf ("Escolha a opção matemática: \na) (1+0/1) + (2+1/4) + (3+2/9) + (4+3/9)...\nb) (1/1) + (8/10) + (27/100) + (64/1000)... ");
		scanf ("%d", &menu);

		while (menu < 'a' && menu > 'd') {

			printf ("Letra indisponível, digite novamente!");
			scanf ("%d", &menu);

		}

		switch (menu) {

		case 1: printf ("Escolha o número de termos: ");
		scanf ("%d", &termo);

		while (cont > termo) {







			cont ++;

		}


		break;

		case 2: printf ("a");


		break;



		case 3:

			break;





		}


	}
	return 0;



}
