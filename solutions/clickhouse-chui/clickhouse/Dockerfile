# Use official pre-built ClickHouse image (no building from source)
# Can be overridden by Railway environment variable `CLICKHOUSE_IMAGE_TAG`
# Pinned to the 26.8 LTS: 26.11 (latest) fails to start with a filesystem isolation error
ARG CLICKHOUSE_IMAGE_TAG
FROM clickhouse/clickhouse-server:${CLICKHOUSE_IMAGE_TAG:-26.8}

# Copy network configuration to force external binding
COPY network.xml /etc/clickhouse-server/config.d/railway.xml

# Railway requires explicit port exposure
EXPOSE 8123
