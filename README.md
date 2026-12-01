# Proyecto · Clase 6: Ana decide qué delegar del reporte semanal de ventas

**Rol:** Ana (Gerente de Ventas — Distribuidora Solmar)  
**Objetivo:** Diseñar el flujo automatizado para consolidar el reporte semanal sin errores y definir los límites de delegación a la IA.

---

## 1. El flujo con las cinco piezas de la plantilla

* **Disparador:** Lunes a las 9:00 AM (en cuanto los tres vendedores envían sus reportes y datos de la semana).
* **Registro:** El agente recopila y anota en una tabla centralizada los folios, clientes, montos y estatus reportados por Beto, Carla y Mauricio.
* **Decisión:** El agente aplica las reglas de negocio: filtra y descarta pedidos cancelados (Beto), folios duplicados (Carla) y pedidos que estén solo "en proceso de cierre" y no facturados (Mauricio). Suma las ventas válidas por vendedor, calcula el porcentaje respecto a la meta individual ($60,000) y al total del equipo ($180,000). Si detecta incongruencias graves, las marca en alerta para que Ana las revise.
* **Respuesta:** Un **borrador de informe** formateado y listo para que Ana lo revise antes de enviarlo al Director Comercial a las 11:00 AM.
* **Evidencia:** Una bitácora o historial de la semana donde queda registrado exactamente qué folios se excluyeron y por qué razón, la cual Ana revisa de forma aleatoria cada mes.

---

## 2. Lo que no delegarías, y por qué

* **El envío directo del reporte al Director Comercial:** No se delega la acción de enviar el correo final de manera automática. Ana siempre debe revisar y dar el visto bueno (borrador para aprobar), ya que un error de la IA pasaría directo a la dirección y dañaría la credibilidad del área de ventas.
* **La gestión y retroalimentación con los vendedores:** Si un vendedor no alcanza la meta (como Mauricio con $41,700) o comete errores frecuentes al reportar duplicados (Carla), la llamada de atención, el análisis de causas y la motivación humana corresponden enteramente a la gerencia, ya que requieren empatía, liderazgo y contexto directivo que un agente no posee.

---

## 3. Prueba con los datos de este lunes

Al aplicar el criterio y las reglas al chat con los reportes de los tres vendedores, el asistente entregó el siguiente consolidado verificado:

* **Beto Ríos:** $58,600  
  * *Exclusiones:* Folio F-1044 ($9,500) excluido por estar **Cancelado**.  
  * *Cumplimiento de meta ($60,000):* 97.67%
* **Carla Núñez:** $69,300  
  * *Exclusiones:* Folio F-2211 duplicado ($22,500) descartado por estar repetido.  
  * *Cumplimiento de meta ($60,000):* 115.5%
* **Mauricio Pérez:** $41,700  
  * *Exclusiones:* Hoteles del Valle ($33,000) excluido por estar **"en proceso de cierre"** y no facturado dentro del periodo.  
  * *Cumplimiento de meta ($60,000):* 69.5%

**Total del equipo:** $169,600 (94.22% de la meta grupal de $180,000).

---

## 4. Revisión

Al contrastar el reporte generado por el asistente con los mensajes originales, noté que inicialmente el agente intentaba sumar montos de pedidos no facturados (como el de Mauricio) o contaba dobles los folios repetidos. Corregí el prompt añadiendo una instrucción estricta de validación por estatus de facturación obligatoria y limpieza de duplicados antes de realizar cualquier suma aritmética.
