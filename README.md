# Informe de Auditoría de Red Wi-Fi Insegura

## Capturas de evidencia
-![captura1](captura1.png)
-![captura2](captura2.png)

## Introducción
Análisis de una petición web desde la pestaña Red del navegador después de recargar para ver qué datos se muestran y qué pasa al usar redes Wi-Fi públicas.

## Sitio analizado
- URL: http://wonderousgoodglowingstars.neverssl.com/online/
- Host: wonderousgoodglowingstars.neverssl.com
- Puerto: 80
- Protocolo: HTTP (sin cifrado, Estado: 200 OK)

## Evidencia observada
En la pestaña Red y luego Encabezados se ve:
- Método: GET
- Host: wonderousgoodglowingstars.neverssl.com
- User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/158.0.0.0 Safari/537.36 Edg/158.0.0.0
- Otros headers: Accept, Accept-Encoding, Accept-Language, Cache-Control, Connection, If-Modified-Since, If-None-Match, Upgrade-Insecure-Requests y datos de respuesta como Server (Apache/2.4.68 ()) y Content-Type (text/html; charset=UTF-8).

## HTTP vs. HTTPS y su relación con la captura
HTTP envía los datos en texto plano sin cifrado, mientras que HTTPS agrega TLS para dar confidencialidad (evita que terceros lean el contenido) e integridad (permite detectar si alteran los datos en el camino). Como esta captura es sobre una petición HTTP real y no sobre HTTPS, los datos viajan sin cifrado TLS y quedan expuestos si la red no es segura.

## Riesgos encontrados
En una red Wi-Fi pública, el tráfico sin cifrar puede ser interceptado por alguien en la misma red usando técnicas como Sniffing, Man-in-the-Middle o Evil Twins. Así se pueden ver dominios, encabezados como el User-Agent, qué navegás o datos sensibles si van sin cifrar.

## Cómo ayuda una VPN
Una VPN crea un túnel con cifrado y encapsulamiento entre tu equipo y el servidor VPN. Si alguien captura paquetes en Wireshark dentro de la red Wi-Fi pública, va a ver el tráfico cifrado dirigido al servidor VPN y va a dejar de ver en claro la petición GET, el Host y la URL del destino final, lo que protege el tráfico y la privacidad.

## 3 Reglas de Oro
1. Usar VPN en redes Wi-Fi públicas para cifrar y encapsular el tráfico en un túnel.
2. Evitar enviar contraseñas o datos sensibles en conexiones sin cifrar o redes que no conocés.
3. Revisar bien a qué red te conectás y no fiarte solo de que tenga contraseña para evitar redes falsas (Evil Twins) o ataques internos.
