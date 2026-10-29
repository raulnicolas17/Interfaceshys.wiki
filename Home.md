Documentación de prácticas: unidireccional, bidireccional, broadcast y seguridad 

1. Introducción 
En estas prácticas se utilizaron dos ESP32-S3, programadas en Arduino IDE, para explorar cuatro modalidades: transmisión en un solo sentido, intercambio en ambos sentidos, difusión a receptores en el mismo canal y comunicación unicast cifrada.

2. Objetivos 
Objetivos: Configurar la interfaz Wi-Fi en modo estación; identificar las direcciones MAC; enviar y recibir estructuras o cadenas de datos; representar mensajes mediante un LED RGB; distinguir unicast de broadcast; y configurar claves para la protección de mensajes unicast. 

3. Práctica 1: comunicación unidireccional 
Objetivo: enviar datos desde la ESP32-S3 #1 a la ESP32-S3 #2, sin transmisión de respuesta desde la segunda placa. 
Implementación: el emisor registró la MAC del receptor como peer y transmitió cadenas con componentes RGB en el formato R|G|B, por ejemplo 255|0|0. El receptor utilizó una función callback de recepción para interpretar los datos, imprimirlos en el monitor serie y actualizar el LED. 
Secuencia: rojo (255,0,0), verde (0,255,0) y azul (0,0,255). 
Resultado reportado: el usuario confirmó que la práctica funcionó, con comunicación y cambio de colores.
<img width="1200" height="1600" alt="WhatsApp Image 2026-10-29 at 8 23 17 AM" src="https://github.com/user-attachments/assets/e66b830c-2c8b-4857-8a77-115fc15cc93e" />
Monitor Serie Evidencia: 
<img width="1152" height="451" alt="Captura de pantalla 2026-10-29 082251" src="https://github.com/user-attachments/assets/3d82c5fe-d106-44c0-9135-79bac945d810" />


https://github.com/user-attachments/assets/ad7564b0-71c5-420a-8787-9fe9f5c759d9


4. Práctica 2: comunicación bidireccional 
Objetivo: lograr que ambas ESP32-S3 envíen y reciban información entre sí. 
Implementación: cada placa registró como peer la MAC de la otra y habilitó una callback de recepción. La placa #1 transmitía una secuencia RGB cada 2 segundos y la placa #2 una secuencia diferente cada 3 segundos. Los mensajes recibidos actualizaban el LED RGB. 
Diagnóstico realizado: durante las pruebas surgió un problema en el monitor serie: inicialmente solo se observaba el registro de arranque ESP-ROM, sin los mensajes de aplicación. Se revisaron la selección de puerto COM, la configuración USB CDC On Boot y un programa de prueba con Serial.println(). El usuario confirmó posteriormente que resolvió el problema del monitor serie. 
Resultado documentado: se dispone del procedimiento y del diagnóstico de la salida serie, pero no consta una confirmación explícita posterior de recepción bidireccional simultánea. 

Evidencia desde Monitor Serie: 
<img width="1166" height="442" alt="Captura de pantalla 2026-10-27 135828" src="https://github.com/user-attachments/assets/4eb79b01-6265-4d1b-bd5e-b89a763ecf08" />


https://github.com/user-attachments/assets/8dbfbd20-b2d9-4cd4-b602-42e1f431da94


5. Práctica 3: comunicación broadcast 
Objetivo: transmitir mensajes sin especificar la MAC individual del receptor. 
Implementación: el emisor registró como destino la MAC universal FF:FF:FF:FF:FF:FF. Envió una estructura con tres componentes de color RGB cada 2 segundos. La placa receptora, configurada en el mismo canal, interpretó los datos y actualizó su LED RGB. 


https://github.com/user-attachments/assets/e3887a1c-00f8-48b6-92d0-a7cc24b26733

Evidencia monitor serie: 
<img width="1160" height="448" alt="Captura de pantalla 2026-10-29 083541" src="https://github.com/user-attachments/assets/3ea0f4e3-9bb8-4095-ac91-8c8ab2079663" />



6. Práctica 4: seguridad en ESP-NOW 
Objetivo: habilitar comunicación unicast cifrada entre ambas placas mediante claves compartidas. 
Implementación: se prepararon dos programas para Arduino IDE, uno por placa, con sus MAC de destino ya configuradas. Se utilizó una PMK (Primary Master Key) y una LMK (Local Master Key) de 16 bytes, configurando el peer con encrypt = true. Ambas placas envían mensajes RGB y procesan los datos recibidos mediante una callback.
Evidencia desde monitor serie:
<img width="1165" height="446" alt="Captura de pantalla 2026-10-29 075438" src="https://github.com/user-attachments/assets/586c5136-2e07-42cc-bc44-a7a427095893" />


https://github.com/user-attachments/assets/fc075743-4d01-4236-a3e7-a6d527659a37


Parámetros relevantes: ESP-NOW en canal 1, cifrado activado para el peer unicast y claves idénticas en los dos dispositivos. El emisor #1 transmite cada 2 segundos y el #2 cada 3 segundos. 

12. Conclusiones 
Las actividades permitieron explorar los principales esquemas de comunicación de ESP-NOW en ESP32-S3. La comunicación unidireccional mostró la transmisión básica entre dispositivos; broadcast permite enviar información sin direccionar un receptor específico; y los programas bidireccionales y cifrados extendieron el diseño hacia el intercambio mutuo y la protección de datos.

El trabajo también destacó la importancia de distinguir fallas de comunicación inalámbrica de problemas de salida serie y configuración USB. Para completar la documentación experimental se recomienda anexar las evidencias reales de las pruebas bidireccional y de seguridad. 


