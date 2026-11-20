```markdown

# Análise Estrutural e Algorítmica de Redes Sociais: Grafo LastFM Asia



Trabalho prático da disciplina **MATA53 – Teoria dos Grafos** (UFBA), focado na análise topológica, avaliação experimental de algoritmos clássicos e estudo de propriedades de redes complexas sobre a rede social **LastFM Asia**.



---



## 1. Base de Dados



- **Fonte:** LastFM Asia Social Network (Rozemberczki e Sarkar, 2020 – projeto FEATHER), coletada via API pública em março de 2020.

- **Semântica:**

  - **Vértices ($V = 7.624$):** usuários da plataforma LastFM residentes em países asiáticos.

  - **Arestas ($E = 27.806$):** relações de seguidores mútuos entre usuários.

- **Arquivos utilizados:**

  - `lastfm_asia_edges.csv` — lista de arestas.

  - `lastfm_asia_target.csv` — identificadores dos vértices e código do país de origem.

  - *Descartado:* `lastfm_asia_features.json` — listas de artistas curtidos voltadas para classificação de nós (*machine learning*), sem impacto na topologia da rede.



---



## 2. Ambiente e Ferramentas



- **Linguagem e execução:** Python no Google Colab.

- **Bibliotecas:** `pandas`, `networkx`, `numpy`, `scipy` (`csr_matrix`, `shortest_path`, `stats`) e `matplotlib`.

- **Documentação:** LaTeX no Overleaf (template WebMedia / SBC).



---



## 3. O que já foi concluído



### Parte 0 – Tratamento e Validação dos Dados



Auditoria programática executada em Python confirmando:



- **0 valores nulos** em ambos os arquivos CSV.

- **0 auto-loops** e **0 arestas duplicadas** (considerando simetria não direcionada).

- **Natureza do grafo:** simples, estático, não direcionado e não ponderado.

- **Conexidade:** 0 vértices isolados e **1 única componente conexa** (dispensando extração de componente gigante).

- **Estrutura em memória:** Lista de Adjacência (escolhida pela alta esparsidade da rede, mantendo 100% do grafo).



### Parte I – Análise Estrutural Obrigatória



Métricas exatas computadas sobre os 7.624 vértices:



| Métrica | Valor Obtido |

| :--- | :---: |

| Número de vértices ($V$) | 7.624 |

| Número de arestas ($E$) | 27.806 |

| Grau mínimo / médio / máximo | 1 / 7,2943 / 216 |

| Mediana dos graus | 4,0 |

| Densidade | 0,000957 |

| Componentes conexas | 1 (tamanho 7.624) |

| Diâmetro | 15 |

| Raio | 8 |

| Comprimento médio dos caminhos ($L$) | 5,2322 |

| Coeficiente de clusterização médio ($C$) | 0,2194 |

| Número de triângulos | 40.433 |



**Visualizações geradas:**

- `distribuicao_graus_linear.png` — Histograma da distribuição de graus em escala linear (acompanhado do agrupamento percentual por faixas de grau).

- `visualizacao_grafo_reduzido.png` — Subgrafo induzido pelos 150 maiores *hubs*, com tamanho proporcional ao grau e cor indicando o país de origem.



### Parte II – Algoritmos da Disciplina



Todos os algoritmos foram implementados em Python sobre a lista de adjacência e avaliados com a função de benchmark `avaliar_algoritmo` (`time.perf_counter()`), calculando média, desvio padrão e Intervalo de Confiança (IC 95%) com distribuição **Normal ($Z$)** para $n = 30$ e **t-Student** para $n = 10$:



| Algoritmo | Complexidade | $n$ | Distribuição | Média (ms) | Desvio (ms) | IC 95% (ms) | Resultado Principal |

| :--- | :--- | :---: | :--- | :---: | :---: | :---: | :--- |

| **BFS** | $O(V + E)$ | 30 | Normal ($Z$) | 6,8787 | 0,9921 | [6,5237 ; 7,2337] | 7.624 nós; dist. máx. 11 |

| **DFS (iterativa)** | $O(V + E)$ | 30 | Normal ($Z$) | 11,3230 | 2,3652 | [10,4766 ; 12,1694] | 7.624 nós alcançados |

| **Eulerianidade** | $O(V + E)$ | 30 | Normal ($Z$) | 7,9120 | 1,6431 | [7,3240 ; 8,4999] | Não euleriano (4.280 ímpares) |

| **Dijkstra** ($w=1$) | $O((V+E)\log V)$ | 30 | Normal ($Z$) | 19,7350 | 2,6315 | [18,7933 ; 20,6766] | Dist. máx. 11 saltos |

| **Bellman-Ford** ($w=1$) | $O(V \cdot E)$ | 30 | Normal ($Z$) | 61,3605 | 5,8897 | [59,2529 ; 63,4680] | Dist. máx. 11 (early stop) |

| **Floyd-Warshall** (150 nós) | $O(V^3)$ | 10 | t-Student | 128,7278 | 2,8941 | [126,6576 ; 130,7981] | Dist. máx. finita 6 saltos |

| **Tarjan** | $O(V + E)$ | 30 | Normal ($Z$) | 27,2046 | 3,9620 | [25,7868 ; 28,6224] | 1.929 pontes; 1.338 artic. |

| **Kruskal** ($w=1$) | $O(E \log E)$ | 30 | Normal ($Z$) | 17,0963 | 3,9876 | [15,6694 ; 18,5232] | 7.623 arestas; peso 7.623 |

| **Prim** ($w=1$) | $O((V+E)\log V)$ | 30 | Normal ($Z$) | 56,4024 | 12,5931 | [51,8961 ; 60,9087] | 7.623 arestas; peso 7.623 |



- Texto acadêmico e tabela da Parte II prontos para colar no Overleaf (`parte2_algoritmos.tex`).



### Relatório no Overleaf (Status Atual)



- **Concluído no template:** Introdução, Descrição do Grafo Original, Tratamento Realizado, Metodologia e Parte I.

- **Pronto para integrar:** Seção 3.2 (Parte II – Algoritmos da Disciplina).

- **Ajustes pendentes no PDF atual:** atualizar o valor de $n$ na Seção 2.3 e preencher a legenda da Figura 1.



---



## 4. Em andamento e Próximos Passos (Parte III)



- [ ] **Tópico 1 – Small-World:** rodar o script em Python puro (`parte3_1_small_world.py`) no Colab e preencher $C_{\text{rand}}$, $L_{\text{rand}}$ e $\sigma$ no arquivo `parte3_1_small_world.tex`.

- [ ] **Tópico 2 – Lei de Potência:** rodar análise em escala log-log ($P(k)$, CCDF e MLE), gerar gráfico e redigir subseção em LaTeX.

- [ ] **Tópico 3 – Robustez:** rodar remoção aleatória de 5% vs. remoção dos 5% mais centrais, gerar gráfico comparativo e redigir subseção em LaTeX.

- [ ] **Tópico 4 – Descoberta Mais Interessante:** consolidar o principal *insight* obtido sobre a rede (ex.: homofilia geográfica por país e estrutura de pontes/hubs).

- [ ] **Tópico 5 (Extra) – Modelos Clássicos:** comparação com Erdős–Rényi, Watts–Strogatz e Barabási–Albert.

- [ ] **Finalização:** redigir Discussão Crítica, Conclusão e Referências no Overleaf.

