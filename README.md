
# Alias for .bashrc:
```
opencode() {
  docker compose exec -it \
    -w /workspace \
    -v "$(pwd):/workspace:rw" \
    opencode \
    opencode "$@"
}
```