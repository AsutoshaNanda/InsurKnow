# Final summary: InsurKnow

This file explains the whole project in plain English: what it does, how it works, what I tried, and what the results are. The facts come from the notebook and the README in this repo.

## 1. Summary

- **What it does:** A chat assistant that answers questions about "Insurellm", a sample insurance company. It knows the company's employees and products.
- **Method:** Retrieval-augmented generation (RAG). RAG means: find the right company documents first, then give them to the language model with the question.
- **Model:** OpenAI `gpt-4.1-nano`.
- **App:** A Gradio chat page with conversation history.

## 2. Final algorithm and model

- **Retrieval (simple keyword match):** The code removes punctuation from the question and splits it into words. If a word is the name of a document (an employee's last name or a product name), the code adds that document to the prompt.
- **Generation:** `gpt-4.1-nano` answers with the system prompt, the found documents, and the chat history.
- **No vectors yet:** This version does not use embeddings or a vector database.

## 3. Inputs and outputs

| | What it is |
|---|---|
| **Input** | A user question and the earlier chat messages. |
| **Knowledge** | Text files in `knowledge-base/employees/` and `knowledge-base/products/`. |
| **Output** | A short answer. If the model does not know, it says so. |

## 4. Libraries and frameworks

- Python, OpenAI Python SDK, python-dotenv (API key from a `.env` file)
- Gradio (`ChatInterface`), glob and pathlib (file loading)

## 5. Pipeline

1. Read every employee and product file into a dictionary. The key is the last word of the file name, in lower case.
2. For each question, find the dictionary keys that appear as words in the question.
3. Build the messages: the system prompt, the found documents (or "no extra context"), the chat history, and the question.
4. Call `gpt-4.1-nano` and show the answer.

## 6. What I tried

| What I tried | Result | What it taught me |
|---|---|---|
| Keyword lookup by file name | Works when the user types an exact name | Simple and cheap, but it misses other wordings. |
| A system prompt that says "If you do not know, say so" | The model answers briefly | A clear rule in the prompt cuts made-up answers. |
| Embedding search with a vector database | Not tried in this repo | This is the next step. |

## 7. Problems and fixes

| Problem | Fix |
|---|---|
| Punctuation stopped a name match ("Lancaster?"). | Keep only letters and spaces before the match. |
| Names in different case. | Change all keys and words to lower case. |
| A question with no name gets no documents. | Not fixed. Embedding search would fix it. |
| The `knowledge-base` folder is not in this repo. | Not fixed. Add sample files or a download step. |

## 8. My own contribution

All commits in this repo are mine. The Insurellm sample data comes from outside this repo. Its source is not recorded in the repo.

## 9. Impact and results

| Result | Value | Source |
|---|---|---|
| Answer accuracy | Not measured | - |
| Users | Not recorded in the repo | - |

## 10. Lessons learned

- Start RAG with the simplest retrieval, then improve it.
- Keyword match fails on synonyms and spelling errors. Embeddings handle meaning.
- Tell the model what to do when it does not know.
- Keep the knowledge files with the code, or the project does not run.
