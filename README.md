# GhostWiFi Lab

Laboratorio en el navegador para **leer capturas inalámbricas sintéticas** (Wi-Fi 802.11 y Bluetooth LE) de la red ficticia de *Nexo Textil*. Es la aplicación del curso **GhostWiFi** de [Ghost Academy](https://ghostacademy.unfantasmaenelsistema.com/).

**▶ Abrir la aplicación: <https://unfantasmaenelsistema.github.io/GhostWiFiLab/>**

## Qué incluye

- **4 capturas:** descubrimiento, handshake WPA2, ataque (desautenticación + punto de acceso falso) y Bluetooth LE.
- **Disector** con árbol de campos (radiotap, 802.11, EAPOL, LLC/IP/UDP, BLE) y bytes resaltados.
- **Filtros de visualización** con validación al escribir (`wlan.fc.type_subtype == 8`, `eapol`, `wlan.ssid == "NEXO-PROD"`…).
- **Información experta** (ráfagas de desautenticación, puntos de acceso falsos, PMKID, tráfico en claro, privacidad BLE) y estadísticas por punto de acceso y por cliente.
- **23 retos** con pistas y banderas `GWF{...}`; exportación a `.pcap` para repetirlos en Wireshark.
- Todo ficticio y local: sin captura en vivo, sin claves reales, sin funciones ofensivas. Las capturas se validan con tshark (0 paquetes malformados, FCS y CRC correctos).

## Curso y material relacionado

- **Curso GhostWiFi** (15 módulos, análisis y defensa inalámbrica): <https://ghostacademy.unfantasmaenelsistema.com/11_Recursos/Cursos/GhostWiFi/Curso/curso-ghostwifi.html>
- Guías de la academia sobre análisis de tráfico: [Wireshark: guía completa](https://ghostacademy.unfantasmaenelsistema.com/04_Guided-Labs/06_Traffic_Analysis/Wireshark_Guia_Completa.html), [TShark](https://ghostacademy.unfantasmaenelsistema.com/04_Guided-Labs/06_Traffic_Analysis/Tshark.html), [Kismet](https://ghostacademy.unfantasmaenelsistema.com/04_Guided-Labs/06_Traffic_Analysis/Kismet.html) y [ejercicios de Wireshark](https://ghostacademy.unfantasmaenelsistema.com/04_Guided-Labs/06_Traffic_Analysis/Wireshark_ejercicios.html).
- Cobertura y canales: [WiFiPlanner](https://unfantasmaenelsistema.github.io/WiFiPlanner/).

## Uso

Un único `index.html`, sin servidor ni dependencias: ábrelo en el navegador o usa la versión publicada. Licencia MIT.

> Practica solo con tus propias redes y equipos. Capturar o atacar redes ajenas sin autorización es ilegal.
