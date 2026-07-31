# syntax=docker/dockerfile:1
#
# Multi-stage build: uv resolves/installs dependencies in a builder stage,
# then only the resulting virtualenv + app code ship in the final image —
# keeps the runtime image smaller and avoids shipping uv itself.
#
# NOTE: written without a docker daemon available to actually build/test
# it in this environment — verified for syntax/structure by review only.
# Run `docker build -t hackathon-backend .` on the lab laptop early
# (Monday's tool-familiarization window) to confirm it actually builds
# before relying on it during the match.

FROM python:3.12-slim AS builder

# UV_NATIVE_TLS: same corporate-SSL reasoning as run.sh — must be set
# before uv touches the network, so it's baked into the image build here
# rather than relying on it being set in the container's runtime env.
ENV UV_NATIVE_TLS=1 \
    UV_LINK_MODE=copy

RUN pip install --no-cache-dir uv

WORKDIR /app
COPY pyproject.toml ./
# If you have a committed uv.lock, copy it too for reproducible installs:
# COPY uv.lock ./

RUN uv sync --no-dev --no-install-project

COPY app ./app
RUN uv sync --no-dev


FROM python:3.12-slim AS runtime

# Playwright MCP (if enabled) launches its own browser via npx/Node — that
# process runs as a SIBLING to this container's Python process only if
# Node is also installed in this image. This base image does NOT include
# Node. If you enable the Playwright MCP server, either:
#   (a) run node/npx on the host and point the MCP config at it, or
#   (b) switch FROM python:3.12-slim to a base image with both Python and
#       Node (e.g. build FROM node:20-slim and apt-install python3 instead),
#       or add a Node install step here.
# Not pre-solved here since it depends on which MCP servers you actually
# enable — see domain.yaml's mcp_servers section.

WORKDIR /app
COPY --from=builder /app/.venv /app/.venv
COPY --from=builder /app/app /app/app
COPY .env.example /app/.env.example

ENV PATH="/app/.venv/bin:$PATH" \
    PYTHONUNBUFFERED=1 \
    UV_NATIVE_TLS=1

EXPOSE 8000

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
