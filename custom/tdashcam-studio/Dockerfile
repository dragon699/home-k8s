FROM dupengcheng66666/tdashcam-studio:1.2.0@sha256:b843910d912bc50dba42cbf1a6b493fb74d5e5f023fe0eed4e06c08f415b78bf

COPY default.conf /etc/nginx/conf.d/default.conf
COPY configure-server-mode.js /usr/share/nginx/configure-server-mode.js
COPY server-mode.js /usr/share/nginx/html/server-mode.js

RUN cd /usr/share/nginx/html && \
    printf 'window.TDASHCAM_SERVER = null;\n' > server-config.js && \
    sed -i 's|<script src="script.js"></script>|<script src="server-config.js"></script><script src="script.js"></script><script src="server-mode.js"></script>|' index.html && \
    grep -q 'server-mode.js' index.html && \
    printf '#!/bin/sh\nnode /usr/share/nginx/configure-server-mode.js\n' > /docker-entrypoint.d/98-configure-server-mode.sh && \
    chmod +x /docker-entrypoint.d/98-configure-server-mode.sh
