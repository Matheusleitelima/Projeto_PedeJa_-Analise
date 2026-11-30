
# 📊 Análise de Vendas e Operações — PedeJá (2024–2025)

Este projeto apresenta uma análise completa de dados comerciais e operacionais da **PedeJá**, abrangendo o período de **2024 a 2025**. O objetivo é identificar oportunidades de crescimento, gargalos logísticos, comportamento de compra por canal e fornecer recomendações estratégicas para a tomada de decisão da gestão.

---

## 📈 1. Desempenho de Vendas
* **Faturamento (2024 vs. 2025):** Em 2024, o faturamento foi de **R$ 732,66 mil** (R$ 732.660,00). Em 2025, atingiu **R$ 780.161,97**, registrando um crescimento de **6,48%** no período.
* **Ticket Médio:** **R$ 87,29** por pedido entregue.
* **Melhor Mês do Período:** **Novembro de 2025**.
<img width="496" height="66" alt="image" src="https://github.com/user-attachments/assets/ffee32c0-ca7e-44b5-9ce9-5dda9c4eb4c6" />
<img width="261" height="218" alt="image" src="https://github.com/user-attachments/assets/76a370eb-a3c8-43d9-a990-8d9369e43257" />



---

## ⏰ 2. Sazonalidade e Horários de Venda
* **Horários de Pico:** O principal pico de pedidos ocorre às **20h**, registrando **207 pedidos** *(com fluxo elevado sustentado na faixa entre 19h e 21h)*.
<img width="667" height="369" alt="image" src="https://github.com/user-attachments/assets/fab31113-e7bd-4e2c-aac0-26d942844356" />

* **Dias da Semana:** O **sábado** é o dia com maior volume de vendas, enquanto a **segunda-feira** apresenta o menor desempenho.
<img width="216" height="141" alt="image" src="https://github.com/user-attachments/assets/5d86531d-f8ad-4a91-9ce2-b270c410daf8" />

---

## 🚚 3. Gargalos Operacionais e Logística
* **Bairros com Maior Volume de Pedidos:** Savassi, Funcionários e Lourdes.
<img width="218" height="323" alt="image" src="https://github.com/user-attachments/assets/9c233022-4391-42e7-96fd-a3462e9723c7" />

* **Bairros com Maior Tempo Médio de Entrega:** Castelo, Pampulha e Cidade Nova.
<img width="265" height="172" alt="image" src="https://github.com/user-attachments/assets/0c380cdc-067a-467b-8b7c-ff72ceee0e40" />

* **Bairros com Maior Índice de Cancelamento:** Pampulha, Funcionários e Lourdes
<img width="159" height="274" alt="image" src="https://github.com/user-attachments/assets/c4960883-768d-4fb8-a6f2-6ea356e1a32e" />


### 💡 Diagnóstico de Logística
O bairro **Pampulha** concentra um alto volume de pedidos, possui o **2º maior tempo médio de entrega** e ocupa a **1ª colocação em pedidos cancelados**. Praticamente de segunda a sexta-feira, o tempo de deslocamento para essa região é elevado, o que impacta diretamente a experiência do cliente e gera o cancelamento dos pedidos.

*(Nota de escopo: nesta análise não foi contemplada a quilometragem total percorrida por pedido).*

---

## 📱 4. Performance dos Canais e Comissionamento
* **Canal de Maior Faturamento:** **iFood**.
<img width="251" height="176" alt="image" src="https://github.com/user-attachments/assets/0c1c6bd5-64eb-401e-9d1d-855f50351d3a" />

* **Expansão do App Próprio (2024 vs. 2025):** O aplicativo próprio da PedeJá apresentou forte crescimento:
  * **Faturamento:** Saltou de **R$ 41.822,83** em 2024 para **R$ 173.286,32** em 2025 — um crescimento de **314,34%**.
  * **Pedidos Entregues:** Passou de **456 pedidos** (2024) para **1.897 pedidos** (2025).
  <img width="665" height="291" alt="image" src="https://github.com/user-attachments/assets/916d95be-d91a-44a6-a932-40b20a6cba78" />
  <img width="547" height="291" alt="image" src="https://github.com/user-attachments/assets/aa0f482f-d12d-4533-8b06-15353e1a7a45" />


* **Comissões Pagas aos Marketplaces (Período Total):**
  * **iFood (23%):** R$ 179.660,31
  * **Rappi (20%):** R$ 36.255,35
<img width="199" height="111" alt="image" src="https://github.com/user-attachments/assets/09352b09-3d04-4d98-9833-6c0be08ccfce" />

---

## 🎯 5. Resumo Executivo e Resposta ao Gestor

### 1. Em que horário e em quais dias reforçar a equipe?
Recomenda-se reforçar a equipe operacional nas **sextas-feiras, sábados e domingos**, especialmente na janela de maior fluxo, entre **19h e 21h**, período em que o volume de pedidos supera significativamente a média.

### 2. Quais bairros têm o pior tempo de entrega e se concentram os cancelamentos?
Os três bairros com pior tempo médio de entrega são **Castelo, Pampulha e Cidade Nova**. Ao cruzar esses dados com os cancelamentos (liderados por **Pampulha, Funcionários e Lourdes**), confirma-se a relação entre atraso e desistência: a **Pampulha** lidera o ranking de cancelamentos e o **Castelo** figura entre os 5 bairros com maior índice de pedidos cancelados.

### 3. Quanto o app próprio cresceu e quanto a PedeJá deixou de pagar de comissão?
O aplicativo próprio cresceu **314,34%** em faturamento de um ano para o outro. Como reflexo dessa migração de canal, o valor total pago em comissões (iFood + Rappi) caiu de **R$ 113.760,63** em 2024 para **R$ 102.155,03** em 2025 — gerando uma economia direta de **R$ 11.605,60** em taxas de intermediação.

### 4. Plano de Ação Recomendado
1. **Estratégia Comercial:** Criar combos promocionais exclusivos com desconto no aplicativo próprio da PedeJá para incentivar a migração de clientes dos marketplaces e aumentar a margem líquida.
2. **Operação Interna:** Reforçar a equipe de cozinha e expedição nos horários de pico (19h às 21h, de sexta a domingo).
3. **Logística:** Ampliar a frota de entregadores alocada para rotas mais distantes ou críticas (como Pampulha e Castelo) a fim de reduzir o tempo médio de entrega e diminuir a taxa de cancelamentos.

---

## 🛠️ 6. Documentação Técnica (Medidas DAX)

Abaixo estão as principais medidas DAX desenvolvidas no Power BI para sustentar os indicadores deste projeto:

```dax
Faturamento_Total = 
CALCULATE(
    SUM(fPedidos[Valor_Pedido]), 
    fPedidos[Status] = "Entregue"
)

Faturamento_Total_2025 = 
CALCULATE(
    SUM(fPedidos[Valor_Pedido]), 
    fPedidos[Status] = "Entregue", 
    dCalendario[Ano] = 2025
)

Faturamento_Ano_Anterior = 
CALCULATE(
    [Faturamento_Total],
    SAMEPERIODLASTYEAR(dCalendario[Data])
)

Faturamento_2025_Com_Seta = 
VAR Atual = [Faturamento_Total_2025]
VAR Anterior = [Faturamento_Ano_Anterior] 
VAR Variacao = DIVIDE(Atual - Anterior, Anterior)
VAR Seta = IF(Atual >= Anterior, "▲ ", "▼ ") 
VAR TextoPct = IF(ISBLANK(Variacao), "", " (" & FORMAT(Variacao, "+0.00%;-0.00%;0.00%") & ")")
RETURN
    Seta & FORMAT(Atual, "#,##0.00") & TextoPct

Cor_Faturamento = 
IF(
    [Faturamento_Total] > [Faturamento_Ano_Anterior],
    "#107C41",  
    "#D13438"
)

Quantidade Pedidos = 
CALCULATE(
    COUNTROWS(fPedidos), 
    fPedidos[Status] = "Entregue"
)

Pedidos cancelados = 
CALCULATE(
    COUNTROWS(fPedidos), 
    fPedidos[Status] = "Cancelado"
)

Ticket Médio = 
DIVIDE(
    [Faturamento_Total],
    [Quantidade Pedidos],
    0
)

Tempo Medio de entrega = 
AVERAGE(fPedidos[Tempo_Entrega_Min])

Comissao Canais = 
SUMX(
    VALUES(dCanal[Canal]),
    SWITCH(
        dCanal[Canal],
        "iFood", [Faturamento_Total] * 0.23,
        "Rappi", [Faturamento_Total] * 0.20,
        0
    )
)
```
