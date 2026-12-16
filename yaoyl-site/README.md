# Your AI or Your Life? (youraioryourlife.syntatek.com)

Static site for the AI risk check by Syntatek Technologies, served by nginx on Railway.

- index.html: the whole tool
- Dockerfile + templates/: nginx listening on $PORT (8080 by default)

Railway: deploy from this repo, then Settings > Networking > Custom Domain > youraioryourlife.syntatek.com, target port 8080.
