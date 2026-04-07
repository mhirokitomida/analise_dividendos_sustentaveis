# 📊 Dividendos Sustentáveis: BESST vs Ibovespa

👉 **[🔗 Acesse o Dashboard Interativo (GitHub Pages)](https://mhirokitomida.github.io/analise_dividendos_sustentaveis/)**

---

## 📌 Sobre o projeto

Este projeto investiga se empresas pertencentes a setores tradicionalmente reconhecidos como bons pagadores de dividendos — agrupados como **BESST** (Bancos, Energia, Saneamento, Seguros e Telecomunicações) — apresentam maior probabilidade de possuir **políticas sustentáveis de dividendos** em comparação com o restante do Ibovespa.

---

## 🎯 Objetivo

Avaliar, de forma quantitativa e estatística, se existe associação entre:

- 📌 Pertencimento ao grupo BESST  
- 📌 Sustentabilidade da política de dividendos  

---

## 🧠 Metodologia

A análise foi construída em três etapas principais:

### 1. Construção da base

- Empresas do Ibovespa com histórico completo
- Remoção de duplicidades por empresa (mantendo o ticker com maior peso no índice)
- Consolidação de indicadores financeiros anuais

---

### 2. Classificação de dividendos sustentáveis

Cada empresa recebe um **score de sustentabilidade (0 a 5)** com base em critérios como:

- Consistência no pagamento de dividendos
- Dividend Yield mínimo em múltiplos anos
- Payout dentro de faixa saudável
- Lucro líquido positivo e consistente
- Preservação do nível de lucro ao longo do tempo

A partir desse score, as empresas são classificadas como:

- ✅ Sustentáveis  
- ❌ Não sustentáveis  

---

### 3. Testes estatísticos

Para avaliar a associação entre grupo e sustentabilidade, foram utilizados:

- 📊 **Qui-quadrado de independência**
- 🔬 **Teste Exato de Fisher**
- 🔁 **Teste de Permutação (p-valor empírico)**
- 📏 **Cramér’s V (tamanho de efeito)**
- 🎯 **Odds Ratio (interpretação econômica)**

---

## 📈 Principais Resultados

- O grupo **BESST apresentou maior proporção de empresas sustentáveis**
- A diferença é **economicamente relevante**
- Porém, **não foi estatisticamente significativa ao nível de 5%**

👉 Isso sugere que:

> Existe um padrão consistente nos dados, mas não evidência estatística forte o suficiente para afirmar que a relação não ocorreu por acaso.

---

## 📊 Visualizações

O projeto inclui um relatório HTML interativo com:

- Gráficos comparativos entre BESST e Não-BESST  
- Tabela de contingência  
- Distribuição de score de sustentabilidade  
- Teste de permutação visual  
- Tabelas filtráveis e interativas  

---

## 🌐 Visualização do projeto

👉 https://mhirokitomida.github.io/analise_dividendos_sustentaveis/

---

## ⚠️ Observações importantes

- O estudo identifica **associação, não causalidade**
- Resultados dependem dos critérios definidos para sustentabilidade
- Amostra limitada ao universo do Ibovespa

---

## 🧠 Principais Aprendizados

- Existe **diferença econômica** entre BESST e Não-BESST  
- A diferença **não foi estatisticamente significativa** ao nível de 5%  
- O tamanho de efeito sugere uma associação **moderada**  
- O uso combinado de **Qui-quadrado, Fisher e Permutação** fortaleceu a robustez da análise  
- O **score de sustentabilidade** permitiu diferenciar empresas que apenas pagam dividendos daquelas que realmente sustentam essa política  

---

## 🏁 Conclusão

Setores tradicionalmente associados ao pagamento de dividendos tendem a concentrar empresas com políticas mais consistentes, mas:

> **Pagar dividendos com frequência não é o mesmo que sustentar essa política com qualidade ao longo do tempo.**
