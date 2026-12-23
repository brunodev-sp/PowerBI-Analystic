# PowerBI-Analystic

Estudos de Power BI feitos em desafios da DIO, durante minha transição para sistemas/dados/dev júnior. São relatórios e modelos de estudo com dados de exemplo — não são dashboards de empresa nem projeto em produção.

## Tecnologias
- Power BI Desktop (arquivos `.pbix`)
- Excel (base de exemplo `financial-sample.xlsx`)
- Modelagem dimensional (esquema estrela) nos desafios 04 e 04.2

## Estrutura do repositório
| Pasta | Conteúdo |
|---|---|
| `Desafio 02/` | `Relatorio Criativo.pbix` e `financial-sample.xlsx` (sem imagem do relatório) |
| `Desafio 03/` | `desafio03.pbix`, `financial-sample.xlsx` e imagens em `IMG/` |
| `Desafio Analisando dados de um Dashboard de Vendas no Power BI/` | PDF de análise de um dashboard de vendas |
| `desafio 04/` | `desafio04-dio.pbix` e imagem do modelo dimensional |
| `Desafio04.2/` | `desafio04.2-dio.pbix` e imagem do modelo dimensional |
| `desafio 05/` | `desafio05-dio.pbix` (sem imagem) |
| `desafio 06/` | `desafio06-dio.pbix` (sem imagem) |

## Desafio 03 — relatório e modelo
![Relatório do Desafio 03](Desafio%2003/IMG/Relatorio.PNG)

O que a imagem mostra:
- Distribuição de funcionários por sexo (gráfico de rosca "Contagem de Ssn por Sex").
- Soma de salário (`Salary`) por funcionário, com total, e filtro por nome (`full name`).
- Visões de gerente por departamento ("Manager by department") e de dependentes ("Number of Dependents"), permitindo cruzar equipe, gestão e dependentes no mesmo relatório.

![Modelo de dados do Desafio 03](Desafio%2003/IMG/Dados.PNG)

Modelo relacional (base de exemplo `azure_company`) com tabelas como `employee`, `department`, `project`, `dependent`, `works_on` e `dept_locations`, ligadas por chaves como `Dno`/`Dnumber`, `Super_ssn`/`Ssn` e `Essn`/`Ssn`.

## Desafio 04 — modelo dimensional (professores)
![Modelo dimensional do desafio 04](desafio%2004/desafio04-dio-img.png)

Esquema estrela com fato `fato_professor` (chaves `idProfessor`, `idCurso`, `idDepartamento`, `idData` e a métrica `valor`) e dimensões `dim_departamento`, `dim_data`, `dim_curso` e `dim_professor`. O desenho separa métrica de contexto, o que facilita filtrar o valor por curso, departamento, professor e data.

## Desafio 04.2 — modelo dimensional (vendas)
![Modelo dimensional do Desafio04.2](Desafio04.2/Captura%20de%20tela%202024-07-04%20144736.png)

Esquema estrela com fato `F_Vendas` (`ID_Produto`, `Unidades_Vendidas`, `Preco_de_Venda`, `Preco_Manufatura`, `Desconto`, `Vendas_Brutas`, `Vendas`, `COGS`, `Lucro`, `Data`) e dimensões `D_Produtos`, `D_Produtos_Detalhes`, `D_Descontos` e `D_Calendario` (com hierarquia de datas). A tabela `Financials`, da base de exemplo, aparece ao lado como origem dos dados.

## Dicionário de dados — `financial-sample.xlsx`
Campos visíveis no modelo do Desafio04.2 (tabela `Financials`):

| Campo | Significado |
|---|---|
| `Segment` | Segmento da venda |
| `Country` | País |
| `Product` | Produto |
| `Discount Band` | Faixa de desconto |
| `Units Sold` | Unidades vendidas |
| `Manufacturing Price` | Preço de manufatura |
| `Sale Price` | Preço de venda |
| `Gross Sales` | Vendas brutas |
| `Discounts` | Descontos |
| `Sales` | Vendas líquidas |
| `COGS` | Custo dos produtos vendidos |
| `Profit` | Lucro |
| `Date` / `Month Number` / `Month Name` / `Year` | Data da venda e suas partes |

## Medidas e agregações
Não há medidas DAX documentadas em arquivos de texto neste repositório. As agregações visíveis nas imagens são as implícitas dos visuais, como "Soma de Salary" e "Contagem de Ssn" no Desafio 03. Documentar as medidas DAX de cada `.pbix` é um próximo passo.

## Como abrir
1. Instale o Power BI Desktop.
2. Baixe o `.pbix` da pasta do desafio desejado.
3. Abra o arquivo no Power BI Desktop para ver relatório, modelo e dados.

## Status e próximos passos
Repositório de estudo (DIO), com dados de exemplo. Próximos passos: adicionar prints dos desafios 02, 05 e 06, documentar medidas DAX e registrar insights numéricos conferidos dentro de cada relatório.
