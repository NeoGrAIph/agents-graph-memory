# Agent Memory MCP for Synestra

Build from the repository root on Linux amd64 with BuildKit using
`docker build -f docker/mcp/Dockerfile -t memory:local .`.
The image runs the upstream Bolt extended profile on port 8000 at /mcp/.
It includes CPU PyTorch, spaCy en_core_web_sm and GLiNER2.5 Base.
The GLiNER model card is bundled at /opt/gliner/README.md.
GPT-6 Luna handles LLM extraction and observer summaries. The OpenAI adapter
uses reasoning-model parameters for Luna. Embeddings use text-embedding-3-small.
For LLM-only extraction set NAM_EXTRACTION__EXTRACTOR_TYPE=llm.

Supply NEO4J_URI, NEO4J_USER, NEO4J_PASSWORD, NEO4J_DATABASE and OPENAI_API_KEY
at runtime. Restrict HTTP access to a trusted authenticated gateway.
Messages may be sent to OpenAI. Startup initializes the Neo4j schema.
Test only against an isolated database before publishing.

Keep main at the approved upstream Python tag. Merge the next reviewed
python-v* tag into fork, check the torch CPU URL and hash against uv.lock,
and retest extraction, tools, resources and prompts. Push to fork or run
Publish Agent Memory MCP on fork. The workflow publishes a versioned GHCR
image. Verify pull access and pin its digest separately in GitOps.
