# Análise Estrutural e Algorítmica da Rede Social LastFM Asia

Trabalho Final da disciplina **MATA53 — Teoria dos Grafos** (Instituto de Computação — UFBA).

* **Autora:** Giovanna Ferrúcio Farani
* **Matrícula:** 224215933
* **Grafo Analisado:** $G_{22}$ — *LastFM Asia Social Network* (SNAP)

---

## 📋 Sobre o Projeto

Este repositório contém a implementação em Python (via Google Colab) e os arquivos de dados utilizados para a caracterização estrutural, análise de desempenho algorítmico e estudo de propriedades de redes complexas sobre o grafo **LastFM Asia** ($V = 7.624$ vértices e $E = 27.806$ arestas não direcionadas).

O estudo está dividido em três frentes principais:
1. **Parte I — Caracterização Estrutural:** Auditoria do grafo (verificação de laços, arestas múltiplas e conexidade), representação em lista de adjacência, distribuição de graus, triângulos, coeficiente de clusterização médio, diâmetro e comprimento médio dos caminhos.
2. **Parte II — Algoritmos e Desempenho:** Implementação e benchmark estatístico ($n = 30$ execuções com intervalo de confiança via distribuição $Z$, e $n = 10$ via t-Student para o Floyd-Warshall em subgrafo de 150 nós) dos algoritmos **BFS**, **DFS iterativa**, **Eulerianidade**, **Dijkstra**, **Bellman-Ford**, **Floyd-Warshall**, **Tarjan** (pontes e pontos de articulação) e **Árvore Geradora Mínima** (**Kruskal** e **Prim**).
3. **Parte III — Análise de Redes Complexas:**
   * **Small-World:** Cálculo manual do coeficiente de clusterização e distância média comparado a um grafo aleatório equivalente ($\sigma = 215{,}02$).
   * **Lei de Potência:** Ajuste linear em escala log-log ($P(k)$ e CCDF) e estimador de máxima verossimilhança (MLE).
   * **Robustez:** Simulação de remoção aleatória de 5% dos vértices ($T = 30$ repetições) contra ataque direcionado aos 5% vértices mais centrais (grau).
   * **Homofilia Geográfica:** Análise da assortatividade por país (`target`), evidenciando que 87,39% das conexões ocorrem entre usuários do mesmo país.

---

## 📁 Estrutura do Repositório

```text
├── lastfm_asia_edges.csv      # Lista de arestas (node_1, node_2)
├── lastfm_asia_target.csv     # Atributo de país de cada vértice (id, target)
├── lastfm_asia_features.json  # Características dos usuários (artistas curtidos)
├── codigo_grafos.ipynb        # Notebook completo com todas as análises e gráficos
└── README.md                  # Instruções de execução e descrição do projeto
