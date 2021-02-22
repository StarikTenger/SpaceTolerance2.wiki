# Библиотека Game
## Классы
* Game
* Player
* Ship
* Command_Module
* Engine

## Game
Основной класс, содержит все объекты осуществляет их взаимодействие

***

```c++
void apply_command(int id, int command, int val);
```
Взаимодействует с модулем управления

***

```c++
void step(float dt);
```
Должна выполняться каждый тик

## Player
Содержит поля:
* `id` Id игрока (_Методы:_ `int get_id()`, `void set_id(int id_)`)
* `color` цвет никнейма игрока (_Методы:_ `sf::Color get_color()`, `void set_color(sf::Color color_)`)
* `name` имя игрока (_Методы:_ `std::string get_name()`, `void set_name(std::string name_)`)

## Ship
Класс корабля, объединяет все его параметры

## Engine
Класс двигателя, имеет доступ к Command_Module и Body, реагирует на команды, прикладывает силу
```c++
void step();
```

## Command_Module
В нём хранятся активные команды
