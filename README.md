# Anylore Releases

Официальные релизные сборки мобильного приложения **Anylore** для Android.

## Скачивание

Все доступные версии публикуются на странице [Releases](https://github.com/anyloreapp/releases/releases).

В каждом релизе прикреплены:

- `anylore-<version>-android.apk` — установочный пакет для прямой установки на Android-устройства;
- `anylore-<version>-android.aab` — Android App Bundle для публикации в магазинах приложений;
- `SHA256SUMS.txt` — контрольные суммы SHA-256 для проверки целостности файлов.

## Проверка целостности

После скачивания файлов релиза проверьте контрольные суммы:

```bash
sha256sum -c SHA256SUMS.txt
```

На Windows (PowerShell):

```powershell
Get-FileHash .\anylore-<version>-android.apk -Algorithm SHA256
```

## Публикация

Релизные артефакты собираются и публикуются автоматически через GitHub Actions из приватного репозитория разработки.
