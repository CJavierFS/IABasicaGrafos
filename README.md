# IA Básica - Grafos

## Descrición

Na escena simple modifiquei os parámetros de movimiento do agente e na escena TaknsRacing, fixen probas con distintos parámetros nos tanques.

Na escena do laberinto, modifiquei o diseño del e os nodos de inicio e destino. Probei os algoritmos BFS, DFS e DFS Recursivo, para comprobar as diferencias entre os camiños que calcula cada un.

## Cambios realizados

Na escena TanksWaypoints fixen os siguientes cambios:

- Modifiquei a posición dos waypoints e reorganicei as conexións entre eles para crear novos percorridos.
- Eliminei un dos waypoints WP003 e rompin absolutamente todo, tiven que volver a asignar os elementos dos waypoints e os links refacelos de 0 todos
- Tamén cambiei o waypoint de inicio no start(), xa que o heli, ahora é o WP004.
- Creei unha nova zona, cunha pirámide.
- Creei o WP009 para poder chegar á pirámide.
- Añadin o método `GotoPyramid()` no script `TanksWaypointsFollow`.
- Creei un novo botón chamado **Go to Pyramid**.
- Añadin un novo link para chegar á pirámide.

Finalmente, comprobei que o tanque podía chegar correctamente a todos os destinos utilizando o algoritmo A*.

## Recursos empregados

- Modelo da pirámide: PUSHILIN, descargado de Poly Pizza.