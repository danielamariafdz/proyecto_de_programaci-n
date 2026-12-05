# RPG de Hábitos

Daniela María Fernández Lizardo (A01716076)

## Contexto

`rpg_habitos.py` es un juego de rol en la terminal que convierte el seguimiento de hábitos en una partida: el jugador tiene un personaje con HP (salud), XP (experiencia) y nivel. Completar tareas y marcar hábitos de la semana suma XP; al llegar a 100 XP el personaje sube de nivel y su HP se restaura. No completar una tarea resta 15 HP, y si el HP llega a cero es *game over*.

Lo nuevo en esta versión final es la **persistencia**: el progreso del jugador se guarda en un archivo `progreso.json`, así que al volver a abrir el programa la partida continúa donde quedó (nombre, HP, XP, nivel, historial de tareas, hábitos y semana). Si el jugador pierde (game over), el archivo de progreso se borra y la siguiente partida empieza desde cero.

## Algoritmo

El flujo principal del programa es:

1. Cargar el progreso desde `progreso.json` si el archivo existe; si no existe, pedir el nombre del jugador y sus hábitos de la semana, y crear la matriz de la semana en ceros.
2. Mostrar el estado del personaje.
3. MIENTRAS la opción elegida sea distinta de salir (8):
    1. Mostrar el menú y leer la opción del usuario.
    2. SI la opción no es válida, avisar y volver a mostrar el menú.
    3. SI es agregar tarea, pedir su nombre, agregarla al historial, sumar 10 XP y guardar el progreso.
    4. SI es ver el estado, mostrar el estado del personaje.
    5. SI es tarea no completada, restar 15 HP; SI el HP llega a cero, mostrar *game over*, borrar el progreso y terminar; si no, guardar el progreso.
    6. SI es ver historial o ver semana, mostrar la información.
    7. SI es eliminar tarea, pedir su número, quitarla del historial y guardar el progreso.
    8. SI es marcar hábito, pedir el hábito y el día, marcarlo en la matriz, sumar 10 XP y guardar el progreso.
4. Al salir, guardar el progreso y terminar.

El programa se organiza en funciones, una por tarea:

- `main()` controla el flujo: carga el progreso si existe, muestra el estado y repite el menú hasta que el usuario elija salir.
- `pedir_nombre()` y `pedir_habitos()` piden y validan los datos iniciales de una partida nueva (no aceptan textos vacíos).
- `mostrar_estado()` y `mostrar_barra_hp()` muestran nivel, XP y una barra de 10 casillas con el HP.
- `mostrar_menu()`, `validar_opcion()` y `pedir_numero()` muestran el menú y validan que las opciones sean números dentro del rango.
- `sumar_xp(cantidad)` suma XP y revisa si el personaje sube de nivel.
- `mostrar_historial()` y `mostrar_semana(matriz)` muestran las tareas completadas y la matriz de hábitos por día (Lun a Dom).
- `guardar_progreso()`, `cargar_progreso()` y `borrar_progreso()` manejan el archivo `progreso.json`.

Las opciones del menú son: agregar tarea completada (+10 XP), ver el estado del personaje, tarea no completada (−15 HP), ver el historial, eliminar una tarea del historial, ver la semana de hábitos, marcar un hábito de la semana (+10 XP) y salir. Después de cada acción que cambia el progreso, el programa guarda automáticamente.

El código sigue el estándar **PEP 8**: espacio después de `#` en los comentarios, dos líneas en blanco entre funciones y nombres claros.

## Instrucciones

Requisito: Python 3 (solo usa la librería estándar, no hay que instalar nada).

```
python3 rpg_habitos.py
```

1. La primera vez, el programa pide tu nombre y de 1 a 5 hábitos de la semana.
2. Usa el menú escribiendo el número de la opción y presionando Enter.
3. Al salir (opción 8) tu progreso queda guardado en `progreso.json`, en la misma carpeta. La próxima vez que ejecutes el programa, tu partida se carga sola.
4. `progreso.json` se genera automáticamente; no es necesario crearlo ni editarlo a mano (está en `.gitignore`).

Avances: https://github.com/danielamariafdz/proyecto_de_programaci-n/blob/main/rpg_habitos.py

## Referencias
json: módulo de la librería estándar para guardar y leer datos en formato JSON. Se usa json.dump(datos, archivo) para guardar el diccionario de progreso y json.load(archivo) para recuperarlo. Documentación: https://docs.python.org/es/3/library/json.html
open: función para abrir archivos. Se usa con with open(...) y encoding="utf-8", en modo escritura ("w") al guardar y en modo lectura ("r") al cargar, de modo que el archivo se cierra solo. Documentación: https://docs.python.org/es/3/library/functions.html#open
os.path.exists: función del módulo os que devuelve True si una ruta existe. Se usa en borrar_progreso() para comprobar que progreso.json existe antes de borrarlo. Documentación: https://docs.python.org/es/3/library/os.path.html#os.path.exists
os.remove: función del módulo os que borra un archivo. Se usa en borrar_progreso() cuando el jugador pierde. Documentación: https://docs.python.org/es/3/library/os.html#os.remove
try / except: se usan en cargar_progreso() para que el programa no se caiga si el archivo no existe o está dañado. Documentación: https://docs.python.org/es/3/tutorial/errors.html#handling-exceptions



