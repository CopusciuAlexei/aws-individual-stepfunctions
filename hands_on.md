# Hands-on: AWS Step Functions — проверка данных капсулы TimeCapsule

## Цель

Создать в AWS Step Functions небольшую машину состояний `ind-timecapsule-check`, которая проверяет данные капсулы времени: если во входном JSON есть поля `message` и `openDate`, выполнение завершается успешно, если чего-то не хватает, выполнение завершается ошибкой `InvalidCapsule`. Заодно посмотреть, как сервис ведёт себя при неверных входных данных, и сколько это стоит.

Время выполнения: около 20 минут. Стоимость: $0 (практика укладывается в бесплатный уровень Step Functions).

## Что нужно перед началом

- Аккаунт AWS и IAM-пользователь, у которого есть права работать со Step Functions и создавать IAM-роли.
- Регион **Europe (Frankfurt) eu-central-1** (проверь в правом верхнем углу консоли).
- Включённый бюджет ZeroSpend из ЛР2.
- Ключи доступа не нужны: всё делается в консоли, а сама машина состояний получает права через сервисную IAM-роль, которую создаёт консоль. Ни в коде, ни в репозитории секретов нет.

Правила именования для этой работы: ресурсы называются с префиксом `ind-`, у каждого ресурса есть тег `Lab` = `individual`.

## Шаги

### Шаг 1. Открыть Step Functions

1. Войди в консоль AWS и выбери регион Europe (Frankfurt).
2. В строке поиска набери **Step Functions** и открой сервис.
3. Нажми **Create state machine**, выбери шаблон **Blank** и нажми **Select**.

### Шаг 2. Вставить определение машины состояний

1. В редакторе справа в блоке **State machine query language** выбери **JSONPath**.
2. Слева вверху переключись на вкладку **Code**.
3. Удали содержимое окна и вставь определение:

```json
{
  "Comment": "Проверка данных капсулы TimeCapsule",
  "QueryLanguage": "JSONPath",
  "StartAt": "CheckInput",
  "States": {
    "CheckInput": {
      "Type": "Choice",
      "Choices": [
        {
          "And": [
            { "Variable": "$.message", "IsPresent": true },
            { "Variable": "$.openDate", "IsPresent": true }
          ],
          "Next": "Accepted"
        }
      ],
      "Default": "Rejected"
    },
    "Accepted": {
      "Type": "Pass",
      "Result": { "status": "OK" },
      "End": true
    },
    "Rejected": {
      "Type": "Fail",
      "Error": "InvalidCapsule",
      "Cause": "Нет поля message или openDate"
    }
  }
}
```

4. Проверь, что справа на схеме появились три блока: `CheckInput` (Choice), `Accepted` (Pass) и `Rejected` (Fail).

![Скриншот 1 — редактор с кодом и схемой](screenshots/01-editor.png)

### Шаг 3. Настроить и создать

1. Слева вверху открой вкладку **Config**.
2. Заполни:
   - **Name:** `ind-timecapsule-check`
   - **Type:** Standard
   - **Permissions:** Create new role (консоль сама создаст роль `StepFunctions-ind-timecapsule-check-role-...`)
   - **Tags:** `Lab` = `individual`, а также `Owner` = твоё имя пользователя и `Project` = `timecapsule`
3. Нажми **Create**. Если консоль спросит про создание роли, подтверди.
4. Дождись сообщения **State machine successfully created**.

![Скриншот 2 — машина состояний создана](screenshots/02-created.png)

### Шаг 4. Запуск с правильными данными (главная возможность сервиса)

1. Нажми **Start execution**.
2. В поле Input вставь:

```json
{
  "message": "Привет из будущего",
  "openDate": "2030-01-01"
}
```

3. Нажми **Start execution** и дождись статуса **Succeeded**.

Ожидаемый результат: статус `Succeeded`, на схеме зелёным подсвечен путь `CheckInput` → `Accepted`, в поле State transitions стоит число 4.

![Скриншот 3 — успешное выполнение](screenshots/03-succeeded.png)

### Шаг 5. Проверка «что будет, если»: неверные входные данные

1. Вернись на страницу машины и нажми **Start execution** (или **New execution** на странице запуска).
2. В поле Input вставь данные без поля `openDate`:

```json
{
  "message": "Привет из будущего"
}
```

3. Нажми **Start execution**.
4. На схеме нажми на красный блок **Rejected** и посмотри вкладку **Input/Output**.

Ожидаемый результат: статус `Failed`, ошибка `InvalidCapsule`, причина «Нет поля message или openDate». Так и задумано. Условие в `CheckInput` не выполнилось (нет `$.openDate`), поэтому сработала ветка `Default`, которая ведёт в состояние `Fail`.

![Скриншот 4 — ошибка InvalidCapsule в состоянии Rejected](screenshots/04-failed.png)

### Шаг 6. Посмотреть историю запусков и теги

1. Открой страницу машины `ind-timecapsule-check`, вкладка **Executions**: в списке два запуска, один `Succeeded`, один `Failed`.
2. Открой вкладку **Tags** и убедись, что есть `Lab` = `individual`.

![Скриншот 5 — список запусков](screenshots/05-executions.png)

![Скриншот 6 — теги ресурса](screenshots/06-tags.png)

## Проверка результата

| Что проверить | Ожидаемый результат |
|---|---|
| Запуск с полями `message` и `openDate` | Статус `Succeeded`, путь через `Accepted`, 4 перехода |
| Запуск без поля `openDate` | Статус `Failed`, ошибка `InvalidCapsule` |
| Теги машины | Есть `Lab` = `individual` |
| Стоимость | 2 запуска × 4 перехода = 8 переходов, это меньше бесплатных 4 000 в месяц, итого $0 |

## Удаление ресурсов

Почасовых ресурсов здесь нет, но по правилам работы всё нужно удалить.

1. В Step Functions открой **State machines**, выбери `ind-timecapsule-check`, нажми **Delete** и подтверди.
2. Открой IAM → **Roles**, найди роль `StepFunctions-ind-timecapsule-check-role-...`, выбери её, нажми **Delete** и подтверди.
3. Проверь, что список State machines пуст, а роли в списке IAM больше нет.

![Скриншот 7 — удаление машины состояний](screenshots/07-delete-machine.png)

![Скриншот 8 — удаление IAM-роли](screenshots/08-delete-role.png)
