# =============================================================================
# Comerzio-Sentry: Audit Workspace Image
# =============================================================================
# Minimal image with security audit tools pre-installed.
# The AI agent executes commands inside this container via `docker exec`.
# =============================================================================

FROM ubuntu:24.04

LABEL maintainer="comerzio-sentry"
LABEL description="Security audit workspace for Comerzio-Sentry pipeline"

# Avoid interactive prompts during package installation
ENV DEBIAN_FRONTEND=noninteractive

# --- System packages + security tools ---
RUN apt-get update && apt-get install -y --no-install-recommends \
    # Core utilities
    curl \
    wget \
    git \
    jq \
    ca-certificates \
    gnupg \
    unzip \
    # Network analysis
    nmap \
    dnsutils \
    netcat-openbsd \
    # TLS/crypto inspection
    openssl \
    # Security scanners
    nikto \
    # Python 3 (for scripting and sqlmap)
    python3 \
    python3-pip \
    python3-venv \
    # Build essentials (occasionally needed by npm packages)
    build-essential \
    && rm -rf /var/lib/apt/lists/*

# --- Node.js 22.x (LTS) ---
RUN curl -fsSL https://deb.nodesource.com/setup_22.x | bash - \
    && apt-get install -y --no-install-recommends nodejs \
    && rm -rf /var/lib/apt/lists/*

# --- GitHub CLI (gh) ---
RUN curl -fsSL https://cli.github.com/packages/githubcli-archive-keyring.gpg \
      | dd of=/usr/share/keyrings/githubcli-archive-keyring.gpg \
    && echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" \
      > /etc/apt/sources.list.d/github-cli.list \
    && apt-get update \
    && apt-get install -y --no-install-recommends gh \
    && rm -rf /var/lib/apt/lists/*

# --- sqlmap (latest from git — agents construct their own payloads but ---
# ---         sqlmap provides a reference implementation)               ---
RUN git clone --depth 1 https://github.com/sqlmapproject/sqlmap.git /opt/sqlmap \
    && ln -s /opt/sqlmap/sqlmap.py /usr/local/bin/sqlmap

# --- Create working directories ---
RUN mkdir -p /workspace /target /deliverables

WORKDIR /workspace

# Default: keep container alive for exec access
CMD ["sleep", "infinity"]
