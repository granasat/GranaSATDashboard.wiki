GranaSATDashboard es una aplicación basada en web para el control de tierra de todas las funcionalidades del hardware en [Granasat Groundstation](https://www.google.es/maps/place/GranaSAT+Ground+Station/@37.1796896,-3.6116633,17z/data=!3m1!4b1!4m5!3m4!1s0xd71fced18da0211:0xeb4b7c477bd0f6cd!8m2!3d37.1796896!4d-3.6094746?dcr=0) con el propósito de controlar la telemetría y el telecontrol de los satélites de forma remota.

Las principales funciones del dashboard son:
* Programar pases en sus diferentes transpondedores
* Mover rotores manualmente
* Controlar transceptor Icom9100 manualmente
* Escuchar audio del transceptor en remoto
* Ver los próximos pases sobre la Ground de los satélites añadidos al sistema.
* Visualizar satélites en directo desde el tracking
* Añadir satélites de un amplio catálogo
* Manejar usuarios registrados
* Ver la información de los satélites en el sistema
* Descargar grabaciones
* Envío y recepción de paquetes AX25 con Direwolf

Además cuenta con una vista TreeView donde se pueden modificar la mayor parte de las configuraciones de config.json, así como otras funciones tales como ver el log, mover antenas, cambiar frecuencia, etc.

## Descripción rápida

Lo primero que nos encontramos al entrar en el Dashboard son los pases que hay actualmente programados, y la opción de iniciar sesión.

![Primera vista Dashboard](https://github.com/granasat/GranaSATDashboard/blob/master/static/images/wiki/GranaSAT1.png?raw=true)

Cuando iniciemos sesión el número de pestañas aumentará (dependiendo de el número de permisos que tenga el usuario) y podremos acceder a más opciones.

![Vista dashboard](https://github.com/granasat/GranaSATDashboard/blob/master/static/images/wiki/GranaSAT2.png?raw=true)

Las diferentes pestañas son:
* Rotors: Para mover los rotores manualmente.
* Transceiver: Para controlar el transceptor manualmente.
* Terminal: Un "Terminal" con una serie de herramientas para controlar el sistema, enviando paquetes codificados en AX25 y recibiendo y decodificándolos con Direwolf.
* Passes: Los pases de los satélites añadidos al sistema que pasan por la Ground. Se puede ver un polar graph de por donde pasa el satélite y programar el pase en el transpondedor que el usuario elija.
* Management: Para administrar los permisos de los usuarios registrados.
* Satellites: Desde aquí se podrá añadir, editar y ver la información de los satélites de la base de datos. Cuando añades un satélite te da la opción de importarlo de una base de datos externa con un amplio abanico de satellites.
* Recordings: Para descargar los pases que han sido previamente grabados.
* Tracking: Para visualizar en vivo los satélites de la base de datos 
* Account > Configuration: TreeView donde se podrá modificar la mayor parte de los elementos de config.json y además hacer otras tareas como establecer una frecuencia, ver el logger, mover antenas, etc.
* Account > Logout: Para salir de la sesión actual.
* Account > My Profile: Para modificar los datos del usuario