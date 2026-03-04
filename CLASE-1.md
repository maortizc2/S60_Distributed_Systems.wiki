
# Redes/ repaso
 ## Dirección IP  
- Es un identificador de 32 bits.
<img width="300" height="100" alt="image" src="https://github.com/user-attachments/assets/7bf4a296-9973-4382-9d83-3135f0b367a0" />

- Este compuesto por 2 partes, la primera parte se utiliza para identificar la red , la segunda parte se utiliza para el host.

<img width="200" height="100" alt="image" src="https://github.com/user-attachments/assets/73c80ac9-8f84-4b21-83a0-1804a7a21584" />

***

### IP públicas y privadas
- Router: es el jefe logistico de la casa, es el encargado de repartir los paquetes a la direccion ip que es por el puerto que es

- NAT(Network Address Translation): permite que múltiples dispositivos con IPs privadas salgan a Internet utilizando una única dirección IP pública, traduciendo las peticiones internas hacia el exterior.

<img width="300" height="200" alt="image" src="https://github.com/user-attachments/assets/284fbdbd-b2ec-4eaf-9a48-071e7e24d24d" />

 > PAT: esto es un tipo especifico de NAT permite que múltiples dispositivos en red privada compartan una única dirección IP publica

- Proxy: tiene la función de recibir diferentes peticiones y redirigir hacia el servidor que procesara la petición. Dos tipos básicos: **forwarding proxy** y **reverse proxy**.

- Port forwarding: reglas del mapeo de puesto hacia direcciones INTERNAS PRIVADAS al mismo puerto o a otro, se configura en el acces router.

***

## Protocolos de aplicacion.
<img width="400" height="200" alt="image" src="https://github.com/user-attachments/assets/d5411900-3dd8-466e-87f0-e0a9e078116d" />

- HTTP: web (protocolo de comunicacion)
- HTTPS: web seguro 
- SMTP/ IMAP/ POP3: mail
- DNS: servicio que perimite la traduccion de Nombres a IP y de IP a nombres (ejemplo de un nombre: hotsname.domain), ademas los DNS ayudan a localizar recursos.

<img width="300" height="200" alt="image" src="https://github.com/user-attachments/assets/8e1177ad-01da-40fc-8507-62a3ce6b8233" />

## Modelos de consistencia 
1. Strict Consistency (Consistencia Estricta)
2. Sequential Consistency (Consistencia Secuencial)
3. Eventual Consistency (Consistencia Eventual)

