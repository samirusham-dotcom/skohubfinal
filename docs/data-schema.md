# Логическая схема исходных CSV

Это описание предоставленных файлов, а не физическая SQL-схема: в текущем статическом прототипе реляционная БД и ORM не используются.

| Набор | Ключевые поля | Назначение / связь |
|---|---|---|
| shifts | machine_id, shift_id | Одна запись плана на станок и смену; содержит planned_seconds, ideal_cycle_s, active_cavities, target_good |
| states | record_id; machine_id, shift_id; start, end, state | Интервалы RUN/STOP/BREAK/NO_SIGNAL; остановки только state=STOP |
| messages | record_id; machine_id, shift_id; time, message | События контроллера; присоединяются к STOP по времени события |
| notes | record_id; machine_id, shift_id; start, end, comment | Заметки мастера; присоединяются по пересечению интервалов |
| quality | machine_id, shift_id | Итоговый produced/rejected и scope |
| cycles | cycle_no; machine_id, shift_id | Детализация циклов, duration_s и produced |
| planned_breaks | machine_id, shift_id; start, end | Справочник согласованных перерывов; повторно не вычитать из planned_seconds |

Связь всех наборов: составной логический ключ `(machine_id, shift_id)`. `record_id` уникален внутри соответствующего журнала. Сообщения и заметки — свидетельства для STOP, не отдельные простои.
