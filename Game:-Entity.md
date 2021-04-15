# Описание
**Entity** - собирательное название для некоторых классов. Entity - компоненты, из которых собираются игровые объекты. Все entity существуют и обрабатываются независимо.
# Связанные поля в Game
* `std::set<Entity> entities`
* `Entity* create_entity()`
* `void delete_entity*()`
* `void process_entity*()` - если в Entity есть ф-ция step
* `clear()` - Добавить туда удаление Entity