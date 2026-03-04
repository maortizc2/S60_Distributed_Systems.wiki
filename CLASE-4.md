### Notas
- SPOF: _single point of failure_, es un punto de falla que daña el funcionamiento de todo el sistema en general. 
- repo de la clase: https://github.com/[st0263eafit](https://github.com/st0263eafit)

## Arquitecturas
- Cliente servidor 
    -  Contras
       - SPOF
       - Escalable 
    - Pros
       - fácil acceso a la ubicación de los recursos.
- P2P
    - tolerancia a fallos 
    - comunicaicon entre peer, elimina retardados
    - Ubicación de recursos 

## Algoritmos de búsqueda de recursos 
- Inundación -> es poco eficiente y muy lento.
- Key-Value -> es determinístico
- Hash -> aleatorio, nace el termino de DHT(tabla hash distribuida), que es un sistema distribuido que permiten pares Clave-Valor de manera eficiente.

## Middleware
- es la comunicación entre objetos/componentes/programas que están distribuidos a través de una red.
- cubre los niveles 5 y 6 del modelo OSI (sesión y presentación) 
- es la carne de la hamburguesa, es lo que va en la mitad y conecta los dos extremos. 
<img width="700" height="500" alt="image" src="https://github.com/user-attachments/assets/48efb33d-76b7-4189-8acb-61f1a00864f4" />



