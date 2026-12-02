# Vector Databases com Hugging Face

Atividade da Semana #10: busca semântica com embeddings do Hugging Face e banco vetorial FAISS.

## Conteúdo
- `vector_databases_huggingface.ipynb`: código (compara busca por palavra-chave x busca vetorial)
- `apresentacao_vector_databases.pdf`: 3 slides (problema, solução, execução)

## Como executar
Abra o notebook no Google Colab (ou Jupyter) e execute as células em ordem. A primeira célula instala `sentence-transformers` e `faiss-cpu`.

## Tecnologias
- Modelo: `sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2` (Hugging Face)
- Banco vetorial: FAISS (`IndexFlatIP`)
