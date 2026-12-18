# Agent Instructions for Dockerfiles Repository

## Repository Overview

This repository contains production-ready Dockerfiles for various applications including:

- Python-based services (anki, radicale, thumbor, python-github-backup)
- PHP services (php-lol with multiple versions: 8.1, 8.2, 8.3, 8.4)
- Networking tools (dnscrypt-proxy, tor)
- Infrastructure services (gcsfuse, resec, pingdom-exporter, paperless-ngx)
- Development tools (pint)

## Architecture Patterns

### Multi-Stage Builds

Most Dockerfiles use multi-stage builds with two main stages (this is the preferred pattern, though some images such as gcsfuse use a single-stage build):

1. **Build Stage**: Install build dependencies, compile/install software, configure directories
2. **Run Stage**: Minimal runtime image with only necessary dependencies

```dockerfile
# Build
FROM python:3.13-bookworm AS build
# ... build steps ...

# Run
FROM python:3.13-bookworm
# ... runtime setup ...
```

### Base Images

- **Python services**: Prefer `python:3.13-bookworm` with pinned SHA256 digest when practical
- **PHP services**: Use `php:8.x-fpm-bookworm` with specific minor versions
- **Other services**: May use `debian:12-slim` or other appropriate base images

## Security Best Practices

### 1. Pin All Versions

- Base images SHOULD use SHA256 digests where possible (e.g., `python:3.13-bookworm@sha256:...`)
  - Using digests for all images is a long-term goal; some existing Dockerfiles may still use tag-only references
- System packages MUST include full version with latest security patches
  - Format: `package=<upstream>-<debian-revision>+<release>u<update>`
  - Example: `curl=7.88.1-10+deb12u12` (7.88.1 upstream, Debian revision 10, Debian 12 with update 12)
  - Package versions are fetched from <https://packages.debian.org>
- Python packages MUST specify exact version: `thumbor==7.7.7`
- Always pin versions for reproducibility and security
- When updating, use the latest available security patch version at that time

### 2. Non-Root User

- By default, services SHOULD run as user `65534:65534` (nobody/nogroup)
- Use `USER 65534:65534` directive before ENTRYPOINT in new or updated Dockerfiles
- Set ownership with `--chown=65534:65534` when copying files
- Known exception: the `dnscrypt-proxy` Dockerfile currently runs as root and does not set `USER 65534:65534`; this is a documented deviation from the guideline until it can be addressed

### 3. Minimal Attack Surface

- Use `DEBIAN_FRONTEND=noninteractive` to avoid interactive prompts
- Clean up after installations: `apt-get clean && rm -rf /var/lib/apt/lists/*`
- Use `--no-install-recommends` for apt-get to minimize packages
- Separate build and runtime dependencies

### 4. Read-Only Containers

- Services should be compatible with `read_only: true` in docker-compose
- Store mutable data in volumes, not the container filesystem

## Standard Patterns

### Environment Variables

```dockerfile
ENV \
  DEBIAN_FRONTEND=noninteractive \
  PATH=$PATH:/app/bin/ \
  PYTHONUSERBASE=/app \
  VERSION=x.y.z
```

### Python Application Structure

- Install to user base: `PYTHONUSERBASE=/app`
- Use pip with: `--no-cache-dir --prefix="${PYTHONUSERBASE}"`
- Add `/app/bin/` to PATH for executables

### Directory Structure

- `/config`: Configuration files (owned by 65534:65534, mode 0750 for dirs)
  - Config files are typically mode 0444 (world-readable) for ease of debugging and compatibility
- `/data`: Persistent data volumes (owned by 65534:65534, mode 0750)
- `/etc/<service>`: Service-specific config files

### OCI Labels

Include both legacy `org.label-schema.*` and modern `org.opencontainers.image.*` labels:

```dockerfile
LABEL org.label-schema.build-date="$BUILD_DATE" \
  org.label-schema.name="<service>" \
  org.label-schema.schema-version="1.0" \
  org.label-schema.url="https://github.com/bdossantos/dockerfiles" \
  org.label-schema.vcs-ref="$VCS_REF" \
  org.label-schema.version="$VERSION" \
  org.opencontainers.image.created="$BUILD_DATE" \
  org.opencontainers.image.documentation="https://github.com/bdossantos/dockerfiles" \
  org.opencontainers.image.revision="$VCS_REF" \
  org.opencontainers.image.source="https://github.com/bdossantos/dockerfiles" \
  org.opencontainers.image.title="<service>" \
  org.opencontainers.image.version="$VERSION"
```

### Healthchecks

Include HEALTHCHECK directives where applicable:

```dockerfile
HEALTHCHECK --interval=10s --timeout=5s --start-period=30s \
  CMD curl -s --fail http://127.0.0.1:<port>/<path> >/dev/null 2>&1 || exit 1
```

## Testing

### Linting with hadolint

- Run `make dockerfile-lint` to lint all Dockerfiles
- Use `# hadolint ignore=DL3xxx` comments for intentional exceptions
- Common exceptions used in this repository:
  - `DL3008`: We satisfy this by pinning all package versions
  - `DL3013`: We satisfy this by pinning all pip package versions
  - `DL3042`: Used for build caches to improve performance

### Container Testing with container-structure-test

- Services under test have corresponding `<service>.yaml` files in `tests/`
- When adding a new service, also add a matching `<service>.yaml` to `tests/`
- Tests verify:
  - File existence, ownership, permissions
  - SHA256 checksums for critical binaries and config files
  - Configuration content
  - Command outputs and exit codes
  - Package installations
- Run tests with: `make container-structure-test`
- Note: Tests run in ephemeral containers, so tests requiring running daemons should be avoided
- **Checksum Updates**: When updating service versions, run the container and use `sha256sum <file>` to get the new checksum, then update the test configuration

### Image Efficiency with dive

- Analyzes layer efficiency and wasted space
- Run with: `make dive`
- Ensures multi-stage builds are effective

## Development Workflow

### Building Images

```bash
make install              # Install all dependencies
make docker-build         # Build all images in parallel
docker-compose up         # Start services
```

### Running Tests

```bash
make test                 # Run full test suite (pre-commit, shellcheck, hadolint, container-structure-test, dive)
make dockerfile-lint      # Lint Dockerfiles only
make container-structure-test  # Run container-structure-test tests only
```

### Pre-commit Hooks

The repository uses pre-commit hooks for:

- Detecting large files, merge conflicts, private keys
- YAML validation
- Trailing whitespace and end-of-file fixes

### Commit Messages

Follow [Conventional Commits](https://www.conventionalcommits.org/) format for all commit messages:

```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

**Common types:**

- `feat`: New feature or capability
- `fix`: Bug fix
- `docs`: Documentation changes
- `chore`: Maintenance tasks (dependencies, config)
- `refactor`: Code refactoring without feature changes
- `test`: Adding or updating tests
- `ci`: CI/CD configuration changes
- `perf`: Performance improvements
- `build`: Build system changes

**Examples:**

```
feat(radicale): add support for bcrypt password hashing
fix(thumbor): update to version 7.7.7 for security patches
docs: update README with new installation instructions
chore(deps): update python base image to 3.13-bookworm
ci: add CodeQL security scanning workflow
```

## Dockerfile Guidelines

### When Creating New Dockerfiles

1. **Follow the multi-stage pattern**: Separate build and runtime stages
2. **Pin everything**: Base images (with digest), system packages, application packages
3. **Security first**:
   - Run as non-root user (65534:65534)
   - Set appropriate file permissions
   - Minimize installed packages
4. **Add tests**: Create corresponding `<service>.yaml` file in `tests/`
5. **Document**: Update README.md if adding new service
6. **Add to docker-compose**: Include service in docker-compose.yml

### When Updating Versions

1. **Update VERSION env var** in the Dockerfile
2. **Update base image digest** if needed
3. **Update system package versions** to latest security patches (fetch from <https://packages.debian.org>)
4. **Update SHA256 checksums** in test configurations if binaries or config files change:
   - Run the updated container: `docker run --rm -it bdossantos/<service> sha256sum <file_path>`
   - Update the expectedOutput in the corresponding test YAML file
5. **Test thoroughly**: Run full test suite

### Common Commands Pattern

Use `set -x` for debugging output and proper error handling in shell pipelines:

```dockerfile
RUN set -x \
  && apt-get update \
  && apt-get install -y --no-install-recommends \
    package1=version1 \
    package2=version2 \
  && apt-get clean \
  && rm -rf /var/lib/apt/lists/*
```

## File Organization

```
dockerfiles/
├── <service>/
│   ├── Dockerfile              # Main Dockerfile
│   ├── <service>.cfg           # Configuration files (if needed)
│   └── ...                     # Other service-specific files
├── tests/
│   └── <service>.yaml          # container-structure-test configuration
├── scripts/
│   ├── dockerfile-lint         # Linting script
│   ├── changelog               # Changelog generator
│   ├── dive                    # Dive analyzer script
│   ├── discover-images         # CI build matrix (changed images)
│   ├── test-<service>[-rootless]  # Optional per-image smoke test
│   └── container-structure-test-install  # Install container-structure-test
├── docker-compose.yml          # Development composition
├── docker-compose.ci.yml       # Local build of every image (make docker-build)
└── Makefile                    # Build automation
```

## CI/CD

A single workflow, `.github/workflows/ci.yml`, runs on PRs, pushes to
`master`, every Monday (full rebuild), and on manual dispatch:

1. `lint`: pre-commit, shellcheck, hadolint. Fails fast, before any build.
2. `discover`: `scripts/discover-images` builds the matrix. PRs and pushes
   only build images whose `dockerfiles/<service>/` or `tests/<service>*.yaml`
   changed; changes to `.github/`, `scripts/` or `Makefile`, scheduled and
   manual runs build every image.
3. `image` (one job per Dockerfile, plus `-rootless` for Dockerfiles with a
   `rootless` stage): build, container-structure-test, smoke test, dive, then
   push to Docker Hub only on `master` once all checks passed.

Matrix conventions:

- The last `Dockerfile*` of a directory (version sort) gets the `latest` tag.
- Test config: `tests/<service>-<variant>.yaml`, else `tests/<service>.yaml`
  for the latest Dockerfile. Images without tests get a CI warning.
- Smoke test: executable `scripts/test-<service>[-rootless] <image>`.

Dependabot keeps base images (`dockerfiles/*`), `uv` dependencies,
`pre-commit` hooks, and GitHub Actions updated (with a 7-day cooldown).

## Best Practices Summary

1. ✅ **Always** pin versions (base images, packages, dependencies)
2. ✅ **Prefer** multi-stage builds when practical
3. ✅ **Should** run as non-root user (65534:65534)
4. ✅ **Always** clean up after installations
5. ✅ **Always** set appropriate file permissions
6. ✅ **Always** add tests for new services
7. ✅ **Always** use `--no-install-recommends` with apt-get
8. ✅ **Never** run services as root (except documented exceptions)
9. ✅ **Never** leave credentials or secrets in images
10. ✅ **Never** install unnecessary packages

## Useful Commands

```bash
# Full development cycle
make install docker-build test

# Build single service
docker-compose build <service>

# Test single service
./bin/container-structure-test test --image bdossantos/<service> --config tests/<service>.yaml

# Lint specific Dockerfile
hadolint dockerfiles/<service>/Dockerfile

# Check image efficiency
CI=true dive <image>
```
