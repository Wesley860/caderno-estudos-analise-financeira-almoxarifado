# Caderno Tematico com IA: Analise de Dados Financeiros e Almoxarifado

Projeto pratico desenvolvido para o desafio da DIO sobre uso de Inteligencia Artificial como ferramenta de aprendizagem ativa.

O objetivo deste repositorio e organizar um caderno tematico para estudar como a analise de dados pode apoiar decisoes em duas areas muito importantes da administracao: dados financeiros e controle de almoxarifado.

## Contexto e Objetivos

O tema escolhido foi:

**Analise de dados financeiros aplicada ao controle de almoxarifado, estoques e gastos publicos/administrativos.**

Esse assunto foi escolhido porque une tres necessidades reais:

1. Entender melhor receitas, despesas, empenhos, pagamentos e saldos.
2. Controlar materiais de consumo, entradas, saidas, estoque minimo e perdas.
3. Transformar dados em relatorios e dashboards para decisao.

Objetivos de estudo:

1. Aprender conceitos basicos de analise financeira.
2. Entender indicadores de almoxarifado e gestao de estoques.
3. Relacionar contabilidade, patrimonio e materiais de consumo.
4. Criar perguntas melhores para estudar com IA.
5. Montar um miniguia reutilizavel para revisoes futuras.
6. Preparar base para futuros dashboards em Power BI.

## Curadoria de Fontes

As fontes abaixo foram selecionadas por serem abertas, institucionais e relacionadas ao tema.

| Fonte | Tipo | Uso no estudo |
|---|---|---|
| Manual de Contabilidade Aplicada ao Setor Publico - MCASP, STN | PDF/manual | Base sobre contabilidade publica, patrimonio, estoques e mensuracao de almoxarifado |
| MCASP 9ª Edicao - PDF | PDF/manual | Consulta sobre estoques, custo historico, valor realizavel liquido e preco medio ponderado |
| Manual de Gestao de Material em Almoxarifado - Governo da Bahia | PDF/manual | Base para processos de almoxarifado, recebimento, armazenagem e controle |
| Almoxarifado Virtual Nacional - gov.br | Pagina institucional | Exemplo atual de modernizacao da gestao de materiais de consumo |
| Gestao de Suprimentos - Governo de Minas Gerais | Pagina institucional | Referencia sobre recebimento, armazenamento, separacao, expedicao e inventarios |

Links:

1. https://www.tesourotransparente.gov.br/publicacoes/manual-de-contabilidade-aplicada-ao-setor-publico-mcasp/2013/26
2. https://cdn.tesouro.gov.br/sistemas-internos/apex/producao/sistemas/thot/arquivos/publicacoes/41943_1389208/MCASP%209%C2%AA%20Edi%C3%A7%C3%A3o_.pdf
3. https://www.ba.gov.br/administracao/sites/site-saeb/files/migracao_2024/uploads/Manual_de_Gestao_de_Material_em_Almoxarifado.pdf
4. https://www.gov.br/compras/pt-br/agente-publico/logistica-publica-sustentavel/acoes-sustentaveis-e-inovacoes/almoxarifado-virtual-nacional
5. https://www.mg.gov.br/planejamento/pagina/logistica/gestao-de-suprimentos

## Como eu usaria no NotebookLM

Notebook criado:

https://notebooklm.google.com/notebook/b8752c18-f2e5-4f8e-a23d-2ec3d63464bb

Fluxo sugerido:

1. Criar um notebook com o titulo `Analise Financeira e Almoxarifado`.
2. Fazer upload das fontes selecionadas.
3. Pedir uma visao geral dos documentos.
4. Criar perguntas separadas por area: financeiro, almoxarifado, indicadores e dashboard.
5. Consolidar os melhores resultados neste README.

## Engenharia de Prompts e Cicatrizes

### Prompt 1 - Visao geral

```text
Voce e um professor de administracao publica e analise de dados.
Com base nas fontes enviadas, explique a relacao entre dados financeiros, estoques e almoxarifado.
Responda em linguagem simples, com exemplos praticos.
```

Resultado esperado:

- Entender que almoxarifado tambem tem impacto financeiro.
- Relacionar compras, entradas de materiais, consumo, perdas e saldo em estoque.
- Perceber que dados financeiros e dados de materiais devem ser analisados juntos.

Cicatriz:

Quando o prompt fica muito amplo, a IA tende a responder de forma generica. A melhoria foi pedir exemplos praticos e separar os temas.

### Prompt 2 - Indicadores

```text
Liste indicadores que posso criar para analisar dados financeiros e almoxarifado.
Separe em duas tabelas:
1. Indicadores financeiros.
2. Indicadores de almoxarifado.
Para cada indicador, mostre: nome, formula, interpretacao e exemplo de uso.
```

Resultado esperado:

- Total empenhado.
- Total pago.
- Saldo a pagar.
- Percentual pago.
- Giro de estoque.
- Consumo medio mensal.
- Estoque minimo.
- Itens sem movimentacao.
- Perdas ou ajustes de estoque.

Cicatriz:

A IA pode sugerir indicadores sem explicar como calcular. A versao melhorada exige formula e interpretacao.

### Prompt 3 - Glossario

```text
Crie um glossario para iniciantes com os principais conceitos encontrados nas fontes.
Inclua termos de contabilidade, analise financeira e almoxarifado.
Use definicoes curtas e exemplos.
```

Resultado esperado:

- Empenho.
- Liquidacao.
- Pagamento.
- Estoque.
- Almoxarifado.
- Material de consumo.
- Preco medio ponderado.
- Inventario.
- Dashboard.

Cicatriz:

Alguns termos podem variar conforme o contexto publico ou privado. A melhoria foi pedir exemplos e sinalizar quando o conceito for mais usado no setor publico.

### Prompt 4 - Dashboard

```text
Imagine que tenho uma planilha com colunas:
data, item, categoria, fornecedor, quantidade_entrada, quantidade_saida, valor_unitario, valor_total, setor_solicitante, empenho, pagamento.

Sugira um dashboard em Power BI para analisar financeiro e almoxarifado.
Informe cartoes, graficos, filtros e perguntas de negocio.
```

Resultado esperado:

- Cartao de valor total comprado.
- Cartao de valor total pago.
- Grafico de consumo por categoria.
- Ranking de fornecedores.
- Itens com maior saida.
- Itens parados.
- Filtro por periodo, setor e categoria.

Cicatriz:

A IA pode montar uma lista bonita, mas pouco acionavel. A melhoria foi pedir perguntas de negocio junto com os visuais.

## Miniguia de Estudo

### 1. O que e analise de dados financeiros?

Analise de dados financeiros e o processo de transformar registros de valores, datas, fornecedores, empenhos, pagamentos e saldos em informacoes uteis para decisao.

Exemplos de perguntas:

- Quanto foi gasto no periodo?
- Quanto ja foi pago?
- Qual fornecedor recebeu mais?
- Quais categorias consomem mais recursos?
- Existe saldo pendente?

### 2. O que e almoxarifado?

Almoxarifado e a area responsavel por receber, armazenar, controlar e distribuir materiais. Em uma organizacao, ele ajuda a evitar falta de material, excesso de compras, desperdicio e perda de controle patrimonial.

Exemplos de perguntas:

- Quais itens entram e saem com mais frequencia?
- Existe material parado?
- O estoque atual cobre quantos meses de consumo?
- Quais setores solicitam mais materiais?

### 3. Relacao entre financeiro e almoxarifado

Toda compra de material gera impacto financeiro. Quando a organizacao compra muito, pode prender dinheiro em estoque. Quando compra pouco, pode faltar material. Por isso, a analise deve equilibrar custo, consumo e disponibilidade.

### 4. Indicadores financeiros

| Indicador | Formula simples | Interpretacao |
|---|---|---|
| Total empenhado | Soma dos empenhos | Valor reservado/comprometido |
| Total pago | Soma dos pagamentos | Valor efetivamente pago |
| Saldo a pagar | Empenhado - pago | Valor pendente |
| Percentual pago | Pago / empenhado | Nivel de execucao financeira |
| Gasto por categoria | Soma por grupo | Mostra onde o dinheiro foi aplicado |

### 5. Indicadores de almoxarifado

| Indicador | Formula simples | Interpretacao |
|---|---|---|
| Consumo medio | Saidas / meses | Media de uso mensal |
| Estoque atual | Entradas - saidas | Quantidade disponivel |
| Giro de estoque | Consumo / estoque medio | Velocidade de movimentacao |
| Cobertura de estoque | Estoque atual / consumo medio | Quantos meses o estoque suporta |
| Itens sem movimento | Itens sem saida no periodo | Pode indicar excesso ou obsolescencia |

### 6. Campos importantes em uma base de dados

Campos financeiros:

- data
- fornecedor
- empenho
- valor_empenhado
- valor_pago
- saldo
- categoria
- centro_de_custo

Campos de almoxarifado:

- item
- codigo_item
- categoria_item
- unidade_medida
- quantidade_entrada
- quantidade_saida
- estoque_atual
- valor_unitario
- setor_solicitante

### 7. Ideia de dashboard

Cartoes:

- Total empenhado.
- Total pago.
- Saldo a pagar.
- Estoque atual total.
- Quantidade de itens sem movimentacao.

Graficos:

- Barras: gastos por categoria.
- Colunas: consumo mensal.
- Linha: evolucao de pagamentos.
- Tabela: itens com maior saida.
- Ranking: fornecedores por valor.

Filtros:

- Periodo.
- Categoria.
- Fornecedor.
- Setor solicitante.
- Item.

## Glossario

**Almoxarifado:** area responsavel pela guarda e controle de materiais.

**Analise de dados:** processo de transformar dados brutos em informacoes para decisao.

**Dashboard:** painel visual com indicadores, graficos e filtros.

**Empenho:** etapa em que a administracao reserva valor para uma despesa.

**Estoque:** conjunto de materiais armazenados para uso futuro.

**Giro de estoque:** indicador que mostra a velocidade com que o estoque se movimenta.

**Inventario:** conferencia fisica e documental dos materiais existentes.

**Material de consumo:** item usado nas atividades da organizacao e que normalmente nao permanece como bem permanente.

**Pagamento:** etapa em que o valor devido e efetivamente pago.

**Preco medio ponderado:** metodo de mensuracao que calcula o custo medio dos itens considerando quantidades e valores de compra.

**Saldo a pagar:** diferenca entre valor empenhado e valor pago.

## Prompts Reutilizaveis

### Prompt para resumo

```text
Resuma este documento em topicos, destacando conceitos que ajudam na analise financeira e no controle de almoxarifado.
```

### Prompt para indicadores

```text
Com base nestes dados, sugira indicadores financeiros e de almoxarifado.
Para cada indicador, informe formula, interpretacao e possivel grafico no Power BI.
```

### Prompt para dashboard

```text
Crie um plano de dashboard para Power BI usando estes campos:
[cole aqui as colunas da planilha]
Separe em cartoes, graficos, filtros e perguntas de negocio.
```

### Prompt para explicar dados

```text
Analise esta tabela como se fosse um relatorio para gestor.
Destaque problemas, oportunidades, riscos e proximas acoes.
```

### Prompt para estudar

```text
Explique este tema para iniciante.
Use exemplos praticos de uma prefeitura, escola, hospital ou empresa com almoxarifado.
No final, crie 5 perguntas de revisao.
```

## Possiveis Evolucoes

1. Criar uma planilha de exemplo com dados ficticios.
2. Montar dashboard no Power BI.
3. Criar notebook Python com pandas para limpar e analisar os dados.
4. Usar NotebookLM para comparar fontes.
5. Integrar o material ao Assistente PC como conhecimento local.

## Conclusao

Este projeto mostra como a IA pode ser usada como ferramenta de aprendizagem ativa. O foco nao foi apenas pedir respostas prontas, mas organizar fontes, testar prompts, registrar dificuldades e transformar o estudo em um material reutilizavel.

O resultado e um caderno tematico que conecta analise financeira, controle de almoxarifado e visualizacao de dados, com aplicacao direta em administracao, setor publico, empresas e projetos de dados.
