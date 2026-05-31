# 💼 Gestor Automatizado de Cobranza B2B (Integración LLM)

¡Bienvenido al repositorio del **Gestor Automatizado de Cobranza B2B**! 

Este proyecto implementa una solución de automatización *low-code* diseñada sobre **n8n** para optimizar el ciclo de recuperación de cartera vencida. Utiliza un Modelo de Lenguaje Grande (LLM) como motor de razonamiento lógico para evaluar estados de cuenta y redactar comunicaciones hiper-personalizadas y condicionales.

---

## 🚀 Arquitectura y Flujo de Datos

El sistema opera bajo un pipeline lineal (Outbound Flow) sin necesidad de exponer webhooks públicos, garantizando la seguridad de los datos financieros en un entorno local.

1. **Extracción de Datos (Google Sheets API):** El sistema lee de forma programada o manual una base de datos con las facturas vencidas, extrayendo variables clave como Saldo, Antigüedad de la deuda y Segmento de riesgo.
2. **Motor de Inferencia (OpenAI API - GPT-4o-mini):** Los datos estructurados se inyectan en un *System Prompt* de alta rigidez. El modelo evalúa los días de atraso y ajusta dinámicamente el tono (amistoso para <30 días, urgente para >30 días), devolviendo el mensaje en código HTML puro.
3. **Canal de Despacho (Gmail API):** El orquestador toma el texto generado, mapea el correo del destinatario y dispara el envío automatizado.

---

## 🛠️ Stack Tecnológico

* **Orquestador:** n8n (Despliegue Local / localhost)
* **Integración 1 (Origen):** Google Sheets (OAuth2)
* **Integración 2 (IA):** OpenAI Chat Model (GPT-4o-mini)
* **Integración 3 (Destino):** Gmail API (OAuth2)

---

## 📋 Estructura de la Base de Datos (CRM)

Para que el flujo se ejecute correctamente, la hoja de cálculo de Google Sheets conectada debe contener los siguientes encabezados exactos en la primera fila:

| Columna | Tipo de Dato | Descripción |
| :--- | :--- | :--- |
| **Cliente** | Texto | Nombre de la empresa o razón social. |
| **Factura** | Alfanumérico | Folio del documento pendiente de pago. |
| **Saldo** | Numérico | Monto total adeudado. |
| **Segmento_cartera** | Texto | Días de atraso calculados (ej. "31 a 60 días"). |
| **Email** | Correo | Dirección de contacto del área de cuentas por pagar. |

---

## 🧠 Estrategia de Prompt Engineering

Para garantizar que el LLM no se desvíe del formato corporativo ni genere respuestas rotas en los clientes de correo, se diseñó un *System Prompt* con reglas de comportamiento algorítmico. 

El modelo tiene restricciones absolutas para:
* Operar únicamente devolviendo código HTML.
* Bloquear el uso de saltos de línea estándar (`\n`) forzando el uso estricto de la etiqueta `<br><br>`.
* Iniciar y firmar con plantillas de texto predefinidas, eliminando el riesgo de que la IA invente asuntos o firmas no autorizadas.
* Resaltar montos y folios utilizando etiquetas `<b>`.

---

## ⚙️ Instrucciones de Despliegue

1. Clona este repositorio o descarga el archivo `flujo_cobranza.json`.
2. Abre tu instancia local de **n8n**.
3. Selecciona **Import from File** y carga el JSON.
4. Configura tus credenciales:
   * **Google Sheets y Gmail:** Conecta tu cuenta mediante OAuth2 configurando tu Client ID en Google Cloud Console. (Permite `http://localhost:5678` en los dominios de redirección).
   * **OpenAI:** Pega tu API Key estándar.
5. Haz clic en **Execute Workflow** para correr la primera prueba de envíos.