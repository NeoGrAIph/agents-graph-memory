FROM python:3.12-slim@sha256:d348349087e79cfc52b4a3eda389c62ff9cee8f71f01cafb9e0f4e3e7eb70c14
WORKDIR /app
ENV UV_NO_CACHE=1 UV_SYSTEM_PYTHON=1 PYTHONUNBUFFERED=1 OMP_NUM_THREADS=1
RUN pip install --no-cache-dir uv==0.11.15
COPY pyproject.toml uv.lock ./
# Keep the release lock, replacing the CUDA runtime with the same CPU build.
RUN uv export --frozen --extra cli --extra mcp --extra openai --extra extraction --extra instructor \
      --no-dev --no-emit-project --no-hashes --no-annotate > /tmp/locked && \
    grep -Ev '^(cuda-|nvidia-|torch==|triton==)' /tmp/locked > /tmp/cpu && \
    uv pip install -r /tmp/cpu \
      'https://download-r2.pytorch.org/whl/cpu/torch-2.14.1%2Bcpu-cp312-cp312-manylinux_2_28_x86_64.whl#sha256=5a6363570c753812540a05eb82380e329469cbe668643e88111414c12627711f' && \
    uv pip install --no-deps https://github.com/explosion/spacy-models/releases/download/en_core_web_sm-3.8.0/en_core_web_sm-3.8.0-py3-none-any.whl
ENV NAM_EXTRACTION__GLINER_MODEL=/opt/gliner HF_HUB_DISABLE_XET=1
RUN python -c "from huggingface_hub import snapshot_download; snapshot_download('fastino/gliner2.5-base-v1', revision='07d99c0ba5d15cb3b24e0a236fa99bdd4ef87a5c', local_dir='/opt/gliner', allow_patterns=['*.json','*.safetensors','README.md'])"
COPY README-pypi.md LICENSE* ./
COPY src/ src/
RUN uv pip install --no-deps . && uv pip check
ENV HOME=/tmp HF_HUB_OFFLINE=1 FASTMCP_STREAMABLE_HTTP_PATH=/mcp/
USER 10001:10001
EXPOSE 8000
ENTRYPOINT ["neo4j-agent-memory","mcp","serve","--transport","http","--host","0.0.0.0","--port","8000","--backend","bolt","--profile","extended","--llm","openai/gpt-4o-mini","--embedding","openai/text-embedding-3-small"]
