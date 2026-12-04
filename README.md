# Potion Sort

Jogo Potion Sort em C (modo texto). Trabalho prático de Introdução à Programação (BCC201) – UFOP.

## Níveis

| Nível   | Cores | Frascos | Frascos vazios |
|---------|-------|---------|----------------|
| Fácil   | 3     | 5       | 2              |
| Médio   | 5     | 7       | 2              |
| Difícil | 7     | 9       | 2              |

## Menu

| Opção | O que faz                                      |
|-------|------------------------------------------------|
| N     | Novo jogo                                      |
| C     | Carrega um jogo salvo (arquivo .POTION)        |
| R     | Mostra o ranking dos 10 melhores               |
| S     | Salva o jogo em andamento                      |
| A     | Mostra as instruções                           |
| X     | Sai (pergunta se quer salvar, se houver jogo)  |

## Como compilar e rodar

    gcc trabalho.c -o trabalho
    ./trabalho

No Windows: `.\trabalho.exe`

## Arquivos

| Arquivo        | Conteúdo                                 |
|----------------|------------------------------------------|
| potion-sort.c  | Código-fonte do jogo                     |
| ranking.rnk    | Gerado pelo jogo (ranking, arquivo binário) |
| *.POTION       | Jogos salvos (gerados pelo jogo)         |