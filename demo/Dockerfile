# Directus 12 demo with the Supertext extension built from this repository.
# Build context: repository root.
FROM node:26-alpine@sha256:5f34ae846dc28d3666d2929d94301a3cf79ca946c36f467525ee869dfb171e33 AS build
WORKDIR /src
COPY package.json package-lock.json ./
COPY vendor ./vendor
RUN npm ci --ignore-scripts
COPY tsconfig.json ./
COPY src ./src
RUN npx directus-extension build

FROM directus/directus:12.8.0@sha256:6bb943bdbcbce928bde9e58c7c66c93e939f2178b4731eba3e6ca2d1aeae5365
USER root
COPY --from=build /src/dist /directus/extensions/directus-extension-supertext-translation/dist
COPY package.json /directus/extensions/directus-extension-supertext-translation/package.json
COPY demo/extensions/directus-extension-demo-setup /directus/extensions/directus-extension-demo-setup
COPY demo/docker/start.cjs /directus/demo-start.cjs
RUN chown -R node:node /directus/extensions
USER node
CMD ["node", "/directus/demo-start.cjs"]
# Variables: see demo/.env.example. The image's own command bootstraps the database
# and starts Directus; the demo setup hook adds languages, content and accounts.
