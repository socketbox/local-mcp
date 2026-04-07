FROM node:22-slim

RUN npm install -g @tobilu/qmd

# First-run model download (optional — bakes models into image, makes it ~3 GB larger)
# RUN qmd mcp --http & sleep 60 && kill %1

EXPOSE 8181
HEALTHCHECK --interval=30s --timeout=10s --start-period=120s \
  CMD curl -sf http://localhost:8181/health

# Index on startup, then serve
CMD sh -c "qmd update && qmd mcp --http --port 8181"
