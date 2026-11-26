# 📈 Previsão de Demanda / Price Elasticity & Demand Forecast (Pricing Science)

Modelo preditivo baseado em **Machine Learning (Gradient Boosting)** para estimar a elasticidade-preço da demanda, prever o impacto em volume de vendas após reajustes de preço e identificar o ponto ótimo de maximização de lucro líquido por SKU e canal.

> 🔗 **Projeto Complementar:** Este repositório trabalha em conjunto com o motor prescritivo [dynamic-pricing-engine](https://github.com), validando financeiramente as alterações de preço sugeridas pelas regras competitivas.

---

## 🎯 Problema de Negócio

Alterar preços apenas com base na concorrência ou margem mínima responde *qual preço cobrar*, mas não responde à principal dúvida da diretoria comercial:
* **"Se eu subir o preço em 4% no Marketplace 3P, quantas vendas vou perder?"**
* **"A queda no volume será compensada pelo aumento da margem unitária, gerando mais lucro total?"**

Este modelo resolve esse trade-off simulando cenários de **Volume × Margem** antes da publicação do preço.

---

## 🧠 Metodologia e Engenharia de Features

O modelo é treinado sobre o histórico diário de vendas e preços por `SKU + Canal`, utilizando variáveis-chave de *Pricing*:

1. **Índice de Competitividade (`price_index`):**
   $$\text{Price Index} = \frac{\text{Preço Praticado}}{\text{Menor Preço do Concorrente}}$$
   * Valores `< 1.0` indicam vantagem competitiva; valores `> 1.0` medem o prêmio de preço cobrado frente ao mercado.
2. **Elasticidade Não-Linear (`GradientBoostingRegressor`):** Captura a queda acelerada de conversão quando o preço ultrapassa barreiras psicológicas ou se distancia da Buy Box.
3. **Sazonalidade e Calendário:** Efeito de fins de semana e meses de maior demanda.
4. **Otimização de Lucro Líquido:**
   $$\text{Lucro Total Projetado} = \left( \text{Preço} \times (1 - \text{Impostos e Taxas}) - \text{Custo Unitário} \right) \times \text{Demanda Prevista}$$

---

## 📊 Principais Saídas do Modelo

* **Tabela de Impacto Financeiro:** Compara lado a lado o cenário atual vs. o preço sugerido (Vendas/Mês antes e depois, Variação % de volume e Delta de Lucro Líquido em R$).
* **Curva de Otimização de Lucro:** Gráfico de dois eixos cruzando a **Curva de Demanda (Unidades)** com a **Curva de Lucro Líquido (R$)** para encontrar o ponto exato de maximização de resultado.

---

## 🛠️ Tecnologias Utilizadas

* **Python 3.10+**
* **Scikit-Learn** (`GradientBoostingRegressor` para previsão de demanda)
* **Pandas & NumPy** (Engenharia de features e simulação vetorizada de cenários)
* **Matplotlib** (Visualização das curvas de elasticidade e lucro)

---

## ▶️ Como Executar

1. Salve uma cópia deste notebook no **Google Colab** ou clone o repositório:
   ```bash
   git clone https://github.com
   ```
2. Instale as dependências:
   ```bash
   pip install pandas numpy scikit-learn matplotlib
   ```
3. Execute as células para treinar o modelo, gerar a tabela de impacto financeiro e visualizar a curva de otimização.
