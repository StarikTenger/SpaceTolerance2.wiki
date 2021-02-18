# Библиотека Game
## Классы
* Game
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

## Engine
Класс двигателя, имеет доступ к Command_Module и Body, реагирует на комманды, прикладывает силу
```c++
void step();
```

## 
