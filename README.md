<div align="center">

<a href="https://hexlet.io/?utm_source=github&utm_medium=link&utm_campaign=hexlet-test-python">
    <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Hexlet/brand-assets/master/images/svg/hexlet_wordmark_white_rus.svg">
        <img src="https://raw.githubusercontent.com/Hexlet/brand-assets/master/images/svg/hexlet_wordmark_primary_rus.svg" alt="Хекслет" height="64">
    </picture>
</a>

# hexlet-test

[![Tests](https://github.com/hexlet-components/hexlet-test-python/actions/workflows/test.yml/badge.svg)](https://github.com/hexlet-components/hexlet-test-python/actions/workflows/test.yml)
[![Check](https://github.com/hexlet-components/hexlet-test-python/actions/workflows/check.yml/badge.svg)](https://github.com/hexlet-components/hexlet-test-python/actions/workflows/check.yml)

</div>

Проект создаёт и поддерживает команда [Хекслета](https://hexlet.io/?utm_source=github&utm_medium=link&utm_campaign=hexlet-test-python), образовательного проекта.

Pytest-утилита для тестирования упражнений на Hexlet. Предоставляет функцию `expect_output`, которая запускает решение студента и проверяет его вывод в stdout.

## Установка

```toml
# pyproject.toml упражнения
dependencies = [
  "hexlet-test @ git+https://github.com/hexlet-components/hexlet-test-python.git"
]
```

## Использование

### Проверка точного вывода

```python
# test_code.py
from hexlet.test import expect_output


def test(capsys):
    expect_output(capsys, "Hello, World!")
```

Функция импортирует `index.py` из директории упражнения, захватывает stdout и сравнивает с ожидаемым значением.

### Проверка многострочного вывода

```python
def test(capsys):
    expect_output(capsys, "line one\nline two\nline three")
```

### Проверка через функцию-валидатор

Если логика проверки сложнее точного совпадения, можно передать функцию:

```python
def test(capsys):
    def check(actual):
        assert "error" not in actual.lower()
        assert len(actual) > 0

    expect_output(capsys, check)
```

## Структура упражнения

```text
exercise/
├── index.py        ← решение студента (импортируется автоматически)
└── test_code.py    ← тест с expect_output
```
