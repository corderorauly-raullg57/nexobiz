# Tutorial Completo de NexoBiz 5.1 — Control Económico con Agentes de IA

**Sistema Integral de Gestión Económica, Analítica Financiera y Consejo Multiagente (Ollama + FreeLLMAPI)**

Versión 5.1 · Desarrollado por **HiSpaNet**
WhatsApp: **+53 5 5081288** · Correo: **corderorauly@gmail.com**

---

## Índice

1. [Qué es NexoBiz 5.1 y qué lo hace diferente](#1-qué-es-nexobiz-51-y-qué-lo-hace-diferente)
2. [Instalación y puesta en marcha (Paso a paso)](#2-instalación-y-puesta-en-marcha-paso-a-paso)
3. [Configurar los motores de IA (Ollama Local + FreeLLMAPI)](#3-configurar-los-motores-de-ia-ollama-local--freellmapi)
4. [Configuración inicial del negocio y metas](#4-configuración-inicial-del-negocio-y-metas)
5. [Inventario, Kardex y Análisis ABC (con ejemplos)](#5-inventario-kardex-y-análisis-abc-con-ejemplos)
6. [Compras y Órdenes de Reposición Automáticas](#6-compras-y-órdenes-de-reposición-automáticas)
7. [Ventas, Descuentos y Ventas a Crédito](#7-ventas-descuentos-y-ventas-a-crédito)
8. [Gastos Fijos vs. Variables y Punto de Equilibrio](#8-gastos-fijos-vs-variables-y-punto-de-equilibrio)
9. [Caja, Bancos, Transferencias y Arqueos](#9-caja-bancos-transferencias-y-arqueos)
10. [Cuentas por Cobrar y por Pagar](#10-cuentas-por-cobrar-y-por-pagar)
11. [El Consejo de 7 Agentes de IA (Cómo trabajan y casos reales)](#11-el-consejo-de-7-agentes-de-ia-cómo-trabajan-y-casos-reales)
12. [Hablar con el Director General (Chat con Herramientas)](#12-hablar-con-el-director-general-chat-con-herramientas)
13. [Bandeja de Decisiones Ejecutables](#13-bandeja-de-decisiones-ejecutables)
14. [Informes Económicos y Simulador "¿Qué pasa si…?"](#14-informes-económicos-y-simulador-qué-pasa-si)
15. [Licencia de 15 días de prueba y activación](#15-licencia-de-15-días-de-prueba-y-activación)
16. [Respaldos, Apagones y Solución de Problemas](#16-respaldos-apagones-y-solución-de-problemas)

---

## 1. Qué es NexoBiz 5.1 y qué lo hace diferente

**NexoBiz 5.1** es un sistema de control económico y dirección de negocios diseñado para **MIPYMES, comercios, cafeterías, talleres y emprendimientos** que necesitan no solo anotar ventas, sino **tomar decisiones con respaldo financiero e inteligencia artificial**.

A diferencia de una caja registradora básica, NexoBiz combina dos capas:
1. **Motor Económico Determinista (`js/motor.js`):** Calcula con precisión matemática exacta el costo promedio ponderado, utilidad neta, margen de contribución, punto de equilibrio, rotación de inventario, cobertura en días y anomalías de control interno. **La IA nunca inventa números.**
2. **Sistema Multiagente (`js/agentes.js` + `js/ia.js`):** Un **Director General** coordina a **6 especialistas** (*Contador*, *Tesorero*, *Jefe de Inventario*, *Gerente Comercial*, *Auditor* y *Estratega*) conectados a **Ollama local** y **FreeLLMAPI**. Analizan los hechos exactos del negocio, detectan riesgos y generan **Decisiones ejecutables con un clic**.

---

## 2. Instalación y puesta en marcha (Paso a paso)

### Contenido de la carpeta del programa
Cuando descomprimas el paquete de NexoBiz 5.1, debes mantener todos los archivos juntos en la misma carpeta:
* `NexoBiz.html` (interfaz principal)
* `js/` (`motor.js`, `licencia.js`, `ia.js`, `agentes.js`, `ui.js`)
* `servidor.js` y `servidor.ps1` (servidor local que guarda en disco y evita bloqueos de red)
* `lanzar_nexobiz.bat` (lanzador diario de un doble clic)
* `instalar_motores_ia_nexobiz.bat` (instalador resiliente de Ollama + `qwen2.5:7b` + FreeLLMAPI)

### Primer arranque en 3 pasos
1. **Haz doble clic en `lanzar_nexobiz.bat`.**
   * Si tienes Node.js instalado, arrancará `servidor.js` en `http://127.0.0.1:8790/`.
   * Si no tienes Node.js, arrancará automáticamente con PowerShell (`servidor.ps1`) sin necesidad de instalar nada extra.
2. Se abrirá tu navegador en **`http://127.0.0.1:8790/`** mostrando la ventana de bienvenida.
   * **Opción A — Empezar con tu negocio:** Escribe el nombre, tipo y moneda de tu negocio y pulsa **«Empezar con mi negocio»**.
   * **Opción B — Probar primero:** Pulsa **«Cargar negocio de demostración»** para cargar *Café La Esquina (demo)* con 60 días de historial realista y probar todos los agentes de inmediato.
3. En la barra superior derecha verás tres indicadores clave:
   * **Licencia (`Prueba: 15 días`):** Tu contador gratuito de 15 días desde la primera apertura.
   * **IA (`Ollama Local` / `FreeLLMAPI` / `Sin IA`):** Estado de conexión con los motores de IA.
   * **Almacenamiento (`Guardado en disco`):** Confirma que cada operación se graba automáticamente en `datos/nexobiz_db.json` con copia diaria en `datos/copias/`.

> **Importante:** Mantén abierta la ventana negra del servidor (`lanzar_nexobiz.bat`) mientras trabajas para que el guardado en disco y el puente con la IA funcionen sin interrupciones.

---

## 3. Configurar los motores de IA (Ollama Local + FreeLLMAPI)

NexoBiz funciona incluso sin internet y sin IA (usando sus reglas financieras), pero alcanza su máximo potencial al conectarlo con **Ollama** y **FreeLLMAPI**.

### Instalación automática (recomendada)
1. Ejecuta **`instalar_motores_ia_nexobiz.bat`** (soporta cortes de corriente e internet y reanuda la descarga automáticamente).
2. Este asistente instala Ollama, descarga el modelo **`qwen2.5:7b`** (ideal para tarjetas gráficas de 8 GB VRAM como AMD RX 6600 o CPU de 8 núcleos con 32 GB RAM), configura **FreeLLMAPI** y guarda los puertos detectados en `nexobiz_ia_config.json`.

### Doble motor con respaldo automático (Fallback)
* Ve a **Configuración → 🤖 IA y modelos** y pulsa **«🔍 Detectar automáticamente»**.
* **Funcionamiento híbrido inteligente:** Si configuras **FreeLLMAPI** como proveedor principal y tienes **Ollama Local** instalado en el puerto `11434`, NexoBiz guarda Ollama como respaldo automático. Si se cae internet mientras el Consejo de Agentes analiza tu negocio, NexoBiz conmuta al instante a `qwen2.5:7b` local sin detenerse.

### Ejemplo de configuración recomendada
* **Proveedor:** `Automático (FreeLLMAPI u Ollama)`
* **Agentes en paralelo:** `1` (si usas GPU local de 8 GB VRAM) o `2` (si usas FreeLLMAPI)
* **Temperatura:** `0.15` (respuestas precisas y estructuradas en JSON)

---

## 4. Configuración inicial del negocio y metas

Entra en **⚙️ Configuración → 🏪 Negocio y metas** y define tus parámetros:

| Campo | Para qué sirve | Ejemplo práctico |
|---|---|---|
| **Moneda principal y secundaria** | Lleva la contabilidad en moneda base y muestra el equivalente en divisa. | Base: `CUP` · Secundaria: `USD` · Tasa: `320` |
| **Meta de ventas al mes** | Permite al Stratega medir el avance diario y calcular el ritmo requerido. | `900.000 CUP` |
| **Meta de margen neto (%)** | El Contador alerta si la ganancia real cae por debajo de este objetivo. | `15 %` |
| **Impuesto sobre ventas / utilidades** | Se descuenta automáticamente en el Estado de Resultados. | Ventas: `10 %` · Utilidades: `0 %` o `35 %` |
| **Días de cobertura y Lead time** | El Jefe de Inventario calcula cuánto pedir y cuándo lanzar la alerta. | Cobertura: `10 días` · Proveedor tarda: `3 días` |
| **Objetivo único de los agentes** | Guía todas las decisiones del Director General y los 6 especialistas. | *"Ganar más dinero de forma sostenible, con caja sana y control total."* |

---

## 5. Inventario, Kardex y Análisis ABC (con ejemplos)

En **📦 Inventario** gestionas todo tu catálogo con **costo promedio ponderado** y clasificación automática **ABC**.

### Ejemplo 1: Crear un producto con stock inicial
1. Pulsa **«+ Producto»**.
2. Completa:
   * **Nombre:** `Café expreso` | **Categoría:** `Bebidas` | **Proveedor:** `Tostadero Central`
   * **Costo unitario:** `60` | **Precio de venta:** `250`
   * **Stock inicial:** `70` | **Stock mínimo:** `40` | **Unidad:** `u`
3. El sistema registra la entrada inicial en el **Kardex** (`📜`) y calcula un margen unitario del **76,0 %**.

### Ejemplo 2: Importación masiva desde CSV
Si tienes 50 productos en Excel, pulsa **«📄 Importar CSV»** y pega las líneas con el formato `nombre, categoria, proveedor, costo, precio, stock, stock_minimo`:
```text
Café molido 500g, Bebidas, Tostadero Central, 300, 650, 20, 5
Azúcar refino 1kg, Abarrotes, Distribuidora Oriente, 180, 280, 40, 10
Pan de corteza, Comida, Panadería Sol, 60, 120, 30, 15
```

### Ejemplo 3: Conteo físico sorpresa (Control antifraude)
1. El sistema dice que tienes `25` unidades de *Sándwich de jamón y queso*.
2. Pulsas el icono de calculadora (**`🧮` Conteo físico**) y escribes que en el mostrador realmente hay `22`.
3. NexoBiz descuenta las `3` unidades faltantes al costo promedio y las clasifica automáticamente como **`faltante de inventario`** para que el **Auditor** lo reporte al dueño.

### Cómo leer la clasificación ABC
* **Clase A (verde):** Los productos estrella que generan el **80 % de tus ingresos**. Nunca deben agotarse.
* **Clase B (azul):** Productos de rotación media (siguiente **15 %** de ingresos).
* **Clase C (gris):** Productos de baja rotación (**5 %** restante). Si no se venden en 30 días, el sistema los marca como capital inmovilizado.

---

## 6. Compras y Órdenes de Reposición Automáticas

En **📥 Compras** ocurren dos procesos clave:

### Ejemplo 1: Compra con recálculo de costo promedio
* Tienes `10` botellas de aceite con costo promedio de `900 CUP`.
* Compras `10` botellas nuevas a `1.000 CUP` pagando por **Banco / transferencia**.
* Al pulsar **«Guardar compra»**, NexoBiz:
  1. Suma `10` unidades al stock (total `20`).
  2. Recalcula el nuevo costo promedio: `(10 × 900 + 10 × 1.000) ÷ 20 = 950 CUP`.
  3. Descuenta `10.000 CUP` de la cuenta **Banco**.

### Ejemplo 2: Órdenes de compra sugeridas en 1 clic
* Pulsa **«✨ Sugerir órdenes»** (o aprueba una propuesta del Jefe de Inventario en *Decisiones*).
* NexoBiz calcula la velocidad de venta diaria de los últimos 30 días, suma los días que tarda el proveedor (`lead time`) y agrupa automáticamente los productos por proveedor.
* Cuando llegue el camión del proveedor, pulsas **«✔ Recibir»** en la orden pendiente, confirmas precios/cantidades y entra todo al inventario de golpe.

---

## 7. Ventas, Descuentos y Ventas a Crédito

En **💰 Ventas** registras las operaciones diarias:

### Ejemplo 1: Venta rápida de mostrador en efectivo
1. Pulsa **«+ Nueva venta»**, deja Cliente en `Mostrador` y Pago en `Efectivo`.
2. Selecciona `2 × Café con leche (350)` y `1 × Croissant (220)`.
3. El cuadro inferior muestra en tiempo real: **Total a cobrar: `920 CUP`**, **Ganancia bruta estimada: `610 CUP` (66,3 %)**.
4. Al guardar, descuenta el stock al costo promedio y suma `920 CUP` al **Efectivo (caja)**.

### Ejemplo 2: Venta a crédito (fiado) a un cliente frecuente
1. En Cliente escribe `Hostal Brisas` y cambia Forma de pago a **`Crédito (fiado)`**.
2. Selecciona fecha límite de pago (por ejemplo, dentro de 15 días) y guarda.
3. La venta suma a tus ingresos del período, pero **no entra a caja todavía**: crea automáticamente una cuenta en **📑 Cobros y pagos** para que el Tesorero le haga seguimiento.

---

## 8. Gastos Fijos vs. Variables y Punto de Equilibrio

En **🧾 Gastos** es fundamental elegir bien el **Tipo de gasto**:
* **Fijo (todos los meses):** Alquiler (`60.000 CUP`), Salarios (`90.000 CUP`), Electricidad (`18.000 CUP`).
* **Variable (depende de ventas):** Gas licuado (`7.500 CUP`), Vasos y servilletas (`5.000 CUP`), Transporte.

### Ejemplo práctico de por qué importa
Si tus gastos fijos al mes son `168.000 CUP` y tu margen de contribución es del `56 %`, NexoBiz calcula que tu **Punto de Equilibrio** es `300.000 CUP/mes` (`10.000 CUP/día`). Todo lo que vendas por encima de `10.000 CUP` al día es ganancia neta real.

---

## 9. Caja, Bancos, Transferencias y Arqueos

En **💵 Caja** controlas por separado el **Efectivo físico en gaveta** y el **Saldo en Banco / Transferencia**.

### Ejemplo 1: Registrar saldo inicial o aporte del dueño
* Pulsa **«± Entrada / retiro»** → Tipo: `Entrada (aporte / saldo inicial)` → Cuenta: `Efectivo` → Monto: `150.000` → Concepto: `Saldo inicial de caja`.

### Ejemplo 2: Depositar efectivo en el banco
* Cuando se acumula mucho efectivo en el local, pulsa **«⇄ Transferir / depositar»** → Desde: `Efectivo` → Hacia: `Banco` → Monto: `100.000`. Mueve el saldo sin alterar tus ingresos ni gastos.

### Ejemplo 3: Arqueo de cierre de turno
1. Al cerrar el día, pulsa **«🧮 Hacer arqueo»**.
2. El sistema indica: *"Según el sistema debe haber `48.500 CUP` en efectivo"*.
3. Cuentas los billetes y hay `45.000 CUP`. Escribes `45000` y guardas.
4. NexoBiz registra una diferencia de **`−3.500 CUP`**, ajusta la caja real y envía una alerta roja al **Auditor** y al **Director General**.

---

## 10. Cuentas por Cobrar y por Pagar

En **📑 Cobros y pagos**:
* **Por cobrar:** Lista cada cliente que te debe dinero y los días de atraso. Al pulsar **«WhatsApp»**, NexoBiz redacta un recordatorio amable con el monto exacto y al pulsar **«Cobrar»** ingresa el dinero a Efectivo o Banco.
* **Por pagar:** Muestra las facturas a proveedores y gastos pendientes, destacando en rojo las vencidas y en amarillo las que vencen en los próximos 7 días.

---

## 11. El Consejo de 7 Agentes de IA (Cómo trabajan y casos reales)

Pulsa **«🧭 Reunir al consejo»** en la barra superior (o programa el **Piloto automático** cada 6 horas en **🧭 Consejo de agentes**).

### Qué analiza cada especialista
1. **📒 Contador y Analista Financiero:** Evalúa utilidad neta, crecimiento vs. período anterior, categoría de mayor gasto y punto de equilibrio.
2. **💵 Tesorero:** Vigila cuántos días de gastos fijos cubre la caja, detecta exceso de efectivo expuesto a robo, calcula el **retiro máximo sostenible del dueño** sin descapitalizar el negocio y prioriza cobros vencidos.
3. **📦 Jefe de Inventario y Compras:** Calcula órdenes de reposición exactas por proveedor, detecta productos sin movimiento (capital parado) y alerta si la merma supera tu umbral.
4. **📈 Gerente Comercial y de Precios:** Aplica análisis ABC, detecta productos vendidos por debajo del costo o con margen bajo (< 20 %), identifica el mejor y peor día de la semana y sugiere combos.
5. **🛡️ Auditor de Control Interno:** Cruza arqueos con faltantes, merma por robo, ventas bajo costo, días sin registros e integridad matemática del kardex.
6. **🎯 Estratega y Planificador:** Proyecta el cierre del mes según el ritmo por día de la semana, compara contra tu meta mensual y ejecuta 6 escenarios matemáticos para decirte **cuál es la palanca #1 del mes**.
7. **🧭 Director General:** Sintetiza los 6 informes, resuelve contradicciones (por ejemplo, si Inventario pide comprar mercancía pero Tesorería alerta falta de liquidez, prioriza solo productos clase A urgentes) y entrega el plan para **HOY, ESTA SEMANA y ESTE MES**.

---

## 12. Hablar con el Director General (Chat con Herramientas)

Entra en **💬 Hablar con el Director**. A diferencia de un chat genérico, el Director tiene **20 herramientas internas** (`resumen_periodo`, `producto`, `reposicion`, `ranking_productos`, `simular`, `anomalias`, `consultar_agente`, etc.) para consultar tu base de datos en vivo antes de responder.

### Ejemplos de preguntas que puedes hacerle
* *"¿Cómo va el negocio hoy comparado con mi meta del mes?"*
* *"¿Cuánto puedo retirar este mes para mí sin poner en riesgo los pagos de la próxima semana?"*
* *"¿Qué pasa con mi utilidad mensual si subo los precios un 8 % aunque pierda un 3 % de ventas?"*
* *"Pregúntale al Auditor y al Jefe de Inventario dónde estamos teniendo más pérdidas."*
* *"Prepárame un plan concreto para levantar las ventas los domingos."*

---

## 13. Bandeja de Decisiones Ejecutables

En **✅ Decisiones** aparecen las propuestas priorizadas por impacto económico mensual (`≈ X CUP/mes`).

### Ejemplos de ejecución en 1 clic
* **Crear orden de compra:** Si apruebas *"Orden de compra a Panadería Sol (3 productos, 14.200 CUP)"*, NexoBiz crea la orden lista en **Compras** sin que tengas que digitarla.
* **Aplicar ajuste de precio:** Si apruebas *"Subir precio de Batido de mamey de 380 a 450 CUP"*, actualiza el precio del producto en **Inventario** y guarda el historial del cambio.
* **Preparar cobro:** Abre directamente el mensaje de WhatsApp listo para cobrarle al cliente moroso.

---

## 14. Informes Económicos y Simulador "¿Qué pasa si…?"

En **📊 Informes** tienes:
1. **Estado de Resultados completo** (7, 30, 90 o 365 días) listo para **Imprimir / Guardar como PDF**.
2. **Desglose del Puntaje de Salud (0 a 100):** Muestra exactamente cuántos puntos tienes en Rentabilidad, Liquidez, Crecimiento, Merma, Abastecimiento, Cobranza y Equilibrio.
3. **Simulador “¿Qué pasa si…?”:** Mueve los deslizadores de *Precios de venta*, *Unidades vendidas*, *Costo de proveedores*, *Gastos fijos* y *Merma* para ver al instante cómo cambia tu utilidad mensual antes de tomar una decisión real.
4. **Gráficas por día de la semana y hora del día:** Identifica tus horas pico para reforzar personal y tus días flojos para lanzar promociones.

---

## 15. Licencia de 15 días de prueba y activación

* **Prueba gratuita de 15 días:** Empieza a contar automáticamente el primer día que abres NexoBiz 5.1 en tu computadora, con todas las funciones y agentes desbloqueados.
* **Cómo activar tu licencia definitiva:**
  1. Haz clic en la píldora superior **`Prueba: X días`** o ve a **⚙️ Configuración → 🔐 Licencia**.
  2. Copia tu **ID único de equipo** (formato `NB-XXXX-XXXX-XXXX`).
  3. Envíalo a **HiSpaNet** por WhatsApp (**+53 5 5081288**) o correo (**corderorauly@gmail.com**).
  4. Pega el código de activación recibido (`NB1.…`) y pulsa **«✔ Activar licencia»**.
* **Reglas:** Cada licencia está vinculada al hardware de ese equipo. Si actualizas NexoBiz en la misma PC, la licencia se mantiene activa.

---

## 16. Respaldos, Apagones y Solución de Problemas

### Protección ante apagones
* Cuando inicias NexoBiz mediante **`lanzar_nexobiz.bat`**, cada registro se guarda inmediatamente en `datos/nexobiz_db.json` y se crea una copia automática por día en `datos/copias/`.
* Adicionalmente, en **⚙️ Configuración → 💾 Datos y respaldo** puedes descargar copias manuales `.json` o exportar tus ventas a `.csv` para Excel.

### Solución rápida de problemas frecuentes
* **El indicador superior dice `Solo navegador` en lugar de `Guardado en disco`:** Abriste `NexoBiz.html` con doble clic directo. Ciérralo y ejecuta **`lanzar_nexobiz.bat`**.
* **El indicador de IA dice `Sin IA (modo reglas)`:** Asegúrate de haber ejecutado **`instalar_motores_ia_nexobiz.bat`** al menos una vez, o abre **Configuración → IA y modelos** y pulsa **«🔍 Detectar automáticamente»**.
* **Quiero empezar limpio después de probar la demo:** Ve a **⚙️ Configuración → 💾 Datos y respaldo** y pulsa **«🗑️ Empezar desde cero»**.

---

**NexoBiz 5.1 · Desarrollado por HiSpaNet**
Soporte, licencias y consultoría: WhatsApp **+53 5 5081288** · **corderorauly@gmail.com**
