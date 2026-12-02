DoorKick объясняет основы сетей, скриптинга и информационной безопасности на примерах.

**Русский** · [English](README.en.md)

## Чтение и сборка

[Открыть PDF](DoorKick_Hardcore_BLUE_COMPLETE.pdf) или [читать исходник в Markdown](DoorKick_Hardcore_COMPLETE.md).

Чтобы пересобрать PDF, выполни из корня репозитория:

```powershell
python -m pip install -r requirements.txt
python DoorKick_Hardcore_build.py
```

## Требования

Для сборки нужны Python, `reportlab`, `pypdf` и шрифты Arial, Georgia и Consolas.

## Ограничения

Сборщик ищет шрифты в `C:/Windows/Fonts`. На macOS и Linux путь к ним нужно указать в скрипте. Практические задания рассчитаны на учебные стенды.

Условия распространения указаны в [LICENSE](LICENSE).
