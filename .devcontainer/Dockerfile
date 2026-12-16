# Multi-platform DevContainer for Claude Code and OpenAI Codex
FROM mcr.microsoft.com/devcontainers/base@sha256:23fa69fed758b7927c60061317d73baf7d66b9fca5c344e80bce3a940b229af0

USER root

# Prevent interactive prompts during package installation
ENV DEBIAN_FRONTEND=noninteractive

# 1. Install base utilities and firewall dependencies
RUN apt-get update && apt-get install -y --no-install-recommends \
    iptables \
    iproute2 \
    squid \
    dnsutils \
    curl \
    wget \
    jq \
    git \
    ca-certificates \
    gnupg \
    python3 \
    python3-pip \
    python3-venv \
    build-essential \
    && rm -rf /var/lib/apt/lists/*

# 2. Install Node.js LTS (Node 20.x) for Claude Code, OpenAI Codex and OpenCode
RUN mkdir -p /etc/apt/keyrings \
    && curl -fsSL https://deb.nodesource.com/gpgkey/nodesource-repo.gpg.key | gpg --dearmor -o /etc/apt/keyrings/nodesource.gpg \
    && echo "deb [signed-by=/etc/apt/keyrings/nodesource.gpg] https://deb.nodesource.com/node_20.x nodistro main" | tee /etc/apt/sources.list.d/nodesource.list \
    && apt-get update \
    && apt-get install -y --no-install-recommends nodejs \
    && rm -rf /var/lib/apt/lists/*

# 3. Install Claude Code, OpenAI Codex CLI and OpenCode globally
RUN npm install -g @anthropic-ai/claude-code @openai/codex @opencode/cli

# 4. Copy and lock down Claude Code reference configuration (/etc/claude-code/)
RUN mkdir -p /etc/claude-code
COPY managed-settings.json /etc/claude-code/managed-settings.json
RUN chown -R root:root /etc/claude-code \
    && chmod 0755 /etc/claude-code \
    && chmod 0444 /etc/claude-code/managed-settings.json

# 5. Copy and lock down OpenAI Codex reference configuration (/etc/codex/)
#    requirements.toml definiert die Profile und schränkt sie zugleich ein;
#    das frühere managed_config.toml wird nicht mehr benötigt.
RUN mkdir -p /etc/codex
COPY requirements.toml /etc/codex/requirements.toml
RUN chown -R root:root /etc/codex \
    && chmod 0755 /etc/codex \
    && chmod 0444 /etc/codex/requirements.toml

# 6. Copy and lock down OpenCode reference configuration (/etc/opencode/)
#    opencode.jsonc setzt die Provider-Allowlist und harte Verbote als
#    Policies. Der Systemkonfigurations-Ordner hat die höchste Stufe:
#    Nutzer- und Projektkonfiguration können sie nicht aufheben.
RUN mkdir -p /etc/opencode
COPY opencode.jsonc /etc/opencode/opencode.jsonc
RUN chown -R root:root /etc/opencode \
    && chmod 0755 /etc/opencode \
    && chmod 0444 /etc/opencode/opencode.jsonc

# 7. Copy and lock down the egress proxy configuration.
#    The allowlist filters by hostname, so it also covers connections made to a
#    raw IP address. An address-based firewall cannot do that.
COPY squid.conf /etc/squid/squid.conf
COPY allowlist.txt /etc/squid/allowlist.txt
RUN chown root:root /etc/squid/squid.conf /etc/squid/allowlist.txt \
    && chmod 0444 /etc/squid/squid.conf /etc/squid/allowlist.txt

# 8. Copy and configure the egress startup script and the entrypoint that
#    runs it before any lifecycle command gets a chance to reach the network.
COPY init-egress.sh /usr/local/bin/init-egress.sh
COPY entrypoint.sh /usr/local/bin/entrypoint.sh
RUN chown root:root /usr/local/bin/init-egress.sh /usr/local/bin/entrypoint.sh \
    && chmod 0755 /usr/local/bin/init-egress.sh /usr/local/bin/entrypoint.sh

# 9. Restrict sudo permissions for vscode user (only egress initialization allowed)
RUN rm -f /etc/sudoers.d/vscode \
    && echo "vscode ALL=(root) NOPASSWD: /usr/local/bin/init-egress.sh" > /etc/sudoers.d/010-egress \
    && chmod 0440 /etc/sudoers.d/010-egress

# 10. Route every client through the proxy. The firewall blocks anything else,
#    so a tool that ignores these variables simply has no network.
ENV HTTP_PROXY=http://127.0.0.1:3128 \
    HTTPS_PROXY=http://127.0.0.1:3128 \
    http_proxy=http://127.0.0.1:3128 \
    https_proxy=http://127.0.0.1:3128 \
    NO_PROXY=localhost,127.0.0.1 \
    no_proxy=localhost,127.0.0.1

# 11. Hier ergänzt jedes Projekt seine eigene Toolchain, z. B. uv mit einer
#     festen Python-Version, ein JDK, bun oder Node. Neue Paketquellen gehören
#     zusätzlich als Namen in allowlist.txt.

# Set unprivileged user.
# Hinweis: /workspace wird zur Laufzeit überdeckt (bind mount). Damit vscode
# dort schreiben kann, muss die Host-UID des Projektordners auf die UID von
# vscode abgebildet werden. Das ist bei rootful Docker und Docker Desktop der
# Fall, bei rootless Docker nicht (siehe README, Abschnitt "Rootless Docker").
USER vscode
WORKDIR /workspace

ENTRYPOINT ["/usr/local/bin/entrypoint.sh"]
CMD ["sleep", "infinity"]
