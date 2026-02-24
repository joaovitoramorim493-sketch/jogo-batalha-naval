# jogo-batalha-naval
#include <stdio.h>
#include <stdlib.h>
#include <time.h>

#define TAM 5

// Função para inicializar tabuleiro com 0 (vazio)
void inicializarTabuleiro(int tab[TAM][TAM]) {
    for (int i = 0; i < TAM; i++)
        for (int j = 0; j < TAM; j++)
            tab[i][j] = 0;
}

// Função para posicionar navio (1 = parte do navio)
void posicionarNavio(int tab[TAM][TAM], int tamanho) {
    int linha, coluna, direcao; // 0 = horizontal, 1 = vertical
    int valido;

    do {
        valido = 1;
        linha = rand() % TAM;
        coluna = rand() % TAM;
        direcao = rand() % 2;

        if (direcao == 0) { // horizontal
            if (coluna + tamanho > TAM) valido = 0;
            else {
                for (int i = 0; i < tamanho; i++)
                    if (tab[linha][coluna + i] != 0) valido = 0;
            }
        } else { // vertical
            if (linha + tamanho > TAM) valido = 0;
            else {
                for (int i = 0; i < tamanho; i++)
                    if (tab[linha + i][coluna] != 0) valido = 0;
            }
        }
    } while (!valido);

    // Posiciona o navio
    for (int i = 0; i < tamanho; i++) {
        if (direcao == 0)
            tab[linha][coluna + i] = 1;
        else
            tab[linha + i][coluna] = 1;
    }
}

// Função para exibir o tabuleiro (apenas para teste, não usar no jogo final)
void exibirTabuleiro(int tab[TAM][TAM]) {
    for (int i = 0; i < TAM; i++) {
        for (int j = 0; j < TAM; j++) {
            printf("%d ", tab[i][j]);
        }
        printf("\n");
    }
}

int main() {
    int tabuleiro[TAM][TAM];
    int tentativas = 0;
    int acertosRestantes = 5; // 3 + 2 partes de navios
    int linha, coluna;

    srand(time(NULL));

    inicializarTabuleiro(tabuleiro);
    posicionarNavio(tabuleiro, 3);
    posicionarNavio(tabuleiro, 2);

    // Para teste, exibir tabuleiro (depois pode comentar)
    printf("Tabuleiro com navios (1 = navio):\n");
    exibirTabuleiro(tabuleiro);
    printf("\nIniciando o jogo...\n\n");

    while (acertosRestantes > 0) {
        printf("Digite linha e coluna (0 a 4): ");
        scanf("%d %d", &linha, &coluna);
        tentativas++;

        if (linha < 0 || linha >= TAM || coluna < 0 || coluna >= TAM) {
            printf("Posicao invalida! Tente novamente.\n");
            continue;
        }

        if (tabuleiro[linha][coluna] == 1) {
            printf("Acertou um navio!\n");
            tabuleiro[linha][coluna] = 2; // marca como acertado
            acertosRestantes--;

            // Verifica se um navio foi totalmente afundado (simplificado)
            // Para simplificar, não faremos essa verificação detalhada agora,
            // mas você pode implementar depois como melhoria.
        } else if (tabuleiro[linha][coluna] == 0) {
            printf("Agua!\n");
            tabuleiro[linha][coluna] = -1; // marca como água já tentada
        } else {
            printf("Voce ja tentou essa posicao!\n");
        }
    }

    printf("\nParabens! Voce afundou todos os navios em %d tentativas.\n", tentativas);
    return 0;
}
