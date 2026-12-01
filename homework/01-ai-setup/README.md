# ДЗ 01. AI-инструмент и базовые промпты для DevOps

Выбран **Continue** (расширение VS Code / VSCodium) и бесплатная локальная модель
**Ollama `llama3.1`**. Ключ и платный API не нужны. Ассистент работает с файлами
склонированного GitLab-репозитория через контекст `@file`, `@folder`, `@code`, `@diff`.

## Что лежит в папке

| Файл | Зачем |
| --- | --- |
| [`.continue/config.yaml`](.continue/config.yaml) | Модель, system prompt, контекст репозитория, слэш-команды |
| [`prompts/base_prompts.md`](prompts/base_prompts.md) | Три промпта: лог CI/CD, Dockerfile, безопасность Terraform |
| `README.md` | Установка и пример использования |

System prompt в конфиге:

> Я DevOps-инженер, работаю с Kubernetes и Terraform. Отвечай кратко и по делу.

## Установка

Проверено как схема для Linux, macOS и Windows. Нужны Git, VS Code (или VSCodium) и доступ в интернет на время загрузки модели.

### 1. Репозиторий GitLab

На gitlab.com создайте пустой проект и откройте его доступ проверяющему
(**Settings → General → Visibility → Public**, либо добавьте преподавателя в Members).

```bash
git clone git@gitlab.com:<group>/<project>.git
cd <project>
# эта папка должна оказаться по пути homework/01-ai-setup/
git add homework/01-ai-setup
git commit -m "Add homework 01: Continue config and DevOps prompts"
git push -u origin HEAD
```

Continue читает конфиг из корня открытой папки. Чтобы ассистент подхватил его,
когда в VS Code открыт весь репозиторий, а не только каталог ДЗ:

```bash
mkdir -p .continue
cp homework/01-ai-setup/.continue/config.yaml .continue/config.yaml
git add .continue/config.yaml
git commit -m "Point Continue at the DevOps assistant config"
git push
```

Файл для проверки задания всё равно остаётся в `homework/01-ai-setup/.continue/config.yaml`.

### 2. Ollama и модель

Linux:

```bash
curl -fsSL https://ollama.com/install.sh | sh
ollama pull llama3.1
ollama serve
```

macOS и Windows: установщик с <https://ollama.com/download>, затем в терминале
`ollama pull llama3.1`. Приложение само поднимает сервер на `127.0.0.1:11434`.

Проверка:

```bash
ollama list
curl -s http://127.0.0.1:11434/api/tags
```

В списке должна быть `llama3.1`.

### 3. Continue

1. Откройте клон репозитория в VS Code: **File → Open Folder**.
2. Extensions → найдите **Continue** (`Continue.continue`) → Install.
3. Перезагрузите окно, если расширение попросит.
4. Убедитесь, что в чате Continue выбрана модель **Llama 3.1 (Ollama)**.
   Если чат пустой по моделям, команда палитры: `Continue: Open config.yaml`
   и проверьте, что открылся конфиг этого репозитория, а не чужой пользовательский.

Секретов в конфиге нет: локальный Ollama без API-ключа.

## Пример использования

Ниже один сквозной пример на каждый промпт. Полные тексты — в
[`prompts/base_prompts.md`](prompts/base_prompts.md). В чате Continue можно
вызвать `/explain-ci`, `/dockerfile` или `/tf-security` и следом вставить данные.

### Ошибка в логе CI

В чат Continue вставьте промпт №1 и такой фрагмент вместо `{{log}}`
(остальные плейсхолдеры заполните именем проекта и job):

```text
$ docker build -t "$CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA" .
failed to solve: failed to read dockerfile: open Dockerfile: no such file or directory
ERROR: Job failed: exit code 1
```

Ожидаемое поведение ассистента: причина в том, что шаг сборки запущен не из каталога с Dockerfile (или файл не попал в репозиторий), а не «сломался Docker». В правке — путь контекста в `.gitlab-ci.yml` или добавление файла. Заглушку `allow_failure: true` предлагать не должен.

Тот же сценарий из терминала репозитория, если хотите скормить хвост job:

```bash
# в чате Continue: /explain-ci и затем @terminal
```

### Dockerfile

Промпт №2 или `/dockerfile` с входом:

```text
Язык: python 3.12
Команда: python app.py
Порт: 8080
Зависимости: requirements.txt
Системные пакеты: нет
```

В ответе должен быть один Dockerfile без `latest` и без root, плюс `.dockerignore`
и команды `docker build` / `docker run`. Образ можно собрать локально:

```bash
docker build -t app:local .
docker run --rm -p 8080:8080 app:local
```

### Terraform

Положите `*.tf` в репозиторий, в чате: `/tf-security` и `@folder` на каталог
с конфигурацией (или вставьте файл в промпт №3 вместо `{{terraform}}`).

Имеет смысл прогнать то же ревью отдельным сканером и сравнить с ответом модели:

```bash
terraform validate
docker run --rm -v "$PWD":/src -w /src aquasec/tfsec .
```

## Связка с GitLab

Инструмент подключён к репозиторию так:

- репозиторий клонируется с GitLab, VS Code открывает этот каталог;
- Continue берёт `.continue/config.yaml` из корня workspace;
- `@file`, `@folder`, `@diff` читают файлы проекта (`.gitlab-ci.yml`, `*.tf`, Dockerfile);
- `@terminal` подхватывает вывод `gitlab-ci-local`, `terraform validate`, `docker build`.

Отдельный токен GitLab не требуется: модель не ходит в API GitLab, она видит
локальную копию. Так и задумано для бесплатного контура без передачи кода наружу.

Перед отправкой ссылки откройте в браузере (в приватном окне, без своего логина):

- `.../homework/01-ai-setup/README.md`
- `.../homework/01-ai-setup/prompts/base_prompts.md`
- `.../homework/01-ai-setup/.continue/config.yaml`

Все три должны открываться без 404. GitLab показывает каталоги с точкой
в дереве файлов, отдельно включать скрытые файлы не нужно.
