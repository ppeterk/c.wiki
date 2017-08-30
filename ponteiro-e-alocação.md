/*
 ============================================================================
 Name        : alocacao.c
 Author      : 
 Version     :
 Copyright   : Your copyright notice
 Description : Hello World in C, Ansi-style
 ============================================================================
 */

#include <stdio.h>
#include <stdlib.h>

int main(void) {

	setbuf(stdout, NULL);



	int iVetor,
	i,
	*vet;


	printf("Digite o tamanho do vetor desejado: ");
	fflush(stdin);
	scanf ("%d",&iVetor);
	int vetor[iVetor];


	vet = (int *) malloc (iVetor * sizeof(int));



	while (vet <= 0) {

		printf("Valor não pode ser negativo. Digite novamente: ");
		scanf ("%d",&vet);


	}



	for (i = 0; i < iVetor; ++i) {


		printf("Digite a %iº ", i+1);
		scanf ("%i",&i);



	}




}
