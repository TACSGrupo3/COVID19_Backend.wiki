**Link:** https://t.me/botcovid19bot

### Funciones hasta entrega 3:
* Consultar los últimos valores por país relacionados al covid-19 
* Consultar los últimos valores por lista de países relacionados al covid-19 
* Consultar los países que integran las listas de un usuario

## Realizar pruebas sobre el bot

1. Se debe agregar a un usuario registrado en nuestra app, el número de usuario(ID) de telegram
   ¿Como obtenerlo?
   Se debe usar el bot https://t.me/userinfobot, que al inicializarlo devolverá la información de su usuario,
   siendo el primer dato el id que debe usar.
2. Se debe modificar el usuario a través del endpoint {{base_url}}/users, enviándole en el atributo      
"telegram_chat_id" del body, el id obtenido en el punto anterior.

Con su id de telegram registrado en su usuario de la app, le será posible acceder a las funcionalidades del bot

