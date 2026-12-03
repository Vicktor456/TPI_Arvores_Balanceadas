# Trabalho Prático I - Árvores Balanceadas

Aplicação do **Sistema Acadêmico** para a disciplina de Algoritmos e Estruturas de Dados II. O projeto implementa e compara duas árvores binárias de busca balanceadas:

- Árvore AVL;
- Árvore Rubro-Negra.

Cada estrutura armazena registros de alunos e utiliza a **matrícula institucional** como chave única de ordenação.

## Registro armazenado

Cada aluno possui os seguintes atributos:

| Atributo | Descrição |
| --- | --- |
| `matricula` | Chave única e número inteiro positivo usado para ordenar a árvore. |
| `nome` | Nome do aluno. |
| `curso` | Curso do aluno. |
| `periodo` | Período atual do aluno. |

Não são permitidas matrículas duplicadas. Uma tentativa de cadastrar uma matrícula já existente não altera a árvore.

## Funcionalidades

As duas árvores disponibilizam:

- inserção, busca e remoção por matrícula;
- obtenção do aluno com menor e maior matrícula;
- caminhamentos em pré-ordem, em ordem e pós-ordem;
- altura atual e quantidade de nós;
- validação das propriedades da estrutura;
- visualização gráfica da árvore na interface.

A AVL também mantém a altura dos nós, calcula o fator de balanceamento e contabiliza rotações.

A Rubro-Negra utiliza nós vermelhos e pretos, folha sentinela `NIL`, rotações, recolorações e contadores separados para rotações e recolorações.

A interface permite acompanhar a busca, inserção, remoção e os eventos de rebalanceamento. As rotações da AVL e as rotações/recolorações da Rubro-Negra são mostradas passo a passo.

## Requisitos

- Python 3.10 ou superior;
- Tkinter, normalmente incluído na instalação padrão do Python para Windows;
- Git, apenas para clonar e enviar alterações ao GitHub.

Confira a versão instalada:

```powershell
py --version
```

Para verificar se o Tkinter está disponível:

```powershell
py -m tkinter
```

Se uma pequena janela de teste abrir, o Tkinter está instalado.

## Como executar

### 1. Clonar o repositório

No PowerShell ou terminal do VS Code:

```powershell
git clone https://github.com/Vicktor456/TPI_Arvores_Balanceadas.git
cd TPI_Arvores_Balanceadas
```

Se o projeto já estiver clonado, abra a pasta do repositório no VS Code e use o terminal integrado nela.

### 2. Iniciar a interface

Na raiz do projeto, execute:

```powershell
py -m src.ui.menu
```

Caso o comando `py` não esteja disponível, tente:

```powershell
python -m src.ui.menu
```

A janela inicial permite escolher a Árvore AVL ou a Árvore Rubro-Negra.

## Uso da interface

1. Escolha a estrutura desejada.
2. Preencha matrícula, nome, curso e período.
3. Clique em **Cadastrar**.
4. Use o campo de matrícula para buscar ou remover alunos.
5. Use os botões de operações para consultar menor chave, maior chave, caminhamentos, validação e estatísticas.
6. Observe a área de visualização para acompanhar a estrutura e os rebalanceamentos.

As árvores permanecem armazenadas enquanto o programa estiver aberto. Ao fechar o programa, os dados cadastrados em memória são descartados.

## Estrutura do projeto

```text
src/
├── models/
│   └── aluno.py              # Modelo do registro Aluno
├── services/
│   └── experimentos.py       # Testes, medições e exportação de resultados
├── trees/
│   ├── avl.py                # Implementação da Árvore AVL
│   └── rubro_negra.py        # Implementação da Árvore Rubro-Negra
└── ui/
    ├── menu.py               # Tela inicial
    ├── avl_window.py         # Operações e visualização da AVL
    └── rubro_negra_window.py # Operações e visualização da Rubro-Negra
```

## Como executar os experimentos

O módulo de experimentos executa testes de regressão antes das medições, usa sequências reproduzíveis e aplica os mesmos dados às duas árvores.

Na raiz do projeto, execute:

```powershell
py -m src.services.experimentos --saida testes/resultados
```

Se necessário, use:

```powershell
python -m src.services.experimentos --saida testes/resultados
```

Por padrão, o módulo usa os tamanhos 100, 1.000 e 10.000, cinco repetições e a semente `20261024`. A execução pode levar alguns minutos.

Para alterar as repetições ou a semente:

```powershell
py -m src.services.experimentos --saida testes/resultados --repeticoes 3 --semente 20261024
```

A pasta definida em `--saida` recebe:

| Arquivo | Conteúdo |
| --- | --- |
| `validacao.json` | Resultado dos testes de regressão. |
| `resultados_brutos.csv` | Medições de cada repetição e cenário. |
| `buscas_detalhadas.csv` | Quantidade de nós visitados em cada busca. |
| `resumo.csv` | Medianas consolidadas por cenário. |
| `sequencias.json` | Sequências de inserção, busca e remoção. |
| `metadados.json` | Semente, ambiente e parâmetros da execução. |

Os cenários incluem inserções crescentes e aleatórias, buscas existentes e inexistentes e remoções de 10%, 30% e 50% dos registros.

Para gerar ou atualizar o relatório HTML a partir dos resultados em `testes/resultados`, execute na raiz:

```powershell
py -m src.services.gerar_relatorio
```

Esse comando atualiza `testes/Relatorio_Experimentos.html`, que pode ser aberto pelo botão **Relatório HTML** na janela de resultados. Ele não altera o PDF formatado de entrega em `testes/Relatorio_Experimentos.pdf`.

Para atualizar os gráficos SVG a partir do mesmo `resumo.csv`, execute:

```powershell
py -m src.services.gerar_graficos
```

Os gráficos de altura, rotações, recolorações, visitas médias e tempos são salvos em `testes/graficos`.

## Organização dos arquivos

```text
.
├── buscas/
│   ├── buscas.py          # BFS e DFS
│   ├── metricas.py        # Métricas dos caminhos e das buscas
│   └── reconstrucao.py    # Reconstrução por predecessores
├── grafo/
│   ├── grafo.py           # Grafo e lista de adjacência
│   └── prm/
│       ├── amostragem.py  # Amostras de pontos livres
│       ├── colisoes.py    # Verificação de colisão
│       ├── construtor.py  # Construção do PRM
│       └── vizinhos.py    # Seleção dos vizinhos mais próximos
├── mapa/
│   ├── ambiente.py       # Ambiente e obstáculos
│   ├── seed.py           # Gerador aleatório reproduzível
│   └── validacao.py      # Validação de conectividade do mapa
├── testes/               # Testes automatizados
├── Orientações/          # Enunciado e planejamento do trabalho
└── visualizacao.py       # Interface gráfica e ponto de entrada
```

## Equipe

- Davi Vitor Santos Mota
- Isabely Cristina Barbosa Beça
- Thiago Silva dos Santos
- Vicktor Eduardo Almeida Pinheiro
