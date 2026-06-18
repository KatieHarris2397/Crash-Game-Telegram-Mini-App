# Nexlayer working build fix

This file is the authoritative, pinned build solution for this repo. Nexlayer uses it verbatim on every run and will not override it. If a future build with this fix fails, Nexlayer appends/updates it rather than regenerating.

## Fixed Dockerfile

```dockerfile
FROM mirror.gcr.io/library/node:22-alpine AS builder
WORKDIR /app
COPY package*.json ./
# Use --legacy-peer-deps as required by the dependency conflict noted in previous attempts
RUN npm install --legacy-peer-deps
COPY . .
# Ensure standalone output is enabled in next.config
RUN sed -i "s/output.*'export'/output: 'standalone'/g" next.config.* 2>/dev/null || true
RUN sed -i "s/output.*\"export\"/output: 'standalone'/g" next.config.* 2>/dev/null || true
ENV NODE_OPTIONS="--max-old-space-size=8192"
RUN npx prisma generate
RUN npm run build

FROM mirror.gcr.io/library/node:22-alpine
WORKDIR /app
ENV NODE_ENV=production
ENV HOSTNAME=0.0.0.0
ENV PORT=3000
COPY --from=builder /app/.next/standalone ./
COPY --from=builder /app/.next/static ./.next/static
COPY --from=builder /app/public ./public
COPY --from=builder /app/prisma ./prisma
EXPOSE 3000
CMD ["node", "server.js"]
```
