# Mockarty CLI in CI/CD

[Русская версия](#mockarty-cli-в-cicd) · [CLI README](../README.md)

Set `MOCKARTY_CLI_TAG` to the exact published release tag in your CI settings. This Linux amd64 example downloads the matching binary, verifies it and runs a collection from the checkout.

```bash
set -euo pipefail
: "${MOCKARTY_CLI_TAG:?Set this to a published CLI release tag}"
asset=mockarty-cli-linux-amd64
base="https://github.com/mockarty/mockarty-cli/releases/download/$MOCKARTY_CLI_TAG"
curl -fsSLo "$asset" "$base/$asset"
curl -fsSLo checksums.txt "$base/checksums.txt"
awk -v asset="$asset" '$2 == asset { print }' checksums.txt | sha256sum --check -
chmod +x "$asset"
"./$asset" version
"./$asset" run -f collection.json
```

For server-run tests use a workspace token scoped to the required actions. Keep it in your CI secret store. The [CLI user guide](https://mockarty.ru/docs/cli-user-guide) describes the connection settings.

## Mockarty CLI в CI/CD

[README CLI](../README.md#mockarty-cli-на-русском)

Запишите точный тег опубликованного релиза в переменную CI `MOCKARTY_CLI_TAG`. Пример выше подходит для Linux amd64. Он скачивает файл, проверяет контрольную сумму и запускает коллекцию из рабочего каталога проекта.

Для серверных тестов используйте токен пространства с правами на нужные действия. Храните его в хранилище секретов CI. Способы подключения описаны в [руководстве CLI](https://mockarty.ru/docs/cli-user-guide?lang=ru).
