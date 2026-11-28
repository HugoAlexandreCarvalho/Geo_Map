# GeoMap — Segmentação Semântica de Imagens Aéreas

## Sobre o projeto

O **GeoMap** é um projeto acadêmico desenvolvido na área de Big Data e Ciência de Dados, com foco no processamento e na análise de imagens aéreas por meio de técnicas de Visão Computacional e Inteligência Artificial.

O objetivo é identificar e segmentar automaticamente elementos presentes em imagens aéreas, utilizando um modelo de aprendizado profundo capaz de reconhecer três classes:

- **Construção:** edificações e estruturas construídas.
- **Vegetação:** áreas com cobertura vegetal.
- **Via:** ruas, estradas e demais superfícies destinadas à circulação.

O projeto busca demonstrar como técnicas de segmentação semântica podem auxiliar na interpretação visual de imagens aéreas, oferecendo informações quantitativas sobre a distribuição dos elementos identificados.

## Objetivos

- Desenvolver um fluxo de processamento de imagens aéreas.
- Preparar e organizar conjuntos de dados para treinamento e avaliação.
- Aplicar técnicas de segmentação semântica.
- Treinar e avaliar modelos de aprendizado profundo.
- Comparar os resultados obtidos com uma abordagem de referência.
- Apresentar os resultados de maneira visual e quantitativa.

## Tecnologias utilizadas

- Python
- YOLO11-seg
- PyTorch
- Ultralytics
- OpenCV
- NumPy
- Pillow
- CVAT
- SAM (Segment Anything Model)

## Organização dos repositórios

O desenvolvimento do GeoMap está organizado em dois repositórios complementares:

### 1. Repositório principal — GeoMap

[HugoAlexandreCarvalho/Geo_Map](https://github.com/HugoAlexandreCarvalho/Geo_Map)

Reúne a documentação geral do projeto, os materiais acadêmicos, os registros do processamento dos dados e os resultados utilizados na apresentação e análise do trabalho.

### 2. Repositório técnico — Treino de modelo

[ggstv-dl/Treino-de-modelo-](https://github.com/ggstv-dl/Treino-de-modelo-)

Reúne a implementação técnica relacionada ao treinamento e à avaliação do modelo, incluindo organização dos dados, configurações, scripts e demais artefatos experimentais.

Os dois repositórios possuem funções complementares. Os arquivos de treinamento permanecem no repositório técnico, evitando duplicação desnecessária no repositório principal.

## Base de dados

O projeto utiliza como uma de suas fontes o **Semantic Drone Dataset**, disponibilizado pela Universidade de Tecnologia de Graz (TU Graz).

- Instituição de origem: TU Graz.
- Plataforma de acesso: Kaggle.
- Quantidade utilizada na etapa de preparação: 400 imagens.
- Resolução original: 6000 × 4000 pixels.
- Resolução após o processamento: 1280 × 853 pixels.
- Formato de saída: JPEG.

### Fontes

- [Semantic Drone Dataset — TU Graz](https://ivc.tugraz.at/research-project/semantic-drone-dataset/)
- [Semantic Drone Dataset — Kaggle](https://www.kaggle.com/datasets/awsaf49/semantic-drone-dataset/data)

### Dataset tratado

O conjunto de 400 imagens processadas para os experimentos acadêmicos do GeoMap está disponibilizado no Google Drive:

[GeoMap — Dataset Tratado](https://drive.google.com/file/d/1kHErjA4FRB0QiFomNd9Aqv_ErCu9eEb2/view?usp=drive_link)

**Observação sobre o acesso:** o arquivo disponibilizado corresponde a uma versão redimensionada das imagens do conjunto original. Seu acesso e eventual compartilhamento devem respeitar as condições de utilização estabelecidas pela instituição responsável pelo dataset original, especialmente as restrições relativas à redistribuição de versões modificadas.

## Preparação dos dados

As imagens passaram por um processo de redimensionamento utilizando a biblioteca Pillow, com o método de interpolação Lanczos.

O processamento teve como finalidade reduzir o tamanho dos arquivos e facilitar o armazenamento e a utilização dos dados nos experimentos.

| Característica | Valor |
|---|---:|
| Imagens processadas | 400 |
| Resolução original | 6000 × 4000 |
| Resolução final | 1280 × 853 |
| Armazenamento original | 3.892,20 MB |
| Armazenamento final | 148,04 MB |
| Redução de armazenamento | 96,20% |

## Treinamento e avaliação

A etapa de treinamento e avaliação do modelo está documentada no repositório técnico.

O modelo utilizado nos experimentos do P3 foi baseado em **YOLO11-seg**, com foco na segmentação das classes construção, vegetação e via.

A avaliação considerou métricas de segmentação semântica, incluindo:

- Intersection over Union (IoU).
- Dice Score.
- Média das métricas entre as classes (mIoU e mDice).

### Resultados do P3

Na avaliação realizada sobre o conjunto de teste, foram obtidos os seguintes resultados:

| Classe | IoU | Dice |
|---|---:|---:|
| Construção | 84,12% | 91,38% |
| Vegetação | 69,67% | 82,12% |
| Via | 71,37% | 83,29% |
| **Média** | **75,05%** | **85,60%** |

Os resultados representam o desempenho do modelo no conjunto de teste utilizado no experimento. Eles não devem ser interpretados como uma garantia de desempenho em qualquer localização ou condição de captura.

### Comparação com a abordagem de referência

Na comparação experimental realizada sobre o mesmo conjunto de teste:

| Métrica | Referência | Modelo GeoMap |
|---|---:|---:|
| mIoU | 47,63% | 75,05% |
| mDice | 64,31% | 85,60% |

O modelo apresentou ganhos de aproximadamente 27,42 pontos percentuais em mIoU e 21,29 pontos percentuais em mDice.

## Resultados visuais

Os resultados visuais do projeto são organizados no diretório `results/`, contemplando registros de treinamento, avaliação e predições.

Exemplos individuais de segmentação poderão ser adicionados em `results/visual_examples/`, contendo a imagem original, a máscara de referência e a predição correspondente do modelo.

## Estrutura do repositório

```text
Geo_Map/
├── data/
│   └── README.md
├── docs/
│   ├── TED 01 BIGDATA.pdf
│   ├── TED 02 BIGDATA.pdf
│   ├── TED 03 BIGDATA.pdf
│   └── declaracao_de_uso_de_IA_TED_03_BIG_DATA_assinado.pdf
├── presentation/
├── results/
│   ├── evaluation/
│   ├── predictions/
│   ├── training/
│   └── visual_examples/
├── src/
│   ├── analysis.py
│   ├── main.py
│   └── preprocessing.py
├── .gitignore
└── README.md
```

A estrutura poderá ser ampliada conforme a documentação e os resultados finais forem incorporados ao projeto.

## Limitações

- O modelo trabalha com três classes principais: construção, vegetação e via.
- Os resultados dependem da qualidade das imagens e das anotações utilizadas.
- O conjunto de teste utilizado representa uma localização/sessão específica, não sendo suficiente para afirmar generalização para diferentes regiões e condições de captura.
- Os percentuais apresentados representam proporções de pixels classificados, não medidas geográficas reais em metros quadrados.
- O sistema deve ser considerado uma ferramenta de apoio à interpretação visual, não um substituto para levantamentos topográficos ou validações técnicas especializadas.

## Trabalhos futuros

- Ampliar a diversidade geográfica dos dados.
- Realizar avaliações em novas localidades e condições de captura.
- Melhorar a qualidade e a revisão das anotações.
- Investigar melhorias na segmentação de vegetação e vias.
- Ampliar a quantidade de classes identificadas.
- Explorar integrações com ferramentas geoespaciais.
- Desenvolver e validar novas funcionalidades para utilização do modelo.

## Documentação acadêmica

Os documentos e registros acadêmicos do projeto estão disponíveis no diretório `docs/`.

## Autoria

Projeto desenvolvido para fins acadêmicos na área de Big Data e Ciência de Dados.