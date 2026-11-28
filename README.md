# GeoMap — Processamento e Segmentação de Imagens Aéreas

## Sobre o projeto

O **GeoMap** é um projeto acadêmico voltado ao processamento digital e à segmentação semântica de imagens aéreas obtidas por drones, utilizando técnicas de Inteligência Artificial, Visão Computacional e Ciência de Dados.

A proposta busca auxiliar profissionais, especialmente da área de engenharia, na interpretação visual de terrenos por meio da identificação automatizada de elementos presentes nas imagens, contribuindo para tornar esse processo mais ágil e organizado.

O projeto foi desenvolvido de forma incremental, passando pelas etapas de planejamento, seleção e preparação de dados, implementação de modelos de Inteligência Artificial e avaliação experimental dos resultados.

## Integrantes da equipe

- Gustavo Barros Martins
- Hugo Alexandre Carvalho Coelho Coutinho
- Jeferson Machado dos Santos
- Maicon de Sousa Pontes

## Descrição do problema

A análise de imagens aéreas obtidas por drones pode exigir tempo e conhecimento técnico, principalmente quando envolve a identificação de diferentes elementos presentes em uma determinada área.

A identificação manual de características como vegetação, vias e construções pode demandar bastante tempo e estar sujeita a erros de interpretação.

Diante desse cenário, o GeoMap propõe a utilização de Inteligência Artificial e processamento digital de imagens para automatizar parte dessa análise, utilizando a segmentação semântica para identificar e delimitar elementos presentes nas imagens aéreas.

## Objetivo do projeto

Desenvolver uma solução computacional capaz de processar imagens aéreas obtidas por drones e utilizar modelos de Inteligência Artificial para identificar diferentes elementos presentes nas cenas.

A implementação atual concentra-se na segmentação semântica de três classes: construção, vegetação e via. Essa etapa estabelece uma base tecnológica para futuras funcionalidades relacionadas à interpretação territorial e à análise de terrenos.

## Conjunto de dados utilizado

### Semantic Drone Dataset

O projeto utiliza como uma de suas fontes o **Semantic Drone Dataset**, conjunto de imagens aéreas obtidas por drones e acompanhado de informações de segmentação semântica.

O conjunto foi desenvolvido pela **Graz University of Technology (TU Graz)** e disponibilizado para pesquisas relacionadas à compreensão semântica de imagens aéreas.

### Fontes originais

- [Página oficial do Semantic Drone Dataset — TU Graz](https://ivc.tugraz.at/research-project/semantic-drone-dataset/)
- [Semantic Drone Dataset — Kaggle](https://www.kaggle.com/datasets/awsaf49/semantic-drone-dataset)

O Kaggle é utilizado como plataforma de acesso ao conjunto de dados, enquanto a TU Graz é a instituição responsável pela publicação original.

## Preparação e tratamento dos dados

Durante a etapa de preparação, foram processadas **400 imagens** do conjunto de dados.

As imagens originais apresentavam resolução de **6000 × 4000 pixels** e foram redimensionadas para **1280 × 853 pixels**, mantendo aproximadamente a proporção original.

O tratamento foi realizado utilizando Python e a biblioteca Pillow, por meio do script:

```text
src/preprocessing.py
```

O processamento utilizou o método de interpolação Lanczos, com o objetivo de adequar as imagens às necessidades computacionais dos experimentos.

| Característica | Resultado |
|---|---:|
| Imagens processadas | 400 |
| Resolução original | 6000 × 4000 |
| Resolução final | 1280 × 853 |
| Armazenamento original | 3.892,20 MB |
| Armazenamento final | 148,04 MB |
| Redução de armazenamento | 96,20% |

As informações complementares sobre os dados e seu tratamento estão disponíveis em `data/README.md`.

### Acesso ao dataset tratado

O conjunto de 400 imagens processadas para os experimentos acadêmicos do GeoMap está disponibilizado no Google Drive:

[GeoMap — Dataset Tratado](https://drive.google.com/file/d/1kHErjA4FRB0QiFomNd9Aqv_ErCu9eEb2/view?usp=drive_link)

**Observação sobre o acesso:** o arquivo corresponde a uma versão redimensionada das imagens do conjunto original. Seu acesso e eventual compartilhamento devem respeitar as condições de utilização estabelecidas pela instituição responsável pelo dataset original, especialmente as restrições relativas à redistribuição de versões modificadas.

## Implementação da Inteligência Artificial

Após a preparação dos dados, o projeto avançou para a implementação experimental de modelos de segmentação semântica.

Foi utilizada a arquitetura **YOLO11-seg**, voltada à identificação e delimitação de regiões presentes nas imagens.

O modelo foi configurado para trabalhar com três classes:

| Classe | Elemento identificado |
|---|---|
| Construção | Estruturas e edificações |
| Vegetação | Áreas com cobertura vegetal |
| Via | Vias e superfícies destinadas à circulação |

O desenvolvimento incluiu organização de imagens, preparação de anotações, treinamento e avaliação experimental.

A implementação técnica do treinamento está documentada em um repositório complementar, separado do repositório principal do GeoMap.

## Avaliação experimental — P3

Na etapa do P3, foi realizada uma avaliação do modelo utilizando um conjunto próprio de imagens aéreas, organizado em três divisões:

| Conjunto | Quantidade de imagens |
|---|---:|
| Treinamento | 253 |
| Validação | 70 |
| Teste | 42 |
| **Total** | **365** |

A avaliação considerou métricas de segmentação semântica, incluindo Intersection over Union (IoU) e Dice Score.

### Resultados no conjunto de teste

| Classe | IoU | Dice |
|---|---:|---:|
| Construção | 84,12% | 91,38% |
| Vegetação | 69,67% | 82,12% |
| Via | 71,37% | 83,29% |
| **Média (mIoU / mDice)** | **75,05%** | **85,60%** |

### Comparação com a abordagem de referência

Na comparação experimental realizada sobre o mesmo conjunto de teste, foram obtidos os seguintes resultados:

| Métrica | Referência | Modelo GeoMap |
|---|---:|---:|
| mIoU | 47,63% | 75,05% |
| mDice | 64,31% | 85,60% |

O modelo apresentou ganhos de aproximadamente **27,42 pontos percentuais em mIoU** e **21,29 pontos percentuais em mDice** em relação à abordagem de referência.

Os resultados indicam uma melhoria no desempenho de segmentação dentro das condições do experimento realizado.

É importante destacar que as 42 imagens de teste pertencem a uma única localização/sessão de captura. Portanto, esses resultados não permitem afirmar generalização para diferentes regiões, voos ou condições de aquisição.

## Histórico de experimentos anteriores

Em uma etapa anterior do projeto, foi realizada uma avaliação experimental em **29 de outubro de 2026**, utilizando dez imagens próprias obtidas por drone.

Naquele experimento, foram obtidos os seguintes resultados:

| Métrica | Resultado |
|---|---:|
| Mean Intersection over Union (mIoU) | 51,77% |
| Mean Dice Coefficient (mDice) | 67,59% |

Esses valores pertencem a uma avaliação anterior e são mantidos como registro da evolução experimental do GeoMap. Eles não devem ser confundidos com os resultados mais recentes do P3, pois correspondem a experimentos distintos.

## Resultados experimentais

Os registros visuais e os arquivos produzidos durante os experimentos estão organizados no diretório `results/`.

A organização contempla:

- `results/training/`: gráficos e registros relacionados ao treinamento.
- `results/evaluation/`: arquivos utilizados na avaliação do modelo, incluindo matriz de confusão.
- `results/predictions/`: exemplos de previsões de segmentação.
- `results/visual_examples/`: espaço destinado à organização de exemplos individuais, com imagens originais, máscaras de referência e predições correspondentes.

### Acesso aos resultados completos

Os arquivos complementares gerados durante os experimentos de treinamento, validação e avaliação estão disponíveis no Google Drive.

O material inclui gráficos de desempenho, matrizes de confusão, exemplos de segmentação, registros de treinamento e pesos do modelo.

**[Acessar os resultados completos do GeoMap no Google Drive](https://drive.google.com/drive/folders/1bqtUBERqsJDIe5OdpgSU1-4TTFzAjzmy?usp=sharing)**

Os arquivos estão disponibilizados como material complementar à documentação do projeto.

## Tecnologias e ferramentas utilizadas

| Tecnologia | Aplicação |
|---|---|
| Python | Desenvolvimento e processamento dos dados |
| YOLO11-seg | Modelo de segmentação semântica |
| PyTorch | Execução e treinamento do modelo |
| Ultralytics | Utilização e configuração do modelo |
| Pillow | Redimensionamento e tratamento de imagens |
| OpenCV | Manipulação e processamento de imagens |
| NumPy | Operações e análise numérica |
| CVAT | Revisão e correção de anotações |
| SAM | Apoio à geração de anotações |
| Git e GitHub | Controle de versão e armazenamento do projeto |

## Organização dos repositórios

O desenvolvimento do GeoMap está organizado em dois repositórios complementares.

### Repositório principal — GeoMap

[HugoAlexandreCarvalho/Geo_Map](https://github.com/HugoAlexandreCarvalho/Geo_Map)

Concentra a documentação geral do projeto, os materiais acadêmicos, a descrição do conjunto de dados, os registros de processamento e os resultados experimentais.

### Repositório técnico — Treino de modelo

[ggstv-dl/Treino-de-modelo-](https://github.com/ggstv-dl/Treino-de-modelo-)

Concentra a implementação técnica relacionada ao treinamento e à avaliação do modelo, incluindo scripts, configurações, organização dos dados e artefatos experimentais.

A separação permite manter a documentação acadêmica e os materiais técnicos organizados, evitando a duplicação desnecessária de arquivos.

## Estrutura do projeto

```text
GeoMap/
│
├── .vscode/
│
├── data/
│   └── README.md
│
├── docs/
│   ├── TED 01 BIGDATA.pdf
│   ├── TED 02 BIGDATA.pdf
│   ├── TED IA-1.pdf
│   ├── _TED 03 BIGDATA.pdf
│   ├── TED 04 BIGDATA.pdf
│   └── declaracao_de_uso_de_IA_TED_03_BIG_DATA_assinado.pdf
│
├── presentation/
│
├── results/
│   ├── evaluation/
│   │   └── confusion_matrix_normalized.png
│   │
│   ├── predictions/
│   │   └── val_batch0_pred.jpg
│   │
│   ├── training/
│   │   └── results.png
│   │
│   └── visual_examples/
│
├── src/
│   ├── analysis.py
│   ├── main.py
│   └── preprocessing.py
│
├── .gitignore
└── README.md
```

A estrutura poderá ser ampliada conforme a evolução da documentação e a incorporação de novos materiais acadêmicos e resultados.

## Documentação acadêmica

Os documentos produzidos durante o desenvolvimento acadêmico do projeto estão organizados na pasta `docs/`.

- **TED 01 — Big Data:** planejamento inicial, definição do problema e proposta de solução.
- **TED 02 — Big Data:** pesquisa, seleção e caracterização do conjunto de dados.
- **TED IA-1:** documentação acadêmica relacionada à disciplina de Inteligência Artificial.
- **TED 03 — Big Data:** desenvolvimento experimental do modelo e análise dos resultados.
- **TED 04 — Big Data:** consolidação da evolução do projeto, aprofundamento das análises, avaliação dos resultados e documentação das etapas desenvolvidas.

Os documentos representam o histórico de desenvolvimento acadêmico do GeoMap e permitem acompanhar sua evolução desde a proposta inicial até as etapas mais recentes.

## Limitações e trabalhos futuros

A implementação atual concentra-se na identificação de três classes: construção, vegetação e via.

Embora a proposta inicial contemple outras possibilidades de interpretação territorial, categorias adicionais ainda não fazem parte da configuração experimental documentada.

Entre as principais limitações e possibilidades de evolução estão:

- Ampliação da quantidade de classes identificadas.
- Melhoria da precisão da segmentação, especialmente nas classes vegetação e via.
- Realização de avaliações em diferentes localidades e condições de captura.
- Ampliação e revisão das anotações utilizadas no treinamento.
- Desenvolvimento de estudos com usuários para avaliar a utilidade prática da solução.
- Exploração de integrações com ferramentas geoespaciais e recursos de análise territorial.
- Desenvolvimento de funcionalidades adicionais para auxiliar na interpretação de terrenos.

Os percentuais de pixels apresentados pelo modelo representam resultados de segmentação e não medidas geográficas reais em metros quadrados. Portanto, a solução não substitui levantamentos topográficos ou validações técnicas especializadas.

## Considerações finais

O GeoMap evoluiu desde a definição inicial do problema e a preparação dos dados até a implementação e avaliação experimental de um modelo de segmentação semântica.

Os resultados obtidos demonstram a viabilidade inicial da utilização de Inteligência Artificial no processamento de imagens aéreas, estabelecendo uma base tecnológica para novos experimentos e aprimoramentos.

O projeto permanece em evolução, com possibilidades de ampliação das classes, melhoria do desempenho, validação em novas localidades e desenvolvimento de funcionalidades voltadas à interpretação territorial.

## Autoria

Projeto acadêmico desenvolvido por:

- Gustavo Barros Martins
- Hugo Alexandre Carvalho Coelho Coutinho
- Jeferson Machado dos Santos
- Maicon de Sousa Pontes