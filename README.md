# 📊 Dividendos Sustentáveis: BESST vs Não-BESST

👉 **[🔗 Acesse o Dashboard Interativo (GitHub Pages)](https://mhirokitomida.github.io/analise_dividendos_sustentaveis/)**

---

## 📌 Sobre o projeto

Este projeto investiga se empresas pertencentes a setores tradicionalmente reconhecidos como bons pagadores de dividendos — agrupados como **BESST** (**Bancos, Energia, Saneamento, Seguros e Telecomunicações**) — apresentam maior probabilidade de possuir **políticas sustentáveis de dividendos** quando comparadas ao grupo **Não-BESST** dentro da composição analisada do Ibovespa.

O foco do estudo não é apenas identificar empresas que pagam dividendos, mas sim empresas que **sustentam essa política ao longo do tempo** com respaldo econômico e financeiro.

---

## 🎯 Objetivo

Avaliar, de forma quantitativa e estatística, se existe associação entre:

- 📌 Pertencimento ao grupo **BESST**
- 📌 Sustentabilidade da política de dividendos

---

## 🧠 Metodologia

A análise foi construída em três blocos principais:

### 1. Construção da base

- Empresas da composição analisada do Ibovespa com histórico completo
- Remoção de duplicidades por empresa, mantendo o ticker com maior participação no índice
- Consolidação dos indicadores fundamentalistas anuais

### 2. Classificação de dividendos sustentáveis

Cada empresa recebe um **score de sustentabilidade** com base em critérios como:

- Consistência no pagamento de dividendos
- Dividend Yield acima do threshold em múltiplos anos
- Payout em faixa saudável
- Lucro líquido positivo na maior parte do período
- Preservação relevante do lucro final em relação ao lucro inicial

A partir desse score, as empresas são classificadas como:

- ✅ **Sustentáveis**
- ❌ **Não sustentáveis**

### 3. Testes estatísticos

Para avaliar a associação entre grupo setorial e sustentabilidade, foram utilizados:

- 📊 **Qui-quadrado de independência**
- 🔬 **Teste Exato de Fisher**
- 🔁 **Teste de Permutação**
- 📏 **Cramér’s V** para tamanho de efeito
- 🎯 **Odds Ratio** para leitura econômica da diferença entre os grupos

---

## 📈 Principais Resultados

- O grupo **BESST** apresentou **maior proporção de empresas sustentáveis**
- A diferença observada foi **economicamente plausível**
- Porém, os testes estatísticos **não indicaram significância ao nível de 5%**
- O tamanho de efeito foi **positivo, mas pequeno**

Na amostra final:

- **BESST:** 16 sustentáveis e 8 não sustentáveis
- **Não-BESST:** 24 sustentáveis e 27 não sustentáveis

Resultados estatísticos:

- **Qui-quadrado:** p = 0.1803
- **Fisher:** p = 0.1403
- **Permutação:** p = 0.1426
- **Odds Ratio (interpretação BESST):** 2.25
- **Cramér’s V:** 0.1547

👉 Isso sugere que:

> Existe uma **diferença descritiva e economicamente coerente** entre BESST e Não-BESST,  
> mas não evidência estatística forte o suficiente para afirmar, com alta confiança,  
> que essa associação não ocorreu por acaso nesta amostra.

---

## 📊 Visualizações

O projeto inclui um relatório HTML interativo com:

- Gráficos comparativos entre **BESST** e **Não-BESST**
- Tabela de contingência
- Proporções por grupo
- Distribuição do score de sustentabilidade
- Teste de permutação visual
- Tabelas interativas com busca, ordenação e scroll

---

## 🌐 Visualização do projeto

👉 https://mhirokitomida.github.io/analise_dividendos_sustentaveis/

---

## ⚠️ Observações importantes

- O estudo identifica **associação, não causalidade**
- Os resultados dependem dos critérios definidos para sustentabilidade
- A amostra está restrita à **composição analisada do Ibovespa**
- A diferença observada é **economicamente plausível**, mas **estatisticamente inconclusiva** ao nível tradicional de 5%

---

## 🧠 Principais Aprendizados

- Há **diferença descritiva** entre BESST e Não-BESST
- O grupo BESST concentrou **maior proporção de empresas sustentáveis**
- Os testes estatísticos **não forneceram evidência conclusiva** ao nível de 5%
- O tamanho de efeito sugere uma associação **positiva, porém pequena**
- O uso conjunto de **Qui-quadrado, Fisher e Permutação** reforçou a robustez da leitura
- O **score de sustentabilidade** ajudou a diferenciar empresa que apenas paga dividendos de empresa que realmente sustenta essa política

---

## 🏁 Conclusão

O estudo sugere que empresas do grupo **BESST** apresentaram maior proporção de políticas sustentáveis de dividendos do que o grupo **Não-BESST** dentro da composição analisada do Ibovespa.

No entanto, essa diferença **não se mostrou estatisticamente significativa** nos testes aplicados. Assim, a leitura mais correta é a de uma **evidência sugestiva, mas não conclusiva**.

Em termos práticos:

> setores tradicionalmente associados a dividendos podem, sim, concentrar mais empresas com políticas sustentáveis,  
> mas **pagar dividendos com frequência não é o mesmo que sustentar essa política com qualidade ao longo do tempo**.
