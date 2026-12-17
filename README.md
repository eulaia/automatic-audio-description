# Geração Automática de Audiodescrições de Imagens e Vídeos: Uma Análise Comparativa de Grandes Modelos de Linguagem Multimodais

*Automatic Generation of Audio Descriptions for Images and Videos: A Comparative Analysis of Multimodal Large Language Models*

![Python](https://img.shields.io/badge/Python-3.12%20%7C%203.13-3776AB?logo=python&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google-Colab-F9AB00?logo=googlecolab&logoColor=white)
![Research](https://img.shields.io/badge/Pesquisa-TCC-555555)

## Sobre a pesquisa

Este repositório reúne os códigos, os prompts e os resultados das métricas de avaliação textual utilizados no Trabalho de Conclusão de Curso (TCC) de Ciência da Computação do Instituto Federal de Educação, Ciência e Tecnologia do Ceará (IFCE), Campus Tianguá.

O trabalho teve como objetivo comparar o desempenho de seis grandes modelos de linguagem multimodais (MLLMs) na geração automática de audiodescrições (ADs) de imagens e vídeos em português, considerando a similaridade lexical e semântica entre as descrições geradas e as referências elaboradas por humanos.

## Modelos avaliados

| Modelo | Tipo | Acesso |
| --- | --- | --- |
| GPT-4o | Proprietário | API OpenAI |
| Gemini 3.1 Flash-Lite | Proprietário | API Google |
| LLaVA-1.5-7B | Pesos abertos | Hugging Face |
| Qwen2-VL-2B-Instruct | Pesos abertos | Hugging Face |
| Qwen2.5-VL-3B-Instruct | Pesos abertos | Hugging Face |
| Qwen2.5-VL-7B-Instruct | Pesos abertos | Hugging Face |

## Dados utilizados

- **Imagens:** três fotografias de Lesley Leslie-Spinks do espetáculo *Sonetos de Shakespeare*, dirigido por Robert Wilson e encenado pelo Berliner Ensemble em 2009.
- **Vídeos:** *Cão Guia* (1999) e *A História da Tecnologia na Educação*.

Os conteúdos visuais e as referências humanas devem ser obtidos respeitando suas respectivas condições de uso e direitos autorais. A disponibilização pública desses materiais não implica autorização para redistribuição.

## Metodologia

Foi utilizada a abordagem *zero-shot*, na qual os modelos receberam instruções textuais sem exemplos prévios de audiodescrição ou treinamento adicional.

Nos experimentos com imagens, cada fotografia foi apresentada individualmente aos seis modelos. Nos experimentos com vídeos, foi extraído um quadro a cada dois segundos, com até 12 quadros por segmento (até 24 segundos). No LLaVA-1.5-7B, os quadros foram apresentados em uma montagem única.

Foram geradas 18 descrições de fotografias e 318 descrições de segmentos de vídeos. A avaliação dos vídeos considerou os 32 segmentos que possuíam referências humanas.

## Métricas de avaliação

| Métrica | Imagens | Vídeos |
| --- | --- | --- |
| BLEU | BLEU-1, BLEU-2 e BLEU-4 | BLEU-4 |
| METEOR | METEOR | METEOR |
| ROUGE | ROUGE-1, ROUGE-2 e ROUGE-L (F1) | ROUGE-L (F1) |
| CIDEr-D | CIDEr-D | CIDEr-D |
| BERTScore | F1 | F1 |

As métricas foram utilizadas para comparar as descrições geradas automaticamente com as referências humanas. Os resultados não constituem, isoladamente, uma avaliação da fidelidade visual ou da qualidade da acessibilidade.

## Principais resultados

- **Fotografias:** o GPT-4o apresentou os maiores valores em seis das nove métricas, incluindo METEOR (0,1252).
- **Cão Guia:** o GPT-4o obteve o maior METEOR (0,1808), enquanto o Qwen2.5-VL-7B-Instruct apresentou o maior BERTScore F1 (0,6779).
- **A História da Tecnologia na Educação:** o Qwen2.5-VL-7B-Instruct obteve os maiores valores nas cinco métricas, incluindo METEOR (0,2809) e BERTScore F1 (0,7079).

Nenhum modelo apresentou os maiores valores em todas as métricas para todos os conteúdos avaliados. Os resultados fornecem evidências preliminares de que os modelos multimodais podem apoiar a produção de audiodescrições em português, desde que as descrições passem por revisão e validação humanas.

## Estrutura do repositório

```text
automatic-audio-description/
├── images/                        # Notebooks de geração para imagens
├── videos/                        # Notebooks de geração para vídeos
│   ├── cao_guia/
│   └── historia_tecnologia_educacao/
├── evaluation/                    # Notebooks de avaliação textual
│   ├── images/
│   └── videos/
├── prompts/
│   ├── prompt_images.txt
│   └── prompt_videos.txt
├── results/
│   ├── images/
│   │   ├── original/
│   │   └── recalculated/
│   └── videos/
│       ├── original/
│       └── recalculated/
├── .gitignore
└── README.md
```

## Ambiente de desenvolvimento

Os experimentos foram realizados no Google Colab, utilizando Python 3.12 e 3.13 em diferentes etapas da pesquisa. Para os modelos com pesos abertos, foi utilizada uma GPU NVIDIA Tesla T4 (16 GB).

Entre as principais bibliotecas utilizadas estão PyTorch, Transformers, Accelerate, bitsandbytes, openai, google-genai, NLTK e pycocoevalcap.

## Execução dos experimentos

1. Abra o notebook correspondente ao modelo e ao tipo de conteúdo visual no Google Colab.
2. Configure o ambiente e instale as dependências indicadas no notebook.
3. Disponibilize os arquivos de entrada no Google Drive e ajuste os caminhos conforme necessário.
4. Para os modelos acessados por API, configure as credenciais no recurso Segredos do Google Colab, conforme indicado no notebook. O acesso pode estar sujeito a custos e limites de uso.
5. Para os modelos com pesos abertos, configure um ambiente com GPU compatível.
6. Execute as células na ordem apresentada.
7. Para a avaliação textual, utilize os notebooks da pasta [`evaluation/`](evaluation/) com as descrições geradas e as respectivas referências humanas.

Os arquivos da pasta [`results/`](results/) registram os resultados originais e recalculados dos experimentos. As configurações e dependências específicas devem ser consultadas nos notebooks e nos registros de execução.

## Limitações

A pesquisa utilizou uma quantidade reduzida de conteúdos visuais e de referências humanas. A extração de quadros pode ocasionar perda de informações sobre ações de curta duração, e o processamento independente dos segmentos não considera o contexto completo dos vídeos nem suas informações sonoras.

A avaliação restringiu-se à similaridade textual, sem testes com pessoas com deficiência visual, avaliação da adequação temporal da narração ou síntese de voz. As diferenças entre os procedimentos de cálculo das métricas também limitam a comparação direta entre imagens e vídeos.

## Autoria

- **Autora:** Maria Euláia dos Santos Araújo
- **Orientador:** Adonias Caetano de Oliveira
- **Coorientadora:** Anna Karolina Alves do Nascimento
- **Instituição:** IFCE — Campus Tianguá
- **Curso:** Ciência da Computação
- **Ano:** 2026

## Como citar

Referência sugerida para o trabalho (ajustar conforme a versão acadêmica definitiva):

> ARAÚJO, Maria Euláia dos Santos. Geração automática de audiodescrições de imagens e vídeos: uma análise comparativa de grandes modelos de linguagem multimodais. Trabalho de Conclusão de Curso (Ciência da Computação) — Instituto Federal de Educação, Ciência e Tecnologia do Ceará, Campus Tianguá, 2026.
