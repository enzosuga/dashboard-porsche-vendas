# 🏁 Dashboard de Vendas Porsche (HTML + GitHub Pages)

Dashboard interativa num **único arquivo HTML**, feita a partir da planilha de 100 vendas da Porsche do desafio da DIO, e publicada no GitHub Pages.

🔗 **Dashboard publicada:** https://enzosuga.github.io/dashboard-porsche-vendas/

![Visão geral da dashboard](images/01-visao-geral.png)

---

## ❓ As três perguntas de negócio

| # | Pergunta | Como a dashboard responde | Por que escolhi |
|---|---|---|---|
| 1 | **Quais famílias e modelos trazem mais receita?** | Barras de receita por família (911, Taycan, Cayenne, Macan, Panamera, 718) e top 5 modelos | Mostra onde concentrar estoque, test-drives e campanhas. É a primeira pergunta de quem gerencia uma concessionária. |
| 2 | **Em quais estados a receita se concentra?** | Top 10 estados por receita, com a participação de cada um | Mostra quais mercados merecem mais lojas e equipe e onde há espaço para crescer. |
| 3 | **Como os clientes pagam, e quanto cada forma vale?** | Receita por forma de pagamento e ticket médio por forma | Mostra se vale reforçar financiamento e leasing ou priorizar o pagamento direto. Isso afeta caixa e parcerias com bancos. |
| + | *Bônus:* em que etapa da entrega está a receita vendida? | Barra empilhada: Entregue, A caminho, Em aprovação, Cancelada | Venda que não foi entregue ainda não virou caixa. Por isso existe o indicador "Receita a entregar". |

Cada pergunta tem uma **resposta escrita** logo abaixo do título, por exemplo "911 lidera com 34% da receita…". Ela é calculada na hora e muda junto com os filtros.

### O que a base completa responde

- **P1:** a família **911** lidera com **34%** da receita (US$ 4,17 mi em 22 vendas), seguida de **Taycan** (19%) e **Cayenne** (17%). O modelo que mais faturou foi o **911 Dakar**.
- **P2:** **TX** (17%) e **CA** (16%) somam **33%** da receita. Há vendas em 32 estados.
- **P3:** **Wire transfer** é a forma de pagamento que mais traz receita (**33%**), e financiamento + leasing somam **22%**.
- **Bônus:** **58%** da receita (US$ 7,12 mi) ainda não foi entregue, e 7 vendas foram canceladas (US$ 625 mil).

---

## 🎛️ O que a dashboard tem

- **Indicadores de topo:** receita, vendas, ticket médio, receita a entregar e canceladas.
- **Seis filtros:** família, modelo, estado, ano do modelo, forma de pagamento e etapa da entrega.
  - O filtro de modelo mostra só os modelos da família escolhida.
- **Clique nas barras** de família, estado e pagamento para filtrar. Um segundo clique desfaz o filtro.
- **Chips de filtros ativos,** cada um com um botão × para remover, e um botão **Limpar filtros**.
- **Link com filtros:** o recorte fica no endereço, então dá para compartilhar uma visão pronta. Por exemplo, [`#estado=CA`](https://enzosuga.github.io/dashboard-porsche-vendas/#estado=CA) ou [`#familia=Taycan`](https://enzosuga.github.io/dashboard-porsche-vendas/#familia=Taycan).
- **Tabela de vendas** do recorte, que ordena ao clicar no título da coluna.
- **Visual:**
  - Fundo grafite e off-white, com o vermelho como cor de destaque.
  - Tipografia do sistema (Segoe UI / Bahnschrift para números).
  - Layout responsivo, que funciona no celular.
- **Sem dependências:** nada de bibliotecas, fontes ou CDN externos. Os gráficos são HTML/CSS e os dados estão embutidos no próprio `index.html`.

### Exemplos de filtro aplicado

**Estado = CA:** 16 vendas e US$ 1,97 mi de receita. Lá, 911 e Taycan ficam quase empatados, e a transferência bancária vira a principal forma de pagamento.

![Filtro estado CA](images/03-filtro-estado-ca.png)

**Família = Taycan:**

![Filtro família Taycan](images/04-filtro-familia-taycan.png)

Dashboard completa, sem filtros: [images/02-dashboard-completa.png](images/02-dashboard-completa.png)

---

## 🧹 Tratamento da base antes de ir para a IA

A planilha tem cada campo em duas versões: o dado cru e o sanitizado. O tratamento foi este:

1. **Fiquei só com as colunas sanitizadas:** `SaleDateSanitized`, `PorscheModelSanitized`, `ModelYearSanitized`, `SalesPriceSanitized`, `VehicleMileageSanitized`, `PayMethodSanitized`, `CitySanitized`, `StateSanitized` e `DeliveryStatusSanitized`.
2. **Converti os textos em números:**
   - preço: `"79500.00"` → `79500`;
   - ano: `"2022"` → `2022`;
   - quilometragem: `"9800"` → `9800`.
   - O resultado foi salvo como valores, sem fórmulas.
3. **Retirei os dados pessoais.** `customer_name` e `salesperson` (nomes de clientes e vendedores) foram removidos, porque a base fica embutida no HTML público.
4. **Datas inválidas:** 24 das 100 datas vieram como `INVALID`, por exemplo `2024-02-30` e `April 31st, 2024`. Elas ficaram em branco.
   - Por isso **não usei a data como pergunta**: uma tendência mensal com 24% de buracos levaria a conclusões erradas.
   - A tabela mostra essas vendas com "—".
5. **Criei campos novos:**
   - **Família:** a primeira palavra do modelo. "911 Turbo S" → 911.
   - **Etapa da entrega:** os 10 status viraram 4 grupos.
     - Entregue: Delivered
     - A caminho: In Transit, Shipped, Awaiting Delivery, Awaiting Pickup
     - Em aprovação: Pending, Pending Approval, Pending Review, Awaiting Review
     - Cancelada: Cancelled
6. **Traduzi as formas de pagamento:**
   - Credit Card → Cartão de crédito
   - Financing → Financiamento
   - Lease → Leasing
   - Cash → Dinheiro
   - Crypto Payment → Cripto
   - "Wire transfer" e "ACH" ficaram com o nome original, para não confundir com "Transferência bancária" (Bank Transfer), que é uma categoria separada.
7. **Regra de receita:** receita, vendas e ticket médio contam só as vendas **não canceladas**. As canceladas aparecem num indicador próprio.

A base tratada está em [`dados/base-tratada.csv`](dados/base-tratada.csv): 100 linhas e 12 colunas, sem nomes de pessoas.

---

## 🤖 Ferramenta usada e o prompt

**Ferramenta:** usei um **agente de IA**, o Claude no Claude Code. Não usei o ChatGPT com Canvas. O agente trabalha com ferramentas:

- lê a planilha;
- faz o tratamento com Python;
- escreve o `index.html`;
- abre a página num navegador para testar os filtros e ler o console;
- publica no GitHub.

Na prática, esse fluxo é o do "agente com skill": a IA não só gera o código, ela também testa e corrige.

**Pedido inicial:** foi o próprio enunciado do desafio, junto com a planilha. A partir dele, a especificação que guiou a dashboard foi esta:

```text
Crie uma dashboard em HTML, em um único arquivo (index.html), sem bibliotecas externas,
com os dados embutidos, a partir das 100 vendas da Porsche (só colunas sanitizadas,
sem nomes de clientes e vendedores).

Ela deve responder três perguntas de negócio, cada uma com um gráfico e uma frase de
resposta calculada a partir dos dados:
1. Quais famílias e modelos trazem mais receita? (barras por família + top 5 modelos)
2. Em quais estados a receita se concentra? (top 10 estados)
3. Como os clientes pagam e quanto cada forma vale? (receita e ticket médio por forma)
Extra: em que etapa da entrega está a receita (entregue, a caminho, em aprovação, cancelada).

Indicadores no topo: receita, vendas, ticket médio, receita a entregar e canceladas.
Receita considera só vendas não canceladas.

Filtros: família, modelo (dependente da família), estado, ano do modelo, forma de
pagamento e etapa da entrega, com botão "Limpar filtros". Clicar numa barra filtra.
Tabela com as vendas do recorte, ordenável.

Visual: fundo off-white, cabeçalho grafite, vermelho como destaque, cartões brancos
com cantos arredondados, tipografia limpa, números grandes nos indicadores,
textos em português e valores em US$. Responsivo.
```

### O que mudou até a versão final

| Versão | Mudança | Por quê |
|---|---|---|
| Ideia inicial | Tirei a pergunta "Como as vendas evoluem mês a mês?" | 24% das datas eram inválidas, e o gráfico ficaria enganoso |
| v1 | Primeira versão com as 3 perguntas, os filtros e a tabela | — |
| v2 | Os filtros passaram a ficar no endereço (`#estado=CA`) | Para compartilhar um recorte pronto e gerar os prints com filtro |
| v3 | **Correção pelo console:** ao limpar os filtros, o navegador dava `SecurityError: Failed to execute 'replaceState' on 'History'` com a página aberta como arquivo local. A atualização do link foi protegida com `try/catch` | O erro travava a atualização do endereço fora do GitHub Pages |
| v3 | Valores zerados passaram a aparecer como "US$ 0" em vez de "$0" | Manter o padrão de moeda em todos os cartões |

### Como conferi

- Recalculei os números à parte, em Python, direto na base tratada. Bateram:
  - 93 vendas ativas, receita de US$ 12.202.551 e ticket médio de US$ 131.210;
  - 911 com 34%, TX com 17% e wire transfer com 33%.
- Testei os filtros no navegador:
  - clique em barra;
  - clique de novo para desfazer;
  - modelo dependente da família;
  - remover um chip;
  - limpar filtros;
  - recorte só de canceladas;
  - ordenar a tabela.
- Ao final, o console ficou sem erros.

---

## ▶️ Como reproduzir

1. Abra `index.html` no navegador. Funciona offline, sem servidor.
2. Para publicar:
   - suba o `index.html` para um repositório público;
   - vá em **Settings › Pages › Deploy from a branch** e escolha `main` / `(root)`.
3. Para trocar os dados, substitua o conteúdo de `const DATA = [...]` no `index.html` por um array no mesmo formato de `dados/base-tratada.csv`.

---

## 📁 Arquivos

```
├── index.html                       # a dashboard (arquivo único, dados embutidos)
├── README.md
├── dados/
│   └── base-tratada.csv             # base tratada, só colunas sanitizadas, sem nomes
└── images/
    ├── 01-visao-geral.png           # topo da dashboard
    ├── 02-dashboard-completa.png    # página inteira, sem filtros
    ├── 03-filtro-estado-ca.png      # exemplo com filtro Estado = CA
    └── 04-filtro-familia-taycan.png # exemplo com filtro Família = Taycan
```

> Dados fictícios de estudo, fornecidos pela DIO. Este projeto não tem relação com a Porsche AG.

Projeto feito para o desafio **Dashboard de Vendas Porsche em HTML** da [DIO](https://www.dio.me/).
