# Install Mockarty CLI

[Русская версия](#установка-mockarty-cli) · [CLI README](../README.md)

1. Select the download for your operating system and CPU from a [published CLI release](https://github.com/mockarty/mockarty-cli/releases).
2. Save the asset and `checksums.txt` from that same release. Compare the SHA-256 of the downloaded asset with its entry before running the binary.
3. On Linux or macOS, make the file executable. Rename it to `mockarty-cli` if you add it to your `PATH`. On Windows, keep the `.exe` extension.
4. Run `mockarty-cli version` to confirm the installed version.

For example, on Linux amd64, run the following in the download directory:

```bash
sha256sum mockarty-cli-linux-amd64
chmod +x mockarty-cli-linux-amd64
./mockarty-cli-linux-amd64 version
```

For SHA-256 on macOS, use `shasum -a 256` followed by the filename. In Windows PowerShell, use `Get-FileHash` with `-Algorithm SHA256`. See the [CLI user guide](https://mockarty.ru/docs/cli-user-guide) for connecting to a server.

## Установка Mockarty CLI

[README CLI](../README.md#mockarty-cli-на-русском)

1. Выберите файл для своей ОС и процессора в [опубликованном релизе CLI](https://github.com/mockarty/mockarty-cli/releases).
2. Сохраните файл и `checksums.txt` из того же релиза. Перед запуском сверьте SHA-256 файла с его строкой.
3. В Linux и macOS сделайте файл исполняемым. Если добавляете его в `PATH`, назовите его `mockarty-cli`. В Windows оставьте расширение `.exe`.
4. Выполните `mockarty-cli version`, чтобы проверить установленную версию.

Пример для Linux amd64 приведён выше. Для подсчёта SHA-256 в macOS передайте имя файла в `shasum -a 256`, а в PowerShell используйте `Get-FileHash` с параметром `-Algorithm SHA256`. Для подключения к серверу см. [руководство CLI](https://mockarty.ru/docs/cli-user-guide?lang=ru).
