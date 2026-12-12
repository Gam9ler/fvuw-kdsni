# Папка student

Здесь находится файл `1.bak` с Java-кодом. Расширение `.bak` не относится
к Java, поэтому в `.vscode/settings.json` добавлена ассоциация:

```json
"files.associations": {
    "*.bak": "java"
}
```

Благодаря этому VS Code включает подсветку синтаксиса Java и показывает
в строке состояния язык `Java`. Дополнительно язык можно переключить
вручную: `Ctrl+Shift+P` → `Change Language Mode` → `Java`.

В файле есть комментарии `TODO:`, `FIXME:` и `NOTE:` — они подсвечиваются
расширением **TODO Highlight**.
