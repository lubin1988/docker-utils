# docker-tools

📦 Custom Docker image based on `docker:26.1.1` with common CLI tools for CI/CD pipelines.

## 🧰 Included Tools

| Tool    | Version Source |
|---------|----------------|
| `docker` | 26.1.1 (base image) |
| `curl`   | from Alpine packages |
| `jq`     | from Alpine packages |
| `git`    | from Alpine packages |
| `yq`     | from Alpine packages |

## 📌 Use Cases

- GitLab CI/CD runners that need to use `docker` + tools
- Shell-based automation pipelines
- Kubernetes manifest manipulation (`yq`)
- Image tagging and publishing logic

## 🏗 Build Locally

```bash
docker build -t docker-tools:26.1.1 .
```

## 🚀 Usage Example

```bash
docker run --rm -it docker-tools:26.1.1 sh
```

## 🛠 Example CI/CD Usage

```yaml
image: registry.example.com/tools/docker-tools:26.1.1

stages:
  - build

build:
  stage: build
  script:
    - docker --version
    - curl --version
    - jq --version
    - yq --version
    - git --version
```

## 📥 Pull from Registry

```bash
docker pull registry.example.com/tools/docker-tools:26.1.1
```

> Replace `registry.example.com` with your actual registry.

---

## 🔒 License

MIT or internal use only (depending on your policy).