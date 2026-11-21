<p align="center"><img src="logo.svg" width="160" alt="Mockarty CLI"></p>

# Mockarty CLI

[Русская версия](#mockarty-cli-на-русском) · [CLI releases](https://github.com/mockarty/mockarty-cli/releases) · [Command reference](https://mockarty.ru/docs/cli-command-reference)

> GitHub currently offers preview builds. Use the notes for your selected version to check which commands and options it supports.

Run local mocks and API tests from a terminal or CI. Connect to a Mockarty server when you need a shared workspace or a server-run job. The connected server checks your workspace role and module access.

## Install and try a local mock

1. Download the asset for your OS and architecture from a [CLI release](https://github.com/mockarty/mockarty-cli/releases). Check its SHA-256 against `checksums.txt` in the same release.
2. Follow the [installation guide](docs/INSTALLATION.md) to install the asset and check its version.
3. Save this definition as `hello.json`:

```json
{
  "id": "hello",
  "protocol": "http",
  "http": {"route": "/hello", "httpMethod": "GET"},
  "response": {"statusCode": 200, "payload": {"message": "Hello from Mockarty"}}
}
```

```bash
mockarty-cli serve -f hello.json --host 127.0.0.1 --port 8080
```

In another terminal, run `curl --fail http://127.0.0.1:8080/hello`. The response contains the message you saved. This local example can run before you create an account or enter a key.

## Guides

- [Mock server](docs/MOCK_SERVER.md) · [API tests](docs/TESTING.md) · [CI/CD](docs/CI_CD.md)
- [Performance testing](docs/PERFORMANCE.md) · [Contract testing](docs/CONTRACT_TESTING.md) · [API fuzzing](docs/FUZZING.md) · [Chaos engineering](docs/CHAOS_ENGINEERING.md)
- [Community Server and SDKs](https://github.com/mockarty/releases) · [Licence](LICENSE) · [Support](https://github.com/mockarty/mockarty-cli/issues)

## Mockarty CLI на русском

[English](#mockarty-cli) · [Релизы CLI](https://github.com/mockarty/mockarty-cli/releases) · [Справочник команд](https://mockarty.ru/docs/cli-command-reference?lang=ru)

> Сейчас на GitHub доступны предварительные сборки. Поддерживаемые команды и параметры проверяйте в описании выбранной версии.

Запускайте локальные моки и API-тесты из терминала или CI. Подключите сервер Mockarty, если нужно общее пространство или выполнение задачи на сервере. Подключённый сервер проверяет вашу роль в пространстве и доступ к модулям.

### Установка и первый локальный мок

1. Скачайте файл для вашей ОС и архитектуры из [релиза CLI](https://github.com/mockarty/mockarty-cli/releases). Сверьте его SHA-256 с `checksums.txt` того же релиза.
2. Установите файл и проверьте версию по [руководству по установке](docs/INSTALLATION.md#установка-mockarty-cli).
3. Сохраните приведённое выше определение мока в `hello.json` и запустите:

```bash
mockarty-cli serve -f hello.json --host 127.0.0.1 --port 8080
```

В другом терминале выполните `curl --fail http://127.0.0.1:8080/hello`. В ответе будет сообщение из определения мока. Этот локальный пример можно запустить до создания аккаунта или ввода ключа.

### Руководства

- [Мок-сервер](docs/MOCK_SERVER.md#локальные-моки) · [API-тесты](docs/TESTING.md#api-тесты) · [CI/CD](docs/CI_CD.md#mockarty-cli-в-cicd)
- [Нагрузочные тесты](docs/PERFORMANCE.md#нагрузочные-тесты) · [Контракты](docs/CONTRACT_TESTING.md#контрактное-тестирование) · [Фаззинг API](docs/FUZZING.md#фаззинг-api) · [Хаос-инженерия](docs/CHAOS_ENGINEERING.md#хаос-инженерия)
- [Community Server и SDK](https://github.com/mockarty/releases) · [Лицензия](LICENSE) · [Поддержка](https://github.com/mockarty/mockarty-cli/issues)
