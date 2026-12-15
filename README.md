# Power BI Comercial
Análise de Performance Comercial  
 
 # SOBRE O PROJETO
 Este é um projto de análise de dados desenvolvido no Power BI, com foco na exploração de informações comerciais, desempenho de vendas e distribuição dos resultados por diferentes perspectivas do negócio.

 O objetivo foi transformar uma base de dados de vendas em relatórios visuais e interativos, utilizando indicadores e diferentes recursos de visualização para compreender melhor o desempenho comercial.

O projeto foi dividido em quatro visões de negócio, além de uma página de navegação. Cada visão explora uma perspectiva diferente das informações, permitindo analisar as vendas por segmento, categoria, fabricante, pontos de venda, fatores associados ao faturamento e desempenho regional dos vendedores.

# OBJETIVO DA ANÁLISE
Explorar os dados comerciais para responder a perguntas como:

- Como as vendas se distribuem entre os diferentes segmentos?
- Quais categorias de produtos apresentam maior participação nas vendas?
- Como os fabricantes se comparam em relação ao valor vendido?
- Como as categorias de produtos se comportam nos diferentes pontos de venda?
- Quais características aparecem relacionadas ao valor das vendas?
- Como o desempenho comercial está distribuído entre os vendedores e as regioões? 

A partir dessas perguntas, a proposta foi organizar os dados em relatórios que facilitassem a interpretação dos resultados e a indentificação de padrões de desempenho comercial.

# CONHECENDO AS QUATRO VISÕES DO PROJETO
## 1.VISÃO NARRATIVA INTELIGENTE
**Como as vendas estão distribuídas entre segmentos, categorias e fabricantes?**

Nesta primeira visão, o objetivo é apresentar uma perspectiva geral do desempenho comercial. 
Foram exploradas informações relacionadas aos segmentos de mercado, categorias de produtos e fabricantes, utilizando o indicador de valor total de vendas.

Entre as análises apresentadas estão:
- Distribuição do valor vendido por segmento.
- Comparação das vendas entre categorias de produtos.
- Desempenho dos fabricantes em relação ao valor total vendido.
- Identificação dos maiores e menores resultados por meio de narrativa inteligente.

Essa visão permite compreender como o faturamento está distribuído entre diferentes dimensões comerciais e identificar quais grupos apresentam maior participações nos resultados.

## 2.VISÃO FAIXAS DE VENDAS POR CATEGORIA E PONTOS DE VENDA
**Como as categorias de produtos se comportam nos diferentes pontos de venda?**

Nesta etapa, a análise explora a relação entre as categorias de produtos e as lojas, considerando o valor total das vendas.
Foi utilizado o gráfico de faixas (Ribbon Chart), que permite comparar a posição das categorias entre diferentes pontos de venda.

Entre as informações exploradas estão:
- Valor total de vendas por categoria.
- Comparação das categorias entre as lojas.
- Posição relativa das categorias em cada ponto de venda.
- Variações na participação das categorias entre as lojas.

Essa perspectiva ajuda a observar como o desempenho das categorias se diferencia de acordo com o ponto de venda, permitindo identificar mudanças de posição e diferenças na distribuição das vendas.

## 3.VISÃO PRINCIPAIS INFLUENCIADORES DE VENDAS
**Quais características aparecem relacionadas ao valor das vendas?**

Nesta visão, a análise utiliza o recurso Principais Influenciadores (Key Influencers) do Power BI para investigar quais variáveis estão relacionadas ao comportamento do indicador de vendas.

Foram consideradas duas dimensões explicativas:
- Segmento.
- Categoria.
O indicador analisado foi o total venda.

O recurso permite explorar como diferentes valores dessas variáveis aparecem associados a variações no valor das vendas.
Essa perspectiva amplia a análise tradicional de gráficos e permite investigar relações entre diferentes características comerciais e o resultado das vendas.

## 4.VISÃO PERFORMANCE DOS VENDEDORES POR REGIÃO
**Como as vendas estão distribuídas geograficamente entre os vendedores?**

Na última visão, a análise amplia o olhar para a distribuição regional do desempenho comercial.
Foi utilizado o Azure Maps, recurso de visualização geográfica do Power BI, para representar as vendas considerando as informações de estado e vendedor. 

Entre as informações exploradas estão:
- Distribuição geográfica das vendas por estado.
- Identificação dos vendedores relacionados a cada região.
- Representação do volume de vendas por meio de marcadores no mapa.
- Comparação visual do desempenho comercial entre as localidades.
Também foi aplicado um filtro para destacar registros com valor total de vendas superior a R$ 30.000.

Essa visão permite observar a distribuição geográfica dos resultados e explorar as diferenças de desempenho entre as regiões e os vendedores.

# FERRAMENTAS E RECURSOS UTILIZADOS

- **Power BI:** criação dos dashboards e relatórios interativos.
- **Azure Maps:** vizualização geográfica da distribuição das vendas por estado e vendedor.
- **Key Influencers (Principais Influenciadores):** exploração de fatores relacionados ao valor das vendas.
- **Ribbon Chart (Gráfico de Faixas):** comparação da posição das categorias entre diferentes pontos de venda.
- **Gráfico de rosca:** análise da distribuição das vendas por segmento.
- **Gráfico de funil:** comparação do valor vendido entre categorias.
- **Gráfico de colunas agrupadas:** comparação do desempenho dos fabricantes.
- **Narrativa inteligente:** apresentação automática de informações e comparações relevantes. 
- **Indicadores e métricas:** utilização da soma do valor das vendas para análise do desempenho comercial.
- **Navegação entre páginas:** organização das diferentes visões do relatório. 

# O QUE APRENDI COM ESTE PROJETO?
Este projeto foi uma oportunidade de aprofundar meus conhecimentos em Power BI e explorar recursos de análise comercial e visualização de dados.

Durante a construção dos relatório, pude praticar:
- Organização de informações comerciais em diferentes visões de negócio.
- Criação de análises a partir de indicadores de vendas.
- Comparação de resultados entre segmentos, categorias, fabricantes e lojas.
- Utilização de gráficos para representar diferentes perspectivas comerciais.
- Aplicação de recursos de análise de influenciadores.
- Exploração de vizualizações geográficas com Azure Maps.
- Utilização de narrativas inteligentes para facilitar a interpretação dos dados.
- Construção de relatórios interativos com diferentes perspecttivas de análise.

Mais do que desenvolver visualizações, o projeto contribuiu para aprimorar meu raciocínio analítico e compreender como os dados comerciais podem ser organizados para apoiar a interpretação dos resultados e a tomada de decisões. 
