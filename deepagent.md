[research_agent](https://github.com/langchain-ai/deepagents/blob/master/examples/research/research_agent.py)

[LangChain DeepAgents × Local LLM](https://zenn.dev/retrieva_tech/articles/5a1d7123baaa61)

```
 Terminal1: OpenAI互換APIをローカルで公開
$ export OLLAMA_HOST=127.0.0.1:11434
$ ollama serve

 Terminal2: モデルの取得
$ export OLLAMA_HOST=127.0.0.1:11434
$ ollama pull gpt-oss:20b

$ curl http://127.0.0.1:11435/v1/models
{"object":"list","data":[{"id":"gpt-oss:20b","object":"model","created":1762493511,"owned_by":"library"},{"id":"hf.co/lmstudio-community/gpt-oss-20b-GGUF:latest","object":"model","created":1762322897,"owned_by":"lmstudio-community"}]}

```

[MOVO Community Edition](https://github.com/himovo/movo)
MOVO brings DSH Agents from development experiments into enterprise production. It combines the DSH Runtime, Skills, Tools and MCP ecosystem with a deployable user workspace, tri-engine enterprise knowledge, identity and access control, administration, governance and file delivery.

<img width="585" height="331" alt="Screenshot 2026-12-20 at 12 57 59 PM" src="https://github.com/user-attachments/assets/21785a5c-4cb0-4c9a-b753-b48d5a39a3d3" />
