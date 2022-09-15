
***
# Resumen

La clase System_Manager del módulo system.py permite generar un gestor del sistema. Este controlará, entradas, pantalla, notificadores, temporizadores, socket y cliente MQTT.

## Constructor

### System_Manager(ssid = None, password = None, stack_size_KiB = 0, timezone = 0)

Al crear el sistema intentará conectarse a internet para actualizar el reloj con el tiempo actual. En caso de que el ssid o la contraseña no se proporcionen no intentrá realizar este pas.

###### ssid [str, None]
Nombre del punto de acceso al que conectarse.
###### password [str, None]
Contraseña para acceder al punto de acceso.
###### stack_size_KiB
Permite incrementar el tamaño de la pila para la creación de nuevas hebras. Permite que estas puedan ejecutar más funciones anidadas y alamacenar más datos. Pero se reduce el número máximo de hebras que pueden exitir al mismo tiempo.
