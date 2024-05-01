# Технологии разработки
- Frontend: React, TS, Redux, Next.js
- Backend: Node.js, TS, ORM, PostgreSQL
***
# Разделение ролей
- Frontend: UI, логика frontend-сервера (Next.js)
- Backend: API, работа с хранилищами данных и бизнес-логика
***
# Соглашение о спринтах
- Длительность: 1 неделя
- Если задачи не закрыты, они переносятся на следующий спринт
***
# Порядок отправки изменений в репозиторий
- Вся работа с кодом ведется в [специальном репозитории](https://github.com/TeamHSE/study-platform)
- Присутствует запрет на отправку изменений в главную ветку (main) напрямую. Все изменения должны вноситься в другие ветки
- Каждая ветка создается для решения конкретной задачи
- Каждая программная функциональность должна быть протестирована исполнителем
- При завершении работы с веткой необходимо создать Pull Request (PR) на извлечение изменений в ветку выше по ветвлению с удалением ветки, в которой работа окончена

## Соглашение об именовании коммитов
Источник: [Conventional Commit Messages](https://gist.github.com/qoomon/5dfcdf8eec66a051ecd85625518cfd13)

### Хуки перед коммитом
Настроен git hook, позволяющий проверить сообщение коммита на удовлетворение следующим соглашениям.<br>
Для его включения, необходимо запустить следующую команду в корне проекта:
```
git config core.hooksPath .git-hooks
```

### Форматы

#### Стандартные
<pre>
<b><a href="#types">&lt;type&gt;</a></b></font>(<b><a href="#scopes">&lt;optional scope&gt;</a></b>): <b><a href="#description">&lt;description&gt;</a></b>
<sub>empty separator line</sub>
<b><a href="#body">&lt;optional body&gt;</a></b>
<sub>empty separator line</sub>
<b><a href="#footer">&lt;optional footer&gt;</a></b>
</pre>

#### Коммит слияния
<pre>
Merge branch '<b>&lt;branch name&gt;</b>'
</pre>
<sup>Follows default git merge message</sup>

#### Отмена (revert) коммита 
<pre>
Revert "<b>&lt;reverted commit subject line&gt;</b>"
</pre>
<sup>Follows default git revert message</sup>

#### Начальный коммит
```
init
```

#### Типы коммитов
* `feat` Добавление или удаление функциональности
* `fix` Исправление бага
* `refactor` Рефакторинг/реструктуризация кода без изменения его поведения/логики
    * `perf` Улучшение производительности
* `style` Рестилизация/форматирование кожа
* `test` Работа над тестами: добавление/удаление/изменение
* `docs` Работа с документацией
* `build` Работа с инструментами сборки: build tool, ci pipeline, dependencies, project version, ...
* `ops` Работа с операционными инструментами: infrastructure, deployment, backup, recovery, ...
* `chore` Прочие изменения: `.gitignore`, ...

#### Индикатор важных изменений
Важные изменения должны быть отмечены символом `!` перед `:` в сообщении: `feat(api)!: remove status endpoint`
* Опционально

#### Сообщение коммита
* **Обязательная** часть коммита
* Использовать **императивный** стиль, настоящее время: __"change"__, а не "changed" или "changes"
  * Думать о написании сообщения, как `This commit will...` или`This commit should...`
* Первая буква должна быть строчной
* Без точки (`.`) в конце

#### Контекст (scope)
Например: `feat(api): add endpoint` → "api" – контекст.
Добавляет информацию о контексте, в рамках которого был сделан коммит.

В нашем проекте контекстами будем называть кратко фичу, в рамках которой производится работа.
Например: при работе над аутентификацией/авторизацией: `feat(auth): add identity management`, где "auth" – контекст аутентификации/авторизации

#### Issues в сообщении
Также рекомендуется указывать номер issue, в рамках которого делается коммит.<br>
Формат написания: "#[0-9]+"<br>
Пример: `https://github.com/TeamHSE/study-platform/issues/11` – "Добавить информацию о бизнес-логике #11"<br>
Коммит: `feat(business-logic): add users models #11`

#### Примеры
* ```
  feat: add email notifications on new direct messages
  ```
* ```
  feat(shopping cart): add the amazing button
  ```
* ```
  feat!: remove ticket list endpoint

  refers to JIRA-1337

  BREAKING CHANGES: ticket enpoints no longer supports list all entites.
  ```
* ```
  fix(api): handle empty message in request body
  ```
* ```
  fix(api): fix wrong calculation of request body checksum
  ```
* ```
  fix: add missing parameter to service call

  The error occurred because of <reasons>.
  ```
* ```
  perf: decrease memory footprint for determine uniqe visitors by using HyperLogLog
  ```
* ```
  build: update dependencies
  ```
* ```
  build(release): `bump version to 1.0.0
  ```
* ```
  refactor: implement fibonacci number calculation as recursion
  ```
* ```
  style: remove empty line
  ```

## Порядок ветвления [GitFlow](https://www.atlassian.com/ru/git/tutorials/comparing-workflows/gitflow-workflow)

Разделение веток:
- main – главная ветка, в нее изменения отправляются только с помощью PR
- develop – ветка, являющаяся ответвлением от ветки main. Предназначена для проверки корректности изменений перед отправкой в main. Изменения также могут быть отправлены только с помощью PR
- Группа feature-веток – являются ответвлениями ветки develop – каждая feature-ветка относится к решению конкретной задачи добавления функционала, стиль именования: "feat/{краткое название фичи}". Разрешено ответвление от других feature-веток
- Группа fix-веток – являются ответвлениями ветки develop – каждая fix-ветка относится к решению бага. Стиль именования: "fix/{краткое название бага}"
- Группа hotfix-веток – являются ответвлениями ветки main – каждая hotfix-ветка относится к решению критической ошибки. Стиль именования: "hotfix/{краткое название бага}"
- Ветка release – создается при наступлении момента, при котором весь разработанный функционал готов к отправке в master. Ответвляется от ветки develop. Мержится в master и develop.

Последовательность действий при работе по модели гит-флоу (см. рисунок ниже):
1. Из ветки main создается ветка develop.
2. Из ветки develop создается ветка release.
3. Из ветки develop создаются ветки feature.
4. Когда работа над веткой feature завершается, она сливается в ветку develop.
5. Когда работа над веткой release завершается, она сливается с ветками develop и main.
6. Если в ветке main обнаруживается проблема, из main создается ветка hotfix.
7. Когда работа над веткой hotfix завершается, она сливается с ветками develop и main.

![git-flow](https://wac-cdn.atlassian.com/dam/jcr:cc0b526e-adb7-4d45-874e-9bcea9898b4a/04%20Hotfix%20branches.svg?cdnVersion=1539)


