# Docker Multi-Architecture Build Examples

This directory contains example files demonstrating how to correctly implement Docker multi-architecture builds, addressing the issue identified in [xpipe-io/xpipe-webtop#20578223451](https://github.com/xpipe-io/xpipe-webtop/actions/runs/20578223451/job/59099982309).

## Problem Statement

When building Docker images for multiple CPU architectures (e.g., AMD64 and ARM64), package installations must be architecture-aware. Hard-coding architecture-specific package URLs causes build failures when Docker attempts to install incompatible binaries.

**Example of the issue:**
```dockerfile
# ❌ WRONG: Hard-coded AMD64 package
RUN curl "https://example.com/plugin/ubuntu_64bit/package.deb" \
  -o "/tmp/package.deb" && \
  dpkg -i "/tmp/package.deb"
```

This fails with:
```
dpkg: error processing archive /tmp/package.deb (--install):
 package architecture (amd64) does not match system (arm64)
```

## Solution

Use Docker's `TARGETARCH` build argument to detect the target platform and install the correct package:

```dockerfile
# ✅ CORRECT: Architecture-aware installation
ARG TARGETARCH

RUN case "${TARGETARCH}" in \
      amd64) ARCH_SUFFIX="64bit" ;; \
      arm64) ARCH_SUFFIX="arm64" ;; \
      *) echo "Unsupported: ${TARGETARCH}" && exit 1 ;; \
    esac && \
    curl "https://example.com/plugin/ubuntu_${ARCH_SUFFIX}/package.deb" \
      -o "/tmp/package.deb" && \
    dpkg -i "/tmp/package.deb"
```

## Example Files

### 1. [docker-multi-architecture-guide.md](./docker-multi-architecture-guide.md)
Comprehensive guide covering:
- Problem analysis
- Solution patterns
- Docker build arguments
- Best practices
- Testing strategies

### 2. [Dockerfile.example](../Dockerfile.example)
A working example Dockerfile demonstrating:
- Multi-stage builds
- Architecture detection
- Conditional package installation
- Best practices for .NET applications

### 3. [.github/workflows/docker-build-example.yml](../.github/workflows/docker-build-example.yml)
GitHub Actions workflow showing:
- QEMU setup for cross-platform emulation
- Docker Buildx configuration
- Multi-architecture build and push
- Build verification

## Quick Start

### Local Build - Single Architecture

```bash
# Build for current platform
docker buildx build \
  --file Dockerfile.example \
  --tag myapp:latest \
  --load \
  .
```

### Local Build - Multi-Architecture (requires registry push)

```bash
# Create a multi-platform builder
docker buildx create --name multiarch --use

# Build for multiple architectures (must push to registry)
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  --file Dockerfile.example \
  --tag your-registry/myapp:multiarch \
  --push \
  .

# Alternative: Export to local tar file
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  --file Dockerfile.example \
  --output type=oci,dest=output.tar \
  .
```

### Test Specific Architecture

```bash
# Build and test ARM64 build
docker buildx build \
  --platform linux/arm64 \
  --file Dockerfile.example \
  --tag myapp:arm64 \
  --load \
  .

# Build and test AMD64 build
docker buildx build \
  --platform linux/amd64 \
  --file Dockerfile.example \
  --tag myapp:amd64 \
  --load \
  .
```

## Key Takeaways

1. **Never hard-code architecture** in package URLs or installation scripts
2. **Always use `TARGETARCH`** build argument for architecture detection
3. **Test both architectures** before deploying to production
4. **Use BuildKit** for better multi-platform support
5. **Fail explicitly** on unsupported architectures

## CI/CD Integration

The example workflow can be adapted for any repository:

```yaml
- uses: docker/setup-qemu-action@v3
- uses: docker/setup-buildx-action@v3
- uses: docker/build-push-action@v5
  with:
    platforms: linux/amd64,linux/arm64
```

## Related Resources

- [Docker Multi-platform builds documentation](https://docs.docker.com/build/building/multi-platform/)
- [Docker Buildx documentation](https://docs.docker.com/build/buildx/)
- [QEMU documentation](https://www.qemu.org/docs/master/)
- [GitHub Actions Docker setup](https://github.com/marketplace/actions/docker-setup-buildx)

## Contributing

If you find issues with these examples or have improvements, please open an issue or pull request in the main FluentValidation repository.

---

**Reference Issue**: [xpipe-io/xpipe-webtop Actions Run #20578223451](https://github.com/xpipe-io/xpipe-webtop/actions/runs/20578223451/job/59099982309)
