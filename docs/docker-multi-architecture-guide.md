# Docker Multi-Architecture Build Guide

## Issue Reference
This document addresses the multi-architecture build issue identified in:
https://github.com/xpipe-io/xpipe-webtop/actions/runs/20578223451/job/59099982309

## Problem
When building Docker images for multiple architectures (ARM64 and AMD64), architecture-specific packages must be downloaded and installed based on the target platform. The referenced workflow failed because it attempted to install an AMD64 package (`ubuntu_64bit/session-manager-plugin.deb`) on an ARM64 system.

### Error Message
```
dpkg: error processing archive /tmp/session-manager-plugin.deb (--install):
 package architecture (amd64) does not match system (arm64)
```

## Solution
Use Docker's built-in `TARGETARCH` and `TARGETPLATFORM` build arguments to detect the target architecture and download the appropriate package.

### Example Fix

#### Before (Incorrect - Hard-coded Architecture)
```dockerfile
RUN curl "https://s3.amazonaws.com/session-manager-downloads/plugin/latest/ubuntu_64bit/session-manager-plugin.deb" \
  -o "/tmp/session-manager-plugin.deb" && \
  sudo dpkg -i "/tmp/session-manager-plugin.deb"
```

#### After (Correct - Architecture-Aware)
```dockerfile
# Use Docker's automatic build arguments
ARG TARGETARCH

RUN echo "**** aws ssm ****" && \
  if [ "$TARGETARCH" = "amd64" ]; then \
    ARCH_SUFFIX="64bit"; \
  elif [ "$TARGETARCH" = "arm64" ]; then \
    ARCH_SUFFIX="arm64"; \
  else \
    echo "Unsupported architecture: $TARGETARCH"; exit 1; \
  fi && \
  curl "https://s3.amazonaws.com/session-manager-downloads/plugin/latest/ubuntu_${ARCH_SUFFIX}/session-manager-plugin.deb" \
    -o "/tmp/session-manager-plugin.deb" && \
  sudo dpkg -i "/tmp/session-manager-plugin.deb" && \
  rm -rf "/tmp/session-manager-plugin.deb"
```

### Alternative Approach (More Robust)
```dockerfile
ARG TARGETARCH

RUN echo "**** installing aws ssm session manager ****" && \
  case "${TARGETARCH}" in \
    amd64) ARCH_SUFFIX="64bit" ;; \
    arm64) ARCH_SUFFIX="arm64" ;; \
    *) echo "Unsupported architecture: ${TARGETARCH}" && exit 1 ;; \
  esac && \
  curl -fsSL "https://s3.amazonaws.com/session-manager-downloads/plugin/latest/ubuntu_${ARCH_SUFFIX}/session-manager-plugin.deb" \
    -o "/tmp/session-manager-plugin.deb" && \
  dpkg -i "/tmp/session-manager-plugin.deb" && \
  rm -f "/tmp/session-manager-plugin.deb"
```

## Docker Build Arguments

Docker provides automatic platform detection through build arguments when using BuildKit:

- `TARGETPLATFORM`: The platform of the build result (e.g., `linux/amd64`, `linux/arm64`)
- `TARGETARCH`: The architecture component of TARGETPLATFORM (e.g., `amd64`, `arm64`)
- `TARGETOS`: The OS component of TARGETPLATFORM (e.g., `linux`)
- `TARGETVARIANT`: The variant component of TARGETPLATFORM (e.g., `v7`)

These arguments are automatically available in your Dockerfile when using multi-platform builds.

## Building Multi-Architecture Images

### Using Docker Buildx
```bash
# Create a new builder instance
docker buildx create --name multiarch --use

# Build for multiple platforms
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  --tag your-registry/your-image:latest \
  --push \
  .
```

### In GitHub Actions
```yaml
- name: Set up QEMU
  uses: docker/setup-qemu-action@v3

- name: Set up Docker Buildx
  uses: docker/setup-buildx-action@v3

- name: Build and push
  uses: docker/build-push-action@v5
  with:
    context: .
    platforms: linux/amd64,linux/arm64
    push: true
    tags: your-registry/your-image:latest
```

## Best Practices

1. **Always use architecture detection** for architecture-specific packages
2. **Test locally** with both architectures before pushing
3. **Use BuildKit** for improved build performance and multi-platform support
4. **Fail explicitly** for unsupported architectures instead of silent failures
5. **Cache layers appropriately** to avoid rebuilding architecture-specific steps

## Testing Locally

```bash
# Build for ARM64 on an AMD64 machine (or vice versa)
docker buildx build --platform linux/arm64 -t test-image:arm64 .

# Inspect the image
docker buildx imagetools inspect test-image:arm64
```

## References
- [Docker BuildKit documentation](https://docs.docker.com/build/buildkit/)
- [Multi-platform images](https://docs.docker.com/build/building/multi-platform/)
- [AWS Session Manager Plugin installation](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-working-with-install-plugin.html)
