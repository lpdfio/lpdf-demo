FROM node:22-slim

WORKDIR /demo

COPY node/package.json ./
RUN npm install

COPY node/demo.js ./
COPY examples/ /examples/

# Usage (from the repo root):
#   docker build -f node/Dockerfile -t lpdf-node-demo .
#   docker run --rm -v ./out:/out lpdf-node-demo /out/output.pdf


ENTRYPOINT ["node", "demo.js"]
