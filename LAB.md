# Лабораторные работы: VS Code и Git/GitHub

Проект создан на основе исходного кода преподавателя:
<https://github.com/kranonit/calculator-unit-test-example-java>

## Состав репозитория

```
.vscode/
  settings.json            — настройки рабочего пространства (Workspace)
  java-formatter.xml       — профиль форматирования Java (Eclipse formatter)
  calculator.code-snippets — пользовательские сниппеты для проекта
  extensions.json          — рекомендуемые расширения
keybindings.json           — пять пользовательских сочетаний клавиш
student/1.bak              — Java-код в файле с расширением .bak
```

## Настройки VS Code

| Параметр | Значение |
|---|---|
| Автосохранение | `onFocusChange` (при потере фокуса окном) |
| Шрифт редактора | `Consolas`, 16 px |
| Цветовая схема | `Default Dark Modern` |
| Форматирование при сохранении | включено |
| Форматтер по умолчанию | `redhat.java` (Extension Pack for Java) |
| Ассоциация `*.bak` | язык Java |

## Java-форматтер

В `.vscode/java-formatter.xml` задан профиль `LabProfile`:

- `org.eclipse.jdt.core.formatter.comment.line_length` = 100;
- `org.eclipse.jdt.core.formatter.tabulation.size` = 4;
- `org.eclipse.jdt.core.formatter.lineSplit` = 120;
- `org.eclipse.jdt.core.formatter.tabulation.char` = `space`;
- `org.eclipse.jdt.core.formatter.comment.format_line_comments` = `true`.

## Key Bindings

| Сочетание | Команда |
|---|---|
| `Ctrl+Alt+T` | `workbench.action.terminal.toggleTerminal` |
| `Ctrl+Alt+S` | `workbench.action.files.saveAll` |
| `Ctrl+Alt+F` | `editor.action.formatDocument` |
| `Ctrl+Alt+C` | `git.commit` |
| `Ctrl+Alt+E` | `workbench.view.extensions` |

## Сниппеты

- `junit-calc` — шаблон JUnit 4-теста для класса `Calculator`;
- `calc-method` — метод калькулятора с Javadoc.

## Полезные команды

```bash
git clone https://github.com/kranonit/calculator-unit-test-example-java
git init -b main
git add .
git commit -m "Initial commit"
git switch -c feature/java-snippet
git merge --no-ff feature/java-snippet
git push -u origin main
```
