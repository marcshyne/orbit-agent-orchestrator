FROM node:24-bookworm
# Claude Code CLI. Sign in once as the container user or set CLAUDE_CODE_OAUTH_TOKEN in .env.
# Pin a version with --build-arg CLAUDE_CODE_VERSION=x.y.z; rebuild the image to update.
ARG CLAUDE_CODE_VERSION=stable
RUN npm install -g --no-fund --no-audit @anthropic-ai/claude-code@${CLAUDE_CODE_VERSION} && npm cache clean --force
WORKDIR /opt/orbit
COPY package.json ./
COPY src/ ./src/
COPY runner/ ./runner/
COPY scripts/ ./scripts/
COPY docs/SOUL.default*.md ./docs/
RUN chmod -R a+rX /opt/orbit && mkdir data tmp && chown node:node data tmp
USER node
ENV HOME=/home/node PATH=/home/node/.local/bin:$PATH DISABLE_AUTOUPDATER=1
CMD ["node", "src/bot/bot.mjs"]
