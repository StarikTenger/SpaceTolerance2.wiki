# Class Client_Network
> ## Инициализация
> > При создании объекта его свойства идут в следующем порядке:  
1.`string serverIP_` IP адрес сервера (_default: "localhost"_)  
2.`int port_` порт, на который отправляются сообщения (_default: 8001_)  
3.`int id_` id игрока (_default: 1_)  
4.`string name` имя игрока (_default: "UnknownPlayer"_)  
> ## Set методы
> > * `void set_server(string serverIP_)` установить новый IP адрес сервера (_default: "localhost"_)  
> > * `void set_port(int port_)` установить новый порт, на который отправляются сообщения (_default: 8001_)  
> > * `void set_id(int id_)` установить новый id игрока (_default: 1_)
> > * `void set_name(string name_)` установить новое имя игрока (_default: "UnknownPlayer"_)
> ## Get методы
> > * `string get_server()` получить IP адрес сервера  
> > * `int get_port()` получить порт, на который отправляются сообщения  
> > * `int get_id()` получить id игрока 
> > * `string get_name()` получить имя игрока 
> ## Send & Receive
> > * `void send(string data)` послать сообщение на сервер в формате "PlayerId LocalTime PlayerName #data"
> > * `string receive()` получить последнее сообщение с сервера
