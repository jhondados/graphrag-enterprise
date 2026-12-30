# GraphRAG Study

A sketch of the "global search" idea in GraphRAG: split a graph into communities, ask the model about each one and combine the partial answers.

> **Status:** study project. It does not come from client work, and it has no production results.

**[GraphRAG: answers that connect documents](https://jhondados.github.io/portfolio/demos/graphrag-enterprise/)**

The demo runs in the browser. It is a separate implementation in the portfolio repository, with its own method and limits.

## What is in the repository

- `graphrag/pipeline.py`: community detection with the Leiden algorithm, one question per community and a final synthesis.

## Known limits

- The code is incomplete. It does not extract entities or load documents, so the graph starts empty.
- It opens a Neo4j connection but does not read from or write to it.
- The model receives the community identifiers, not summaries of their content.
- There is no local search.
- It does not use the Microsoft GraphRAG library. The idea comes from that approach.
- Answer quality was not measured or compared with vector search.
- The Neo4j user and password are placeholders in the code. Move them to environment variables before use.
- The code names a Gemini 1.5 model. Check which models are available before you run it.
- There are no automated tests.

## Next steps

- [ ] Load documents and extract entities and relations.
- [ ] Write a summary for each community.
- [ ] Read the credentials from environment variables.
- [ ] Compare the answers with vector search on the same questions.

## License

[MIT](LICENSE)

---

Jhon Martinez · [LinkedIn](https://www.linkedin.com/in/jhon-e-martinez/) · [Portfolio](https://jhondados.github.io/portfolio/)
