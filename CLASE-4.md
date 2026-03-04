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


Repaso Parcial #1

Transparencia de fallas: cuando sucedan fallas no queremos que el usuario perciba esas fallas, por decir que el servidor se caiga, deberia haber un respaldo para salvar el proceso.

Middleware: es el administrador, el conector.
componente de software actúa como un puente para ocultar la complejidad de la red y presentar el sistema como una unidad

| ACID | Definición | Ejemplo |
|--------|------|-----------|
| A->Atomaticidad | Se hace todo o no se hace nada "todo o nada" | En una transferencia bancaria que falla,la accion no debe hacerse para que sea una accion segura |
| C->Consistencia | el sistema paso de un estado valido a otro | Como cuando en las redes sociales pasa el estado de un usuario de online a offline |
| I->Isolation    (aislamiento) | Una sola operación al tiempo | No puedes hacer dos trasferencias al mismo tiempo desde la misma cuenta |
| D->Durabilidad | una vez dicho algo, el cambio es permanente | El banco dice "exito" y aunque se vaya la luz un segundo después, sigue siendo exitoso |

Estilos Arquitectónicos
1. Arquitectura en Capas

2. Arquitecturas basadas en Objetos
3. Arquitecturas basadas en Recursos (como REST)
4. Arquitecturas Publish/Subscribe (Publicador/Suscriptor)
- Pro:
Es super desacoplado. El que publica la noticia no tiene que saber si hay 10 o 10 millones de usuarios conectados. Permite que el sistema tenga una escalabilidad más fácil. 

- Contra:
 
