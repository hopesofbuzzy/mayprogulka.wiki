# Use-case сценарии и покрытие тестами

> Источник сценария: [`contracts/use_case.drawio`](https://github.com/hopesofbuzzy/mayprogulka/blob/main/contracts/use_case.drawio)
> (актёры: Пользователь → Участник → registrar → typist → marker).
> Шаги диаграммы разложены на **удачные**, **дополнительные** и **ошибочные**
> сценарии; для каждого указано поведение API и покрывающие тесты.
> Трассировка на требования — «[[Реализация User story]]», поведение API —
> «[[API контракт]]».
>
> Прогон: `uv run python -m unittest discover -s tests` — **116 тестов, OK**
> (1 expected failure). Обозначения: ✅ покрыто · 🟡 вне бэкенда
> (фронтенд / OCR-сервис / физический процесс) · ❌ не реализовано.

---

## UC-1. Войти в аккаунт (Пользователь)

**Удачный сценарий**

| Сценарий | API | Тест | Статус |
|---|---|---|---|
| Регистрация → вход → профиль | `POST /auth/register`, `POST /auth/login`, `GET /auth/me` | `test_register_login_and_me` | ✅ |

**Дополнительные сценарии**

| Сценарий | Где | Тест | Статус |
|---|---|---|---|
| Редирект по роли после входа (`ROLE_HOME`) | `api_config.js` (фронтенд) | — | 🟡 |

**Ошибочные сценарии**

| Сценарий | API | Тест | Статус |
|---|---|---|---|
| Неверный логин или пароль → 401 | `POST /auth/login` | `test_login_rejects_bad_credentials` | ✅ |
| Повторная регистрация с занятым email → 400 | `POST /auth/register` | `test_register_rejects_duplicates` | ✅ |
| Пароль короче минимального → 422 | `POST /auth/register` | `test_register_validates_password_length` | ✅ |
| Заблокированный аккаунт не получает токен → 401 | `POST /auth/login` | `test_login_rejects_blocked_account` | ✅ |
| Запрос с битым/просроченным токеном → 401 | `GET /auth/me` | `test_me_requires_valid_token` | ✅ |

Вход через соцсети — ❌ не реализовано (наименьший приоритет).

---

## UC-2. Создать участника (Пользователь)

**Удачный сценарий**

| Сценарий | API | Тест | Статус |
|---|---|---|---|
| Семья одним запросом: уникальные `form_id`, список «моих» участников | `POST /participants/register`, `GET /participants/my` | `test_register_family_in_one_request` | ✅ |

**Дополнительные сценарии**

| Сценарий | API | Тест | Статус |
|---|---|---|---|
| Оплата участия (в диаграмме узла нет — п. 3 user story) | `POST /participants/{id}/pay` | `test_pay_flow` | ✅ (стуб без шлюза) |
| PDF-ссылка после оплаты строится из `form_id` | `POST /participants/{id}/pay` | `test_pay_flow` | 🟡 файла за ссылкой нет |
| Просмотр карточки участника | `GET /participants/{id}` | `test_participant_card_visibility` | ✅ |
| Фото/исходник маршрута в кабинете | `POST /routes/{id}/map` | `test_route_map_upload` | ✅ |

**Ошибочные сценарии**

| Сценарий | API | Тест | Статус |
|---|---|---|---|
| Неверный пол → 422 | `POST /participants/register` | `test_register_rejects_invalid_gender_and_unknown_route` | ✅ |
| Несуществующий маршрут → 404 | `POST /participants/register` | `test_register_rejects_invalid_gender_and_unknown_route` | ✅ |
| Регистрация на неактивный (архивный) маршрут → 400 | `POST /participants/register` | `test_register_rejects_inactive_route` | ✅ |
| Повторная оплата → 400 «Участие уже оплачено» | `POST /participants/{id}/pay` | `test_pay_flow` | ✅ |
| Оплата/правка чужой записи → 403 | `POST /participants/{id}/pay`, `PUT /participants/{id}` | `test_pay_and_update_are_owner_or_admin_only` | ✅ |
| Правка своей анкеты после старта → 409 | `PUT /participants/{id}` | `test_update_after_start_returns_conflict` | ✅ |

---

## UC-3. Отметиться у registrar — отдать анкету, получить карту (Участник)

Шаги диаграммы: «Отсканировать анкету участника» → «Взять карту и наклеить
штрихкод на анкету и саму карту» → «Забрать анкету, выдать карту».

**Удачный сценарий**

| Сценарий | API | Тест | Статус |
|---|---|---|---|
| Поиск анкеты по номеру/ФИО/телефону/email | `GET /registrar/search` | `test_search_by_fields` | ✅ |
| Просмотр анкеты по `form_id` (маршрут, карта) | `GET /registrar/forms/{form_id}` | `test_get_form_by_form_id` | ✅ |
| Выдача карты: старт участника, `barcode` в ответе | `POST /registrar/issue-card` | `test_issue_card_flow`, `test_issue_card_returns_bound_barcode` | ✅ |

**Дополнительные сценарии**

| Сценарий | API | Тест | Статус |
|---|---|---|---|
| Выпуск карт-стикеров (штучно и пачкой) | `POST /admin/maps(/batch)` | `test_admin_maps_create_rules` | ✅ |
| Повторная выдача уже стартовавшему — идемпотентно | `POST /registrar/issue-card` | `test_issue_card_flow` (`already_started`) | ✅ |
| Поиск карты по штрихкоду (в т.ч. видно, что это заглушка) | `GET /admin/maps/{barcode}` | `test_scan_unlinked_map_creates_stub`, `test_fill_stub_directly_by_barcode` | ✅ |
| Наклейка стикера на анкету и карту | физический процесс | — | 🟡 вне ИТ |

**Ошибочные сценарии**

| Сценарий | API | Тест | Статус |
|---|---|---|---|
| Участие не оплачено → выдача карты запрещена, 409 | `POST /registrar/issue-card` | `test_issue_card_flow` | ✅ |
| Неизвестная анкета → 404 | `POST /registrar/issue-card` | `test_issue_card_flow` | ✅ |
| Доступ только registrar/admin (+organizer) → 403 | вся группа | `test_registrar_endpoints_are_role_guarded` | ✅ |

---

## UC-4. Сопоставление номера анкеты и номера карты (typist)

Шаги диаграммы: «Скан штрихкода карты» → «Скан штрихкода анкеты» →
«Сопоставление в бд по кнопке». Ветка письменной анкеты: «OCR письменной
анкеты» → «Скан карты (у письменной анкеты ещё нет своего кода)» →
«Добавление участника в БД, сопоставление участника и его карты на лету».

**Удачный сценарий**

| Сценарий | API | Тест | Статус |
|---|---|---|---|
| Сопоставление barcode ↔ form_id | `POST /typist/match` | `test_match_map_to_form` | ✅ |
| Список непривязанных карт | `GET /typist/unlinked` | `test_match_map_to_form` | ✅ |
| Ввод бумажной анкеты (сразу `paid`, не старт) | `POST /typist/paper-form` | `test_paper_form_created_paid` | ✅ |

**Дополнительные сценарии**

| Сценарий | API | Тест | Статус |
|---|---|---|---|
| OCR-распознавание бумажной анкеты (подсказка на станции) | OCR-сервис, `POST /ocr/recognize` | 19 pytest в ветке `feature/ai-ocr-model` | 🟡 отдельный сервис |
| OCR недоступен/ошибка → ручной ввод не блокируется | фронтенд `typist_ocr.js` | — | 🟡 |
| **Карта уже отсканирована (заглушка): заполнение по `barcode`** | `POST /typist/paper-form` + `barcode` | `test_fill_stub_directly_by_barcode`, `test_fill_after_finish_writes_history`, `test_fill_rejects_invalid_barcode_states` | ✅ |
| **Заглушка сливается с ранее введённой анкетой** | `POST /typist/match` | `test_merge_transfers_passes_map_and_history`, `test_merge_preserves_registrar_start`, `test_merge_transfers_start_evidence_without_start_scan` | ✅ |
| Скан непривязанной карты на КП создал заглушку — отметки не потерялись | `POST /scans(/batch, /upload-file)` | `test_scan_unlinked_map_creates_stub`, `test_batch_and_file_create_stubs`, `test_stub_counts_as_started_when_first_seen_mid_route` | ✅ |
| Правка анкеты до старта | `PUT /typist/paper-form/{id}` | `test_paper_form_can_be_edited_before_start` | ✅ |

**Ошибочные сценарии**

| Сценарий | API | Тест | Статус |
|---|---|---|---|
| Карта привязана к другому участнику (не заглушке) → 400 | `POST /typist/match` | `test_merge_validates_form_and_existing_map` | ✅ |
| У участника анкеты уже есть карта → 409 | `POST /typist/match` | `test_merge_validates_form_and_existing_map` | ✅ |
| Неизвестный `form_id` → 404 | `POST /typist/match` | `test_merge_validates_form_and_existing_map` | ✅ |
| Заполнение заглушки: карта не найдена → 404 | `POST /typist/paper-form` | `test_fill_rejects_invalid_barcode_states` | ✅ |
| Заполнение заглушки: карта не привязана → 400 | `POST /typist/paper-form` | `test_fill_rejects_invalid_barcode_states` | ✅ |
| Заполнение заглушки: маршрут анкеты ≠ маршрут заглушки → 400 | `POST /typist/paper-form` | `test_fill_rejects_invalid_barcode_states` | ✅ |
| Правка анкеты после старта → 409 | `PUT /typist/paper-form/{id}` | `test_paper_form_update_before_start_and_frozen_after` | ✅ |

---

## UC-5. Посетить КП — отметка о прохождении (marker / участник)

Шаги диаграммы: «Посетить КП-1»; маркер — «Скан штрихкода карты участника
и отправка отметки прохода КП»; участник — «Самостоятельно просканировать
штрихкод КП и отметиться».

**Удачный сценарий**

| Сценарий | API | Тест | Статус |
|---|---|---|---|
| Одиночный скан: отметка, имя участника, позиция | `POST /scans` | `test_single_scan_flow` | ✅ |
| Пачка с временем устройства (офлайн-синк, мобильное) | `POST /scans/batch` | `test_batch_scan` | ✅ |
| Загрузка текстового файла штрихкодов | `POST /scans/upload-file` | `test_upload_file` | ✅ |
| Самоотметка участника по QR-коду КП | `POST /scans/self` | `test_self_scan_flow` | ✅ |
| Назначение маркёров на КП | `GET /marker/checkpoints`, `/organizer/checkpoints/{id}/assign` | `test_assign_checkpoint_to_marker`, `test_markers_list_with_counts`, `test_assignments_replace_and_errors`, `test_single_assign_endpoints` | ✅ |

**Дополнительные сценарии**

| Сценарий | API | Тест | Статус |
|---|---|---|---|
| Скан непривязанной карты → заглушка, отметка не теряется | `POST /scans(/batch)` | `test_scan_unlinked_map_creates_stub`, `test_stub_counts_as_started_when_first_seen_mid_route` | ✅ |
| Заглушка видна организатору в статистике и списках | `GET /organizer/stats`, `/organizer/participants` | `test_organizer_sees_stub` | ✅ |
| Заглушка на промежуточном КП — старт с первого наблюдения | `POST /scans/batch` | `test_stub_counts_as_started_when_first_seen_mid_route` | ✅ |
| Финиш заглушки без записи истории (личности нет) | `POST /scans` | `test_stub_finish_does_not_write_history` | ✅ |

**Ошибочные сценарии**

| Сценарий | API | Тест | Статус |
|---|---|---|---|
| Несуществующий штрихкод → 404 | `POST /scans` | `test_single_scan_flow`, `test_unknown_barcode_still_not_found` | ✅ |
| КП не назначен маркёру → 403 | `POST /scans` | `test_single_scan_flow` | ✅ |
| Пачка на неназначенном КП целиком → 403 | `POST /scans/batch` | `test_batch_scan` | ✅ |
| Участник другого маршрута → 400 | `POST /scans` | `test_single_scan_flow` | ✅ |
| Повторный скан того же КП → `already_passed` | `POST /scans` | `test_single_scan_flow` | ✅ |
| Сканирует обычный пользователь → 403 | `POST /scans` | `test_single_scan_flow` | ✅ |
| Self-scan: чужая запись → 403 | `POST /scans/self` | `test_self_scan_flow` | ✅ |
| Self-scan: до старта отметка запрещена → 409 | `POST /scans/self` | `test_self_scan_flow` | ✅ |
| Self-scan: несколько участников без уточнения → 400 | `POST /scans/self` | `test_self_scan_requires_participant_id` | ✅ |

---

## UC-6. Финиш и история участий (Участник / Пользователь)

Финишный КП — максимум позиций маршрута (в диаграмме не выделен отдельным
узлом; п. 9 user story).

**Удачный сценарий**

| Сценарий | API | Тест | Статус |
|---|---|---|---|
| Финиш → `has_finished`, запись истории с личностью | `POST /scans` (финишный КП) | `test_finish_creates_history_record`, `test_finish_record_is_idempotent` | ✅ |
| История участий кабинета: прошлые годы + текущая | `GET /participants/history` | `test_participation_history.py` — 21 тест (фильтры, пагинация, сортировка, привязка по личности) | ✅ |
| История заглушки появляется после заполнения/слияния | `POST /typist/paper-form`, `/typist/match` | `test_fill_after_finish_writes_history`, `test_merge_transfers_passes_map_and_history` | ✅ |

**Дополнительные сценарии**

| Сценарий | API | Тест | Статус |
|---|---|---|---|
| Импорт участий прошлых лет (JSON и файл), идемпотентно | `POST /admin/participation-history/import(/-file)` | `test_import_old_service_history_and_idempotency`, `test_import_dedup_within_batch`, `test_unlinked_import_is_shown_by_email` | ✅ |
| Привязка записей к кабинету по личности и контактам | `GET /participants/history` | `test_family_shared_contacts_same_route_not_deduped`, `test_homonym_with_shared_phone_is_hidden`, `test_identity_match_without_contacts` | ✅ |
| Записи изолированы между кабинетами | `GET /participants/history` | `test_records_are_isolated_between_accounts` | ✅ |

**Ошибочные сценарии**

| Сценарий | API | Тест | Статус |
|---|---|---|---|
| Импорт без `surname`/`name` → ошибка записи | `POST /admin/participation-history/import` | `test_import_requires_person_fields` | ✅ |
| Импорт участия текущего года → ошибка | `POST /admin/participation-history/import` | `test_import_rejects_current_year` | ✅ |
| Ошибка одной записи не прерывает пакет | `POST /admin/participation-history/import` | `test_import_reports_errors_and_keeps_batch` | ✅ |

---

## UC-7. Непрерывная статистика (организатор)

В диаграмме узла нет — п. 10 user story.

**Удачный сценарий**

| Сценарий | API | Тест | Статус |
|---|---|---|---|
| Totals: зарегистрированы / оплатили / стартовали / финишировали / на маршруте + разбивка по маршрутам и КП | `GET /organizer/stats` | `test_stats_totals_and_breakdown` | ✅ |
| Заглушки учитываются в «стартовали»/«на маршруте» | `GET /organizer/stats` | `test_organizer_sees_stub`, `test_stub_counts_as_started_when_first_seen_mid_route` | ✅ |

**Дополнительные и ошибочные сценарии**

| Сценарий | API | Тест | Статус |
|---|---|---|---|
| Фильтры статистики и списка участников (вкл. `is_stub`) | `GET /organizer/stats`, `/organizer/participants` | `test_stats_filters`, `test_participants_list_filters` | ✅ |
| Доступ только organizer/admin → 403 | `GET /organizer/stats` | `test_stats_requires_organizer_role` | ✅ |

---

## Сводка покрытия

- Все узлы диаграммы use case разложены на сценарии; **каждый ошибочный
  сценарий имеет покрывающий тест** — новых щелей при построении матрицы
  не найдено.
- Роли и права каждого эндпоинта дополнительно закреплены матрицей
  (`test_rbac_matrix.py`, 12 тестов) и соответствием OpenAPI-контракту.
- Статистика: **116 тестов, OK** (1 expected failure — регистронезависимый
  поиск кириллицы, см. «[[Реализация User story]]», раздел «Покрытие тестами»).

**Вне бэкенд-тестов (осознанно):**

| Область | Почему |
|---|---|
| OCR-сервис (`POST /ocr/recognize`) | Отдельный сервис/ветка, свои 19 pytest |
| Страницы станций (`typist_station.html` и др.), редирект по роли | Фронтенд; тестируются их бэкенд-API и роли |
| Физические шаги (наклейка стикера, передача анкет) | Вне ИТ |
| Платёжный шлюз, PDF, email, соцсети, GPS | Не реализованы (см. «Приоритетные доработки» в «Реализация User story») |
