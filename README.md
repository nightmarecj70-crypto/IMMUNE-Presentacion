# IMMUNE
### Aegisystem · Prototipo de seguridad para Linux

IMMUNE reúne en una interfaz local la revisión de mensajes y el análisis
de archivos. El proyecto busca que las personas puedan distinguir una
advertencia, una operación bloqueada y un resultado que requiere revisión.

![IMMUNE · Simulated message review](./preview.svg)

**Social engineering · 15-second simulation**  
A chat message asks for an email password. IMMUNE illustrates why the request deserves a second look. Never share a password in chat. Verify the sender through another channel.

*Simulación visual con un mensaje ficticio. Sin detección en vivo.*

## Qué se ha demostrado en laboratorio

| Función | Resultado observado |
| --- | --- |
| Revisión de archivos | El flujo de prueba permitió un documento de control y bloqueó la entrega de la muestra de prueba EICAR. |
| Aislamiento | Cuatro controles benignos tuvieron el resultado esperado en una máquina virtual Ubuntu. |
| Recuperación | Tras una interrupción controlada, el servicio volvió a responder y se comprobó la integridad de un registro. |

## Alcance

Estas observaciones corresponden a ensayos internos. La revisión de archivos
solo cubre las entradas enviadas al flujo de análisis. La animación de la
interfaz es una simulación. La evaluación independiente está pendiente.

**Estado del proyecto** · En desarrollo. Sin instalador público ni oferta comercial.
