# pukno-workspace: the general-purpose image Work's container sessions start
# from (#122 step 4). Built by PUKNO on first container use, tagged by this
# file's SHA-256 (any change = a new image); nothing is built per task.
#
# Runs as uid 1000 with a read-only root filesystem: everything installed at
# run time goes into the session's /workspace (`.venv`, `node_modules`).
# Base pinned by digest (Docker Hub python:3.12-slim-trixie, 10 Dec 2026):
# Debian 13 (current stable). Tools whose version matters more than Debian
# stable keeps up with (Node.js) come from upstream, pinned by checksum.
FROM python:3.12-slim-trixie@sha256:5b5fe805d367f8f5a359ded6ab2652b7f9a206453ee6ee789c0045ba6ec15016

ENV DEBIAN_FRONTEND=noninteractive \
    PIP_NO_CACHE_DIR=1 \
    PIP_DISABLE_PIP_VERSION_CHECK=1 \
    PYTHONDONTWRITEBYTECODE=1 \
    MPLCONFIGDIR=/tmp/matplotlib \
    TESSDATA_PREFIX=/usr/share/tesseract-ocr/5/tessdata \
    PATH=/workspace/bin:$PATH \
    CHROME_BIN=/usr/bin/chromium \
    PUPPETEER_EXECUTABLE_PATH=/usr/bin/chromium \
    PUPPETEER_SKIP_DOWNLOAD=1 \
    PLAYWRIGHT_SKIP_BROWSER_DOWNLOAD=1 \
    BROWSER_PATH=/usr/bin/chromium \
    IMAGEIO_FFMPEG_EXE=/usr/bin/ffmpeg

# Shell, Git, common Linux tools; `setsid` (util-linux) and `kill`
# (procps) are needed by PUKNO itself to stop a command's process group.
# Media (ffmpeg, sox), documents (pandoc, qpdf, LibreOffice headless, OCR),
# search (ripgrep, fd), compilers for pip packages without arm64 wheels, and
# fonts with Greek and other scripts. Headless Chromium (Debian's build)
# for JavaScript pages, screenshots, PDF and HTML rendering; Playwright,
# Puppeteer and kaleido (Plotly image export) drive it, never downloading
# their own browser. Packages come from the Debian snapshot the base image was
# made from (its sources list names it), so a rebuild installs the same
# versions; snapshots are old by design, hence no Valid-Until check.
RUN sed -i -E '/^# http:\/\/snapshot/{N;s|^# (http://snapshot[^\n]*)\nURIs: [^\n]*|URIs: \1|}' \
      /etc/apt/sources.list.d/debian.sources \
 && grep -q '^URIs: http://snapshot.debian.org' /etc/apt/sources.list.d/debian.sources \
 && apt-get -o Acquire::Check-Valid-Until=false update \
 && apt-get install -y --no-install-recommends \
      bash ca-certificates curl wget git jq less file tree \
      zip unzip xz-utils bzip2 sqlite3 \
      util-linux procps rsync make patch diffutils \
      build-essential pkg-config \
      ripgrep fd-find \
      ffmpeg sox \
      poppler-utils ghostscript imagemagick qpdf pandoc \
      tesseract-ocr tesseract-ocr-eng tesseract-ocr-ell \
      libreoffice-core libreoffice-writer libreoffice-calc libreoffice-impress \
      fonts-dejavu-core fonts-liberation fonts-noto-core \
      chromium fonts-noto-color-emoji \
 && ln -s /usr/bin/fdfind /usr/local/bin/fd \
 && rm -rf /var/lib/apt/lists/*

# Chromium flags for this container, read by Debian's /usr/bin/chromium
# wrapper (so they apply to `chromium` on the command line, Playwright and
# Puppeteer alike): its own sandbox can't start without capabilities or user
# namespaces (the container is the sandbox); there is no display. No
# --disable-dev-shm-usage: the session sizes /dev/shm itself (DEFAULT_SHM), and
# /tmp is a small tmpfs that crashed renderers fill up.
RUN printf '%s\n' 'export CHROMIUM_FLAGS="$CHROMIUM_FLAGS --no-sandbox --headless --disable-gpu --no-first-run --no-default-browser-check"' \
      > /etc/chromium.d/pukno

# Node.js (current LTS) from nodejs.org, checksum-pinned per architecture:
# Debian stable's lags a major version or more.
ARG NODE_VERSION=v26.15.0
RUN case "$(uname -m)" in \
      aarch64) arch=arm64; sum=9e5b85bcf94d014fa1790a3215f9d72974ad5832fa9f9b9459fa01d415fd30af ;; \
      x86_64)  arch=x64;   sum=8cca2e7a67e8e7d21ba7929638b18c5ad1c77a3229c1105b687dd1522b7c3fc6 ;; \
      *) echo "unsupported architecture $(uname -m)" >&2; exit 1 ;; \
    esac \
 && curl -fsSLo /tmp/node.tar.xz "https://nodejs.org/dist/${NODE_VERSION}/node-${NODE_VERSION}-linux-${arch}.tar.xz" \
 && echo "${sum}  /tmp/node.tar.xz" | sha256sum -c - \
 && tar -xJf /tmp/node.tar.xz -C /usr/local --strip-components=1 --exclude='*.md' --exclude=LICENSE \
 && rm /tmp/node.tar.xz

# TypeScript: run `.ts` files directly (`tsx file.ts`). Exact versions.
RUN npm install -g typescript@7.1.2 tsx@4.23.16 && npm cache clean --force

# Python packages, one layer per group (requirements/N-*.in), most stable
# first, so changing one group rebuilds only its layer and the ones after.
# Every version and hash is pinned in the lock files
# (scripts/lock-workspace-image.sh); pip refuses anything else.
COPY requirements/1-core.lock /tmp/requirements/
RUN pip install --require-hashes -r /tmp/requirements/1-core.lock
COPY requirements/2-documents.lock /tmp/requirements/
RUN pip install --require-hashes -r /tmp/requirements/2-documents.lock
COPY requirements/3-media.lock /tmp/requirements/
RUN pip install --require-hashes -r /tmp/requirements/3-media.lock
COPY requirements/4-web.lock /tmp/requirements/
RUN pip install --require-hashes -r /tmp/requirements/4-web.lock

# What's installed, with versions, generated from the real binaries so it
# can't drift from this file: the agent reads it before installing anything.
RUN mkdir -p /etc/pukno && { \
      echo "# Installed in this container. Use these; install only what is missing."; \
      echo "## System"; \
      . /etc/os-release && echo "debian $VERSION_ID ($VERSION_CODENAME), $(uname -m)"; \
      echo "python $(python3 -c 'import platform; print(platform.python_version())')"; \
      echo "node $(node --version)  npm $(npm --version)"; \
      echo "tsc $(tsc --version | cut -d' ' -f2)  $(tsx --version | head -1)"; \
      echo "$(chromium --version 2>/dev/null | head -1)"; \
      echo "$(ffmpeg -version | head -1 | cut -d' ' -f1-3)"; \
      echo "sox $(sox --version | sed 's/.*v//')"; \
      echo "$(pandoc --version | head -1)"; \
      echo "$(qpdf --version | head -1)"; \
      echo "$(soffice --version | head -1 | cut -d' ' -f1-2)"; \
      echo "tesseract $(tesseract --version 2>&1 | head -1 | cut -d' ' -f2) (langs: $(tesseract --list-langs 2>/dev/null | tail -n +2 | tr '\n' ' '))"; \
      echo "imagemagick $(convert -version | head -1 | cut -d' ' -f3)"; \
      echo "ghostscript $(gs --version)"; \
      echo "poppler $(pdftotext -v 2>&1 | head -1 | cut -d' ' -f3) (pdftotext, pdftoppm, pdfinfo)"; \
      echo "$(rg --version | head -1)  fd $(fd --version | cut -d' ' -f2)"; \
      echo "git $(git --version | cut -d' ' -f3)  jq $(jq --version)  sqlite3 $(sqlite3 --version | cut -d' ' -f1)"; \
      echo "build tools: gcc $(gcc -dumpversion), make, pkg-config"; \
      echo "## Python packages (system; a venv sees them with --system-site-packages)"; \
      pip list --format=freeze 2>/dev/null; \
      echo "## Node packages (global)"; \
      npm ls -g --depth=0 --parseable 2>/dev/null | tail -n +2 | xargs -n1 basename; \
    } > /etc/pukno/tools.txt

# The non-root user commands run as (the backend sets 1000:1000 explicitly).
RUN useradd --uid 1000 --create-home --shell /bin/bash pukno

WORKDIR /workspace
CMD ["sleep", "infinity"]
