# Informe de Auditoría de Red Wi-Fi Insegura

# Introducción
### Navegar en redes Wi-Fi públicas sobre conexiones HTTP expone información que viaja sin cifrar ante posibles interceptaciones en la red local. Este informe documenta la inspección de tráfico de un sitio HTTP desde el navegador, analiza los riesgos de este escenario, explica cómo una VPN cifra y encapsula el recorrido de los datos y establece tres reglas básicas para proteger la conexión.

# Sitio analizado
- URL: http://wonderousgoodglowingstars.neverssl.com/online/
## ¿Qué protocolo utiliza el sitio? ¿Es HTTP o HTTPS?
El sitio web utiliza el protocolo HTTP/1.1 y ademas como se puede ver en las capturas, el sitio web es HTTP y eso se lo puede verificar con el comienzo de la URL el cual es http://wonderousgoodglowingstars.neverssl.com/online/
# Evidencia observada al apretar F12, ir a la parte de red (network) y luego recargar la pagina:
### Host: 
- wonderousgoodglowingstars.neverssl.com
 ### User-Agent: 
 - Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/158.0.0.0 Safari/537.36 Edg/158.0.0.0
  ### headers enviados:
 * Accept
  * Accept-Encoding
  * Accept-Language
  * Cache-Control
  * Connection
  * If-Modified-Since
  * If-None-Match
  * Upgrade-Insecure-Requests
  ### y datos de respuesta como:
  * Server (Apache/2.4.68 ())
  * Content-Type (text/html; charset=UTF-8).
# Capturas de evidencia tomadas al presionar F12 para inspeccionar la pagina
### En estas capturas se puede ver la informacion que nombre, como el metodo, el host, el user-Agent y los headers
-![captura3](captura3.png)
-![captura1](captura1.png)
-![captura2](captura2.png)


# Riesgos encontrados al navegar en HTTP en una red wifi publica
En una red Wi-Fi pública y en una pagina HTTP que envía los datos en texto plano sin cifrado, el tráfico sin cifrar puede ser interceptado por alguien en la misma red usando técnicas como Sniffing, Man-in-the-Middle o Evil Twins. Así se pueden ver dominios, encabezados como el User-Agent, qué navegás o datos sensibles si van sin cifrar.

# ¿Cómo podría ayudar una VPN en este caso?
Una VPN crea un túnel con cifrado y encapsulamiento entre tu equipo y el servidor VPN. Si alguien captura paquetes en Wireshark dentro de la red Wi-Fi pública, va a ver el tráfico cifrado dirigido al servidor VPN y va a dejar de ver en claro la petición GET, el Host y la URL del destino final, lo que protege el tráfico y la privacidad.

# 3 Reglas de Oro
1. Usar VPN en redes Wi-Fi públicas para cifrar y encapsular el tráfico en un túnel.
2. Evitar enviar contraseñas o datos sensibles en conexiones sin cifrar o redes que no conocés.
3. Deshabilitar la reconexión automática a redes Wi-Fi abiertas, apagar el uso compartido de archivos/impresoras en el sistema operativo y olvidar la red al terminar la sesión.
