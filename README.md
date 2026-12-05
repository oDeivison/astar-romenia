# astar-romenia
 Busca A* de Arad a Buscarasye (Russell & Norving, cap. 3),
 feita em 6 fases na disciplina Engenharia de Software.

## ▶️ Como executar

**Pré-requisito:** Python 3 instalado.

```bash
# 1. Clone o repositório
git clone [https://github.com/oleorick/astar-romenia.git](https://github.com/oleorick/astar-romenia.git)
cd astar-romenia

# 2. Execute o programa principal (com rastro completo e conferência automática)
python a_estrela.py

# 3. (Opcional) Execute os testes comparativos da Fase 6
python desafio6.py
```

## Resultado
Arad -> Sibiu -> Rimnicu Vilcea -> Pitesti -> Bucharest
(418 km em 4 passos, igual à Figura 3.24 do livro)

### Evolução por fases e desafios

| Arquivo | Etapa | Conceitos principais |
| :--- | :--- | :--- |
| `mapa.py` | Fase 1 | Grafo não dirigido (`dict` de `list` de `tuple`) e heurística $h(n)$ |
| `fase1_explorar.py` | Fase 1 | Acesso por chave/índice, `len()`, `for` com desempacotamento, f-strings |
| `desafio1.py` | Desafios 1 | Filtragem de cidades por grau, heurística $< 200$ e maior estrada |
| `fase2_caminhos.py` | Fase 2 | Funções (`def`/`return`), custo de caminho e tabela de $g(n)$, $h(n)$ e $f(n)$ |
| `desafio2.py` | Desafios 2 | Custo de rota longa (733 km) e ponto em que $f(n)$ ultrapassa 418 |
| `fase3_fronteira.py` | Fase 3 | Nó de busca `(f, g, cidade, caminho)`, `append`, `pop(0)`, `sort` + `lambda` |
| `desafio3.py` | Desafios 3 | Expansão manual de Sibiu e teste de ordenação por $g(n)$ |
| `fase4_expandir.py` | Fase 4 | Função `expandir()`, conjunto `explorados` (`set`), `in` e `continue` |
| `desafio4.py` | Desafio 4 | Execução em 6 rodadas demonstrando a necessidade do teste de objetivo |
| `fase5_busca.py` | Fase 5 | Laço `while fronteira`, teste de objetivo ao retirar o nó e `float('inf')` |
| `desafio5.py` | Desafios 5 | Comparação prática com Busca Gulosa (450 km) e Custo Uniforme (418 km) |
| `a_estrela.py` | Fase 6 | Parâmetros genéricos (`grafo`, `heuristica`, `mostrar`), `dict.get()`, `main()` |
| `desafio6.py` | Desafios 6 | Heurística zerada (14 iterações), novas origens e contagem de voltas do `while` |


 Aluno(a): Deivison Miranda Gomes
