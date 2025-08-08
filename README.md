# PhotoWipe

Tinder‑свайпы для чистки фотоплёнки по месяцам (iOS 16+). Проект собирается на GitHub Actions без мака.

## Как использовать
1. Создай пустой репозиторий и загрузите этот архив.
2. Открой вкладку **Actions** → дождись успешной сборки job `build-simulator`.
3. Артефакты (`PhotoWipe.app.zip`) появятся в конце job.

## Что внутри
- SwiftUI, Photos.framework
- Фильтр по месяцу/году, случайная выдача
- Свайпы: вправо — оставить, влево — пометить на удаление
- Подтверждение и батч‑удаление

## Локальный запуск (если есть Xcode)
```bash
brew install xcodegen
xcodegen generate
open PhotoWipe.xcodeproj
```
