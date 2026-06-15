# Aula 2 — Conceitos Base de PLN com spaCy

## Objetivo da aula

Explorar os conceitos fundamentais de PLN utilizando o **spaCy**: tokenização, lematização, classes gramaticais (POS tagging), stopwords, dependência sintática, reconhecimento de entidades (NER), embeddings e segmentação de sentenças.

## Conteúdo do repositório

| Arquivo | Descrição |
|---------|-----------|
| `Exemplo1.ipynb` | Instalação e configuração inicial do spaCy |
| `exemplo2.ipynb` | Exemplos complementares de análise textual |
| `exemplo3.ipynb` | Pipeline completo: tokens, lemas, POS, NER e similaridade |
| `Exercicios/exerciciosGabrielDefende (1).ipynb` | Exercícios práticos sobre tokens, lematização e análise sintática |

## O que foi aprendido

- Funcionamento do pipeline de análise do spaCy
- **Tokenização** e distinção entre tokens e palavras
- **Lematização** para normalizar flexões verbais e nominais
- **POS tagging** (classes gramaticais: substantivo, verbo, etc.)
- Identificação e remoção de **stopwords**
- **Dependência sintática** entre palavras da frase
- **NER** (Named Entity Recognition) para extrair pessoas, locais e organizações
- **Word embeddings** e similaridade semântica entre palavras
- Segmentação de texto em sentenças

## Dependências

```bash
pip install spacy
python -m spacy download pt_core_news_sm
```

## Como executar

1. Abra os notebooks na ordem sugerida: `Exemplo1.ipynb` → `exemplo3.ipynb` → exercícios.
2. Execute todas as células sequencialmente.
3. Certifique-se de que o modelo `pt_core_news_sm` está instalado antes de carregar o spaCy.
