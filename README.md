# GhostWiFi Lab

Laboratorio en el navegador para **leer capturas inalámbricas sintéticas** (Wi-Fi 802.11 y Bluetooth LE) de la red ficticia de *Nexo Textil*. Es la aplicación del curso GhostWiFi de Ghost Academy.

- 4 capturas: descubrimiento, handshake WPA2, ataque (desautenticación + punto de acceso falso) y BLE.
- Disector con árbol de campos y bytes resaltados, filtros de visualización con validación al escribir, información experta, estadísticas.
- 23 retos con pistas y banderas `GWF{...}`; exportación a `.pcap` para repetirlos en Wireshark.
- Todo ficticio y local: sin captura en vivo, sin claves reales, sin funciones ofensivas. Las capturas se validan con tshark (0 paquetes malformados, FCS y CRC correctos).

Un único `index.html`, sin servidor ni dependencias. Licencia MIT. Practica solo con tus propias redes.
