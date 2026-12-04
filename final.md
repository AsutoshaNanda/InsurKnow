# Final summary: InsurKnow

This file explains the whole project in plain English: what it does, how it works, what I tried, and what the results are. The facts come from the notebook and the README in this repo.

## 1. Summary

- **What it does:** A chat assistant that answers questions about "Insurellm", a sample insurance company. It knows the company's employees and products.
- **Method:** A simple form of retrieval-augmented generation (RAG): find the right company documents first, then give them to the language model with the question.
- **Model:** OpenAI `gpt-4.1-nano`.
- **App:** A Gradio chat page with conversation history.

## Words used in this file

| Word | Meaning |
|---|---|
| **RAG** | Retrieval-augmented generation. The app finds useful documents and adds them to the prompt, so the model answers from real facts. |
| **Retrieval** | The step that finds the documents. |
| **Knowledge base** | The folder of company text files (employees and products). |
| **System prompt** | Fixed instructions that tell the model how to behave. |
| **Embedding search** | A search by meaning, not by exact words. Not used in this version. |

## 2. Final algorithm and model

- **Retrieval (keyword match):** The code removes punctuation from the question and splits it into words. If a word is the name of a document (an employee's last name or a product name), the code adds that document to the prompt.
- **Generation:** `gpt-4.1-nano` answers with the system prompt, the found documents, and the chat history.

## 3. Inputs and outputs

| | What it is |
|---|---|
| **Input** | A user question and the earlier chat messages. |
| **Knowledge** | Text files in `knowledge-base/employees/` and `knowledge-base/products/`. |
| **Output** | A short answer. If the model does not know, it says so. |

**1 example (the retrieval step, with real keys from the notebook).** The question "Who is Lancaster?" becomes the words `who`, `is`, `lancaster`. Only `lancaster` is a key in the knowledge base, so the app adds the Lancaster employee file to the prompt. The model then answers from that file. The question "Who runs sales?" has no name, so the app adds "There is no additional context". The model then has no company facts, so it should say that it does not know.

## 4. Libraries and frameworks

- Python, OpenAI Python SDK, python-dotenv (API key from a `.env` file)
- Gradio (`ChatInterface`), glob and pathlib (file loading)

## 5. Pipeline

1. Read every employee and product file into a dictionary. The key is the last word of the file name, in lower case.
2. For each question, find the dictionary keys that appear as words in the question.
3. Build the messages: the system prompt, the found documents (or "no extra context"), the chat history, and the question.
4. Call `gpt-4.1-nano` and show the answer.

## 6. How I checked the app

- **Loading check:** The notebook prints the loaded keys and 1 document (`knowledge['lancaster']`) to confirm that the files load.
- **Known weak point:** A question with no exact name gets no documents (see the example in section 3).
- **Not measured:** Answer accuracy. There is no list of test questions with true answers.
- **No tests** in the repo.

## 7. What I tried

| What I tried | What it is | Result | What I learned |
|---|---|---|---|
| Keyword lookup by file name | Match question words with document names | Works when the user types an exact name | Simple and cheap, but it misses other wordings. |
| "If you do not know, say so" | A rule in the system prompt | The model answers briefly | A clear rule in the prompt cuts made-up answers. |

## 8. Problems and fixes

| Problem | Fix |
|---|---|
| Punctuation stopped a name match ("Lancaster?"). | Keep only letters and spaces before the match. |
| Names in different case. | Change all keys and words to lower case. |
| A question with no name gets no documents. | Not fixed. Embedding search would fix it. |
| The `knowledge-base` folder is not in this repo. | Not fixed. Add sample files or a download step. |

## 9. How to repeat the result

| Item | What the repo has |
|---|---|
| Model | `gpt-4.1-nano`, with the default temperature. Answers can change between runs. |
| Library versions | Not fixed. There is no `requirements.txt` file. |
| Data | The knowledge-base files are not in the repo. |
| Tests | No tests. |
| How to run | Put `OPENAI_API_KEY` in a `.env` file, add the knowledge-base folder, and run [InsurKnow.ipynb](InsurKnow.ipynb). |

## 10. Impact and results

No measured results. This is a learning project about the first step of RAG.

## 11. Lessons learned

- Start RAG with the simplest retrieval, then improve it.
- Keyword match fails on synonyms and spelling errors. Embeddings handle meaning.
- Tell the model what to do when it does not know.
- Make a small set of test questions with true answers before I change the retrieval.
