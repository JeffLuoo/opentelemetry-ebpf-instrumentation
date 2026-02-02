name: build-custom-otel-collector
description: |
  Comprehensive instructions for building a customized OpenTelemetry Collector using the OpenTelemetry Collector Builder (ocb), including handling local components, static builds, and troubleshooting dependency conflicts.
---

# Building a Custom OpenTelemetry Collector

This skill provides the steps to assemble a custom distribution of the OpenTelemetry Collector using the `ocb` tool. It covers standard builds, integrating local development components, and troubleshooting common build issues.

## Prerequisites

- **Go**: Ensure a compatible version of Go is installed (check [Go compatibility](https://github.com/open-telemetry/opentelemetry-collector/blob/main/README.md#compatibility)).

## Step 1: Install the OpenTelemetry Collector Builder (ocb)

Download the `ocb` binary for your platform. Check the [official releases](https://github.com/open-telemetry/opentelemetry-collector-releases/releases) for the latest version tag.

**Example for Linux (AMD64):**
```bash
# Update this version variable as needed based on the releases page
OCB_VERSION="0.118.0"
curl --proto '=https' --tlsv1.2 -fL -o ocb 
"https://github.com/open-telemetry/opentelemetry-collector-releases/releases/download/cmd%2Fbuilder%2Fv${OCB_VERSION}/ocb_${OCB_VERSION}_linux_amd64"
chmod +x ocb
```

## Step 2: Configure the Manifest (`builder-config.yaml`)

Create a `builder-config.yaml` file to specify the components.

### Basic Configuration
```yaml
dist:
  name: otelcol-dev
  description: Custom OTel Collector distribution
  output_path: ./otelcol-dev

exporters:
  - gomod: go.opentelemetry.io/collector/exporter/debugexporter v0.118.0
  - gomod: go.opentelemetry.io/collector/exporter/otlpexporter v0.118.0

processors:
  - gomod: go.opentelemetry.io/collector/processor/batchprocessor v0.118.0

receivers:
  - gomod: go.opentelemetry.io/collector/receiver/otlpreceiver v0.118.0

providers:
  - gomod: go.opentelemetry.io/collector/confmap/provider/envprovider v1.18.0
  - gomod: go.opentelemetry.io/collector/confmap/provider/fileprovider v1.18.0
  - gomod: go.opentelemetry.io/collector/confmap/provider/yamlprovider v1.18.0
```

### Including Local Components
To include a component currently under development (not yet published), use the `replaces` directive. This is essential for testing local changes.

```yaml
# Add to builder-config.yaml
receivers:
  # Use a placeholder version for the local module
  - gomod: go.opentelemetry.io/obi v0.0.0

replaces:
  # Point to the local directory containing the go.mod of the component
  # Path is relative to the builder-config.yaml location
  - go.opentelemetry.io/obi => ../../../
```

## Step 3: Build the Collector

Run the builder with your configuration.

**Standard Build:**
```bash
./ocb --config builder-config.yaml
```

**Static Build (Recommended for Containers):**
If you plan to run this in a minimal container (Alpine/Distroless), disable CGO to create a statically linked binary. This prevents "no such file or directory" errors in scratch containers.
```bash
CGO_ENABLED=0 ./ocb --config builder-config.yaml
```

The binary will be generated at the `output_path` specified (e.g., `./otelcol-dev/otelcol-dev`).

## Step 4: Iterative Development & Troubleshooting

The `ocb` tool generates a complete Go project in the `output_path`. You can work directly in this directory to resolve dependency conflicts or iterate faster.

### Troubleshooting Dependency Conflicts
If `ocb` fails due to `go mod` errors (e.g., conflicting versions of transitive dependencies like `healthcheckextension`):

1.  Navigate to the generated directory: `cd otelcol-dev`
2.  **Manually Edit `go.mod`**: Adjust versions or remove conflicting lines.
3.  **Update Dependencies**: Run `go mod tidy` to clean up the module graph.
4.  **Build Manually**: Run `go build .` to verify the fix.

### Fast Iteration
Once the scaffolding is generated, you don't need to run `ocb` for every code change in your local components (linked via `replaces`).
1.  Modify your local component code.
2.  Navigate to the generated directory: `cd otelcol-dev`
3.  Run `go build .` (or `CGO_ENABLED=0 go build .`) to rebuild the binary using your updated local code.

## Step 5: Containerize the Collector

Use a multi-stage Dockerfile to build the artifact. Ensure you copy the entire context if you are using `replaces` to point to parent directories.

### Example `Dockerfile`
```dockerfile
FROM golang:1.23-alpine AS builder
RUN apk add --no-cache git

WORKDIR /app
# Copy the entire repository context if 'replaces' points to parent dirs
COPY . .

# Assume the collector source has been generated in ./examples/otel-collector/otelcol-dev
WORKDIR /app/examples/otel-collector/otelcol-dev

# Build statically linked binary
RUN CGO_ENABLED=0 go build -o otelcol-dev .

FROM gcr.io/distroless/static:latest
# Copy CA certificates if needed for external HTTPS calls
# COPY --from=alpine:latest /etc/ssl/certs/ca-certificates.crt /etc/ssl/certs/

COPY --from=builder /app/examples/otel-collector/otelcol-dev/otelcol-dev /otelcol
COPY examples/otel-collector/config.yaml /etc/otelcol/config.yaml

ENTRYPOINT ["/otelcol"]
CMD ["--config", "/etc/otelcol/config.yaml"]
EXPOSE 4317 4318 8000
```
