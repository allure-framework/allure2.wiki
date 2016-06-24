# Allure Report

## Features
### Дерево тестов
 * Делаем навигацию по группам в рамках одного таба
 * Минимум информации о группах
 * Возможность простой задачи правил группировки в плагинах

В целом, большая часть работы тут сделана, надо пофиксить баги с pie у групп. Обязательно доделать до M1

### Дополнительная информация для групп
 * Возможность прочитать информацию про группы из результатов (pluggable)
 * Интеграция с pluginApi:
```java
@Inject
@Named("suite")
Map<String, TestGroup> suites; // suiteName -> suiteInfo
```
 * Добавить интеграцию с деревом. Хочется иметь возможность показывать доп. информацию про группы в дереве (скорей всего отдельной плашкой)

### Перезапуски
 * test parameters
 * test environment 
 * realtime generation + server
 * group info (e.g. add description to story)
 * plugins api (generator + face)