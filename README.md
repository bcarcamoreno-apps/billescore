# BilleScore

**¿Qué tan segura es tu billetera?** Índice independiente de seguridad de billeteras virtuales de **Argentina, Chile y Uruguay**.

🔗 **App:** https://bcarcamoreno-apps.github.io/billescore/

---

## Qué es

BilleScore compara las principales billeteras virtuales de la región y les asigna un puntaje de seguridad de 0 a 100. Sirve para:

- **Ver el ranking** de billeteras por país.
- **Comparar** dos o más billeteras, categoría por categoría.
- **Recibir una recomendación** según lo que más te importa (seguridad, privacidad, soporte).
- **Revisar las fuentes** de cada puntaje: todo dato está respaldado por un enlace público.

Billeteras analizadas: Mercado Pago, Naranja X, Ualá, Lemon, Belo, Prex, Midinero, MACH y Tenpo.

## Cómo se calcula

El análisis usa **técnicas de hacking ético de reconocimiento pasivo (OSINT)**: solo información pública. **No se hacen pruebas activas**, escaneos ni intentos de acceso a los sistemas de ninguna billetera.

| Categoría | Peso | Qué mide |
|---|---|---|
| Acceso y autenticación | 25 % | Biometría, segundo factor, protección de la cuenta |
| Historial de incidentes | 20 % | Brechas, filtraciones y fraudes públicos, y cómo se respondió |
| Regulación | 15 % | Registro ante BCRA, CNV, CMF o BCU según el país |
| Privacidad de la app | 15 % | Rastreadores y permisos de la app Android (informes de Exodus Privacy) |
| Recuperación y soporte | 15 % | Recuperación de la cuenta, canales de ayuda y atención ante fraudes |
| Seguridad web | 10 % | Cabeceras de seguridad del sitio (Mozilla HTTP Observatory) |

**Escala:** 75 o más = buena · 60 a 74 = aceptable · menos de 60 = mejorable.

La metodología completa está en la sección **Método** de la app.

## Independencia

- El puntaje **no se vende** ni se negocia: ninguna billetera puede pagar para subir en el ranking.
- Los datos se revisan periódicamente; cada cambio queda registrado en el **historial de cambios** de la app.
- Si representás a una billetera y un dato está desactualizado, usá **Reportar un dato erróneo** en la app.

## Privacidad

La app no pide cuentas ni datos personales, no tiene publicidad y no usa rastreadores. Solo registra visitas anónimas (GoatCounter). Detalle en la [política de privacidad](https://bcarcamoreno-apps.github.io/billescore/privacidad.html).

## Autor

Idea, metodología y desarrollo: **[Byron Cárcamo](https://www.linkedin.com/in/bcarcamoreno)**.

¿Consultas, prensa o servicios para empresas (diagnóstico de seguridad, monitoreo de suplantación, capacitación anti estafas)? Escribime por **[LinkedIn](https://www.linkedin.com/in/bcarcamoreno)**.

---

© 2026 Byron Cárcamo. Todos los derechos reservados. El código y los datos se publican para transparencia de la metodología; no está permitido copiarlos, redistribuirlos ni usarlos en otros productos sin autorización. La marca BilleScore pertenece a su autor.
