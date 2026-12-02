
# CodeSentinel Backend Dockerfile
FROM node:20-alpine

ENV NODE_ENV=production
ENV PORT=5000

WORKDIR /usr/src/app

# Update Alpine packages
RUN apk update && apk upgrade --no-cache

# Install application production dependencies
COPY package.json package-lock.json ./
RUN npm ci --omit=dev \
    && npm cache clean --force

# Remove npm CLI from production image
# Runtime only needs Node.js
RUN rm -rf /usr/local/lib/node_modules/npm \
    && rm -f /usr/local/bin/npm /usr/local/bin/npx

# Copy backend source code
COPY src ./src

# Run as non-root user
USER node

EXPOSE 5000

HEALTHCHECK --interval=30s --timeout=5s --start-period=15s --retries=3 \
  CMD wget --quiet --tries=1 --spider http://127.0.0.1:5000/api/health || exit 1

CMD ["node", "src/server.js"]

