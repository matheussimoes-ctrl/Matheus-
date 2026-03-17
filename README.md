#include <stdio.h>

// --- 1. FUNÇÃO PAR OU ÍMPAR ---
void verificarParImpar() {
    int num;
    printf("\n--- Problema 1: Par ou Ímpar ---\n");
    printf("Digite um número inteiro: ");
    scanf("%d", &num);

    // Lógica com if-else
    if (num % 2 == 0) {
        printf("O número %d é PAR.\n", num);
    } else {
        printf("O número %d é ÍMPAR.\n", num);
    }
}

// --- 2. FUNÇÃO MENU COM SWITCH-CASE ---
void exibirMenu() {
    int opcao;
    printf("\n--- Problema 2: Menu de Opções ---\n");
    printf("1 - Café\n2 - Suco\n3 - Água\nEscolha uma opção: ");
    scanf("%d", &opcao);

    switch (opcao) {
        case 1:
            printf("Você escolheu Café.\n");
            break;
        case 2:
            printf("Você escolheu Suco.\n");
            break;
        case 3:
            printf("Você escolheu Água.\n");
            break;
        default:
            printf("Opção Inválida!\n");
    }
}

// --- 3. FUNÇÃO LAÇOS DE REPETIÇÃO (1 a 10) ---
void demonstrarLacos() {
    printf("\n--- Problema 3: Contagem de 1 a 10 ---\n");

    // Usando FOR
    printf("FOR: ");
    for (int i = 1; i <= 10; i++) {
        printf("%d ", i);
    }

    // Usando WHILE
    printf("\nWHILE: ");
    int w = 1;
    while (w <= 10) {
        printf("%d ", w);
        w++;
    }

    // Usando DO-WHILE
    printf("\nDO-WHILE: ");
    int d = 1;
    do {
        printf("%d ", d);
        d++;
    } while (d <= 10);
    printf("\n");
}

// --- FUNÇÃO PRINCIPAL (MAIN) ---
int main() {
    // Chamando as funções para execução
    verificarParImpar();
    exibirMenu();
    demonstrarLacos();

    return 0;
}
