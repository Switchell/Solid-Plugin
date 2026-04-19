# Пакет `solid_plugin`

Код моста будет здесь. Сейчас — только версия пакета; COM и FastAPI подключаются на этапе разработки по `docs/Продолжение_и_ресурсы.md`.

Запуск интерпретатора с учётом пакета из исходников:

```powershell
$env:PYTHONPATH = "src"
python -c "import solid_plugin; print(solid_plugin.__version__)"
```
