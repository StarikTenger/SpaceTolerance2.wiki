# Описание
**Entity** - собирательное название для некоторых классов. Entity - компоненты, из которых собираются игровые объекты. Все entity существуют и обрабатываются независимо.
# Связанные поля в Game
* std::set<*entity*> *entities*
* *Entity*\* create_*entity*()
* void delete_*entity*()
* void process_*entity*() - если в Entity есть ф-ция step