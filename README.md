# Monitoramento El Niño - RN

Painel interativo que cruza o risco do El Niño 2026/27 com a situação hídrica dos 167 municípios do Rio Grande do Norte: decreto de emergência por seca, alerta de colapso da Caern, reservatórios monitorados pela ANA e pontos d'água cadastrados no SIAGAS (Serviço Geológico do Brasil).

**Painel:** abra o `index.html` ou o link do GitHub Pages deste repositório.

Situação de referência: 1º de dezembro de 2026.

## Principais números

| Indicador | Valor | Fonte |
|---|---|---|
| Municípios em emergência por seca | 123 de 167 | Decreto estadual nº 35.925, vigente desde 28/09/2026, por 180 dias |
| Municípios em risco de colapso no abastecimento | 9 (Seridó, mais de 63 mil pessoas) | Caern |
| Municípios com zona rural na Operação Carro-Pipa | 77 | Governo do RN |
| Território em seca | 86% | Monitor de Secas/ANA |
| Volume dos reservatórios | 43,17% da capacidade; 16 de 69 açudes abaixo de 10% e 4 abaixo de 1% | Igarn, 30/11/2026 |
| População rural | 595 mil pessoas | IBGE, Censo 2022 |
| Cisternas entregues | 57,6 mil até 2017 | MDS/Programa Cisternas |
| Escolas públicas rurais em funcionamento | 885 | INEP, 2022 |
| Mananciais super ou hipereutróficos | 32 de 57 pontos com coleta | Igarn, 2025 (classe recalculada) |
| Pontos d'água cadastrados | 12.383 | SIAGAS/SGB, consulta de 01/12/2026 |
| Poços tubulares | 11.100, sendo 4.189 em operação | SIAGAS/SGB |
| Municípios ligados a um sistema adutor integrado | 80 (Monsenhor Expedito 30, Alto Oeste 26, Projeto Seridó 24) | Caern, MIDR |
| Municípios do alerta Caern na etapa do Projeto Seridó ainda sem obra | 7 de 9 | MIDR/Brasil 61 |

## Abas

- **Panorama por região** (na aba Painel): indicadores somados por mesorregião, microrregião, região intermediária ou imediata.

- **Painel:** mapa, números-chave, infraestrutura, reservatórios, qualidade da água, SIAGAS e tabela dos 167 municípios.
- **Relatório por município:** escolha um município (ou clique nele no mapa e depois em "Ver relatório completo") para ver numa página emergência e risco, população, água subterrânea, reservatórios, abastecimento rural (com a lista de escolas públicas rurais), qualidade da água e a comparação com a média do RN. Dá para imprimir ou salvar em PDF e copiar um resumo em texto. Cada relatório tem link próprio: `#r-<código IBGE>`, por exemplo `#r-2403103` para Currais Novos.

## Camadas do mapa

O botão **Limpar mapa** deixa só os limites municipais e desliga todas as sobreposições; **Restaurar camadas** volta ao estado anterior. A camada "Mapa limpo" também pode ser escolhida na lista.


**Municípios (fundo):**
- Risco El Niño: alerta Caern, emergência pelo decreto ou fora do decreto.
- Todos os pontos d'água do SIAGAS por 100 km².
- Poços tubulares em operação por 100 km².
- Sistemas adutores: Monsenhor Expedito, Alto Oeste e Projeto Seridó, este separado por etapa (1ª etapa em obra, etapa seguinte sem obra, etapa não detalhada).
- Cisternas por 1.000 moradores rurais (MDS até 2017 ÷ Censo 2022).
- População rural (%).
- Vulnerabilidade combinada: município em emergência com menos de 15 pontos d'água por 100 km², ou no alerta da Caern. É um critério de triagem desta análise, não uma classificação oficial.

- Divisões regionais (IBGE): municípios coloridos por mesorregião, microrregião, região intermediária ou região imediata.

**Sobreposições:**
- Limites e nomes da divisão regional escolhida, sobre qualquer camada.
- Adutoras e canais com o traçado real do Atlas Águas (ANA, 2021): 16 adutoras em operação e 12 planejadas no RN, mais o canal do Ramal do Apodi. O Eixo Norte pelo rio Piranhas-Açu segue esquemático.
- Escolas públicas rurais em funcionamento (INEP 2022).
- 69 reservatórios do Igarn (30/11/2026), com cor pelo volume (%) e tamanho pela capacidade; posição pelas coordenadas do SNIRH quando disponíveis.
- Subcamadas do SIAGAS: poços tubulares (total e em operação), escavados, fontes e nascentes, poços de monitoramento e pontos sem tipo informado.

## Infraestrutura hídrica

O arquivo `dados/infraestrutura_hidrica.csv` traz a situação de cada estrutura, com data e fonte.

| Estrutura | Situação | Dados principais |
|---|---|---|
| Eixo Norte do PISF pelo rio Piranhas-Açu | Em operação desde 14/08/2025 | Entra por Jardim de Piranhas e segue até Oiticica e Armando Ribeiro Gonçalves |
| Barragem de Oiticica | Inaugurada em mar/2025 | 742,6 hm³ no projeto; 294 mil pessoas em 22 municípios |
| Projeto Seridó | Em obra; conclusão prevista para o fim de 2026 | 24 municípios e ~300 mil pessoas; adutora de 112 km |
| Ramal do Apodi | Água no Alto Oeste desde 03/07/2026; obra final prevista para fev/2027 | 115 km; 750 mil pessoas em 54 municípios, 32 deles no RN |
| Adutora do Alto Oeste | Em operação | 367 km, capta em Santa Cruz do Apodi, 26 municípios |
| Adutora Monsenhor Expedito | Em operação | Capta na Lagoa do Bonfim, 30 municípios |
| Adutora do Agreste Potiguar | Em implantação; conclusão prevista para meados de 2028 | 170 km |
| Programa Água Doce / Cisternas | Em operação / em execução | 153 dessalinizadores; 2.300 cisternas entregues desde 2023 |

O traçado das linhas no mapa é esquemático: liga as sedes municipais por onde a água passa e não representa o eixo real dos canais e tubulações.

## Os pontos d'água do SIAGAS

O SIAGAS registra cada local de captação de água subterrânea como um "ponto d'água". O campo *natureza do ponto* diz que tipo de obra é, e o campo *situação* diz se ela funciona.

| Natureza | RN | Descrição técnica |
|---|---|---|
| Poço tubular | 11.100 | Furo aberto por sonda (rotativa ou percussora), com 4 a 8 polegadas de diâmetro, revestido com PVC ou aço, filtros na camada que dá água e bomba submersa. No cristalino (Seridó, Alto Oeste, Agreste), a água vem de fraturas da rocha: poços de 40 a 80 m, vazão baixa e água frequentemente salobra. Na Bacia Potiguar (aquíferos Jandaíra e Açu), os poços chegam a centenas de metros e têm vazão alta. |
| Escavado: amazonas, cacimba, ponteira | 65 | Captam o lençol raso, em geral em aluvião de rio. Recarregam rápido com chuva, mas secam primeiro na estiagem. Estão muito subcadastrados. |
| Fonte natural e nascente | 16 | Pontos em que a água subterrânea aflora sem obra de captação. |
| Poço de monitoramento | 543 | Servem para medir nível e qualidade da água (rede RIMAS e piezômetros); não abastecem. |
| Sem tipo informado | 659 | Registros com o campo de natureza vazio. |

"Em operação" corresponde às situações **EQUIPADO** e **BOMBEANDO**. A distribuição completa da situação dos tubulares está em `dados/siagas_situacao_tubulares_rn.csv`.

## Dados

- `dados/municipios.csv`: os 167 municípios, com código IBGE, decreto, alerta Caern, área e contagens do SIAGAS por tipo.
- `dados/reservatorios.csv`: os 69 reservatórios do Igarn, com capacidade, volume em 30/11/2026, volume no fim de 2015 (SNIRH) e coordenadas.
- `dados/qualidade_agua_igarn.csv`: IQA e IET de 64 pontos de coleta, com as classes originais e as recalculadas.
- `dados/siagas_situacao_tubulares_rn.csv`: os poços tubulares do RN por situação.

### Dicionário de colunas: `dados/municipios.csv`

| Coluna | Significado | Unidade |
|---|---|---|
| `cod_ibge` | Código IBGE do município, com 7 dígitos | código |
| `municipio` | Nome oficial do IBGE | texto |
| `mesorregiao`, `microrregiao` | Divisão regional clássica do IBGE (1989): 4 mesorregiões e 19 microrregiões | texto |
| `regiao_intermediaria`, `regiao_imediata` | Divisão regional atual do IBGE (2017): 3 regiões intermediárias e 11 imediatas | texto |
| `decreto_emergencia_35925` | 1 se o município está no Decreto estadual 35.925/2026 (emergência por seca); 0 se não está | 0/1 |
| `alerta_caern` | 1 se está entre os 9 municípios do Seridó com risco de colapso no abastecimento apontado pela Caern; 0 se não está | 0/1 |
| `area_km2` | Área calculada a partir do limite do IBGE simplificado; pode diferir 1 a 2% da área oficial | km² |
| `pontos_agua_siagas` | Total de registros do SIAGAS no município, de todos os tipos e situações | registros |
| `tubulares` | Registros com natureza POÇO TUBULAR, em qualquer situação | poços |
| `tubulares_em_operacao` | Tubulares com situação EQUIPADO ou BOMBEANDO (é um piso, porque muitos registros não informam a situação) | poços |
| `escavados` | Soma de POÇO AMAZONAS, POÇO ESCAVADO (CACIMBA/CISTERNA) e POÇO PONTEIRA | poços |
| `fontes_nascentes` | Soma de FONTE NATURAL e NASCENTE | pontos |
| `monitoramento` | POÇO DE MONITORAMENTO (rede RIMAS e piezômetros); esses poços não abastecem | poços |
| `sem_tipo` | Registros com a natureza do ponto vazia | registros |
| `pontos_por_100km2` | pontos_agua_siagas ÷ area_km2 × 100 | por 100 km² |
| `em_operacao_por_100km2` | tubulares_em_operacao ÷ area_km2 × 100 | por 100 km² |
| `pop_total_2022`, `pop_rural_2022`, `pct_rural` | População total e rural no Censo 2022 | pessoas / % |
| `cisternas_ate_2017` | Cisternas entregues pelo Programa Cisternas até 2017, todos os tipos | cisternas |
| `cisternas_por_mil_rurais` | cisternas_ate_2017 ÷ pop_rural_2022 × 1.000 | por mil moradores rurais |
| `escolas_publicas_rurais_funcionando` | Escolas municipais, estaduais e federais na zona rural e em funcionamento (INEP 2022) | escolas |
| `semiarido` | 1 se o município aparece como semiárido no arquivo de cisternas do MDS | 0/1 |
| `sistema_adutor` | Sistema integrado que atende ou vai atender o município, segundo as fontes; vazio quando as fontes não o ligam a nenhum dos três sistemas mapeados | texto |

A coluna `% em operação` do painel é calculada como tubulares_em_operacao ÷ tubulares × 100.

## Dados da pasta "PA - El Nino"

Os dados novos vieram de quatro arquivos .rar (Adutoras_2021_2024, Censo_Escolas_2022, Cisternas_2018 e Reservatorios_RN):

- **Atlas Águas 2021 (ANA):** adutoras e canais do PISF. O status (Operando ou Planejado) é o de 2021; parte das adutoras planejadas, como as do Projeto Seridó, está hoje em obra.
- **Catálogo de Escolas (INEP, 2022):** 2.997 escolas com coordenadas, das quais 885 são públicas, rurais e em funcionamento.
- **Programa Cisternas (MDS):** total acumulado por município até 2017. As entregas posteriores (cerca de 2.300 entre 2023 e fev/2026) não estão no arquivo.
- **Censo 2022 (IBGE):** população urbana e rural por município.
- **Igarn:** volume de 69 reservatórios em 30/11/2026 e qualidade da água (IQA e IET) em 64 pontos. No arquivo original, as colunas de classe não batem com os valores, por isso o painel recalcula as classes com as faixas da CETESB (IQA) e de Lamparelli (IET).
- **SNIRH/ANA:** posição de 54 reservatórios e volume no início e no fim de 2015. Os valores -100 e 9999 do arquivo foram tratados como sem dado.

## Limites

- O SIAGAS não cobre todos os poços perfurados. A contagem indica a infraestrutura cadastrada, não a vazão nem a qualidade da água.
- A situação "em operação" é um piso: em 4.131 tubulares a situação não foi informada, e as vistorias têm datas diferentes.
- Os reservatórios aparecem na sede do município, em posição aproximada.
- Os limites municipais (IBGE, via geodata-br) foram simplificados para o mapa, com tolerância de cerca de 400 m.
- A lista nominal dos municípios da Operação Carro-Pipa não foi publicada nas fontes consultadas.

## Fontes

- Decreto estadual nº 35.925/2026; lista de municípios publicada pelo Agora RN em 27/09/2026.
- Painel El Niño 2026-2027 (Inmet, Cemaden, ANA, SGB, Sedec) e projeções CPC/NOAA de 12/11/2026.
- ANA: boletim dos reservatórios do PISF de 09/11/2026 e Monitor de Secas.
- SIAGAS/Serviço Geológico do Brasil, consultas de 01/12/2026.
- MARÉ – Monitor de Antecipação e Resposta ao El Niño (monitorelnino.com.br).

---
Dados reunidos em 01/12/2026.
