### Notas
- SPOF: _single point of failure_, es un punto de falla que daña el funcionamiento de todo el sistema en general. 

- repo de la clase: https://github.com/[st0263eafit](https://github.com/st0263eafit)

- **HTTP/2 permite multiplexar múltiples solicitudes en una sola conexión TCP**, mejorando la eficiencia. Las otras opciones son erróneas porque la latencia física depende de la distancia y el ancho de banda depende del medio, no del protocolo.

## Algoritmos de búsqueda de recursos 
- Inundación -> es poco eficiente y muy lento.
- Key-Value -> es determinístico
- Hash -> aleatorio, nace el termino de DHT(tabla hash distribuida), que es un sistema distribuido que permiten pares Clave-Valor de manera eficiente.

## Middleware
- es la comunicación entre objetos/componentes/programas que están distribuidos a través de una red.
- cubre los niveles 5 y 6 del modelo OSI (sesión y presentación) 
- es la carne de la hamburguesa, es lo que va en la mitad y conecta los dos extremos. 
- gestiona todo, la comunicación, la seguridad y el hecho de que uno esté en un sistema operativo diferente a otro.
<img width="700" height="500" alt="image" src="https://github.com/user-attachments/assets/48efb33d-76b7-4189-8acb-61f1a00864f4" />

- **Marshalling** (empaqueta) y **Unmarshallin** (desempaquetar) es el proceso de transformar los datos locales a un formato estándar y universal que cualquier maquina pueda entender y nuevamente volverlos a su estado inicial. (adaptadores),

>  Proxie/Stub es un adptador. se encarga de 
> - Marshalling: Convertir los parámetros en un formato estándar.
> - Transporte: Enviar el mensaje a través de la red (usando protocolos como TCP o UDP).
> - Unmarshalling: Recuperar los datos en el extremo remoto para ejecutar la función.

## RPC (remote procedure call)
Es un middleware de invocacion remota, permite que un proceso ejecute un procedimiento, funciono metodo en otro espacio de direccionamiento de manera transparente. Actua como una capa de abstracción sobre la red. 

> La transparencia en RPC significa que el programador invoca funciones sin notar que ocurren en la red, simulando una llamada local. No elimina la latencia de la red, no es una medida de seguridad ni altera el hardware físico.

## Clúster vs Grid computing 
**cluster ->** un grupo de máquinas que actúan como una sola supercomputadora muy eficiente porque están "cerca" y son "iguales". El salón de informática o cualquiera de cómputo de la u. Hace rateras pesadas mas rapido.
Tipos de cluster:
> El clúster de Alto Rendimiento (HPC) está diseñado específicamente para procesar tareas que requieren gran potencia de cálculo de forma coordinada. HAC se enfoca en disponibilidad y HTC en rendimiento a largo plazo.


**Grid computing ->** modelo a gran escala, donde conectas recursos de distintos dueños, en diferentes países y con sistemas variados.Max flexible y masivo.


