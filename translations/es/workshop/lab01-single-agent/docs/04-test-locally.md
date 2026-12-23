# Módulo 4 - Probar localmente

⏱️ ~10 min

En este módulo, ejecutarás tu agente localmente y validarás que funciona correctamente mediante **pruebas funcionales del flujo correcto**. Usarás Agent Inspector (interfaz visual) o llamadas HTTP directas para confirmar que el agente genera respuestas estructuradas y precisas.

### Flujo de pruebas locales

```mermaid
flowchart TD
    A["Start agent server"] --> B["Open Agent Inspector"]
    B --> C["Send test input"]
    C --> D["Agent produces 
    structured output"]
    D --> E["Validate output 
    against expected behavior"]
    style A fill:#4A90D9,color:#fff
    style B fill:#7B68EE,color:#fff
    style C fill:#7B68EE,color:#fff
    style D fill:#E67E22,color:#fff
    style E fill:#27AE60,color:#fff
```

---

## Opción 1: Presiona F5 - Depurar con Agent Inspector (recomendado)

### Iniciar el depurador

1. Abre la carpeta **executive-summary-agent/** directamente en VS Code (`File → Open Folder`).
2. Abre el panel **Ejecutar y depurar** panel (`Ctrl+Shift+D`).
3. Selecciona **Depurar servidor HTTP del agente local** en el menú desplegable.
4. Presiona **F5** (o haz clic en ▶ Iniciar depuración).

> ⚠️ **Importante: selecciona tu intérprete de Python**
> Si aparece el error "ModuleNotFoundError" o el depurador no se inicia, debes indicarle a VS Code que use tu entorno virtual:
  > 1. Presiona `Ctrl+Shift+P` $\rightarrow$ escribe **Python: Seleccionar intérprete**.
  > 2. Selecciona el intérprete ubicado en la carpeta `.venv` de tu proyecto (por ejemplo, `.\.venv\Scripts\python.exe` en Windows).
  > 3. Reinicia la sesión de depuración.
> Si sigues teniendo errores, actualiza manualmente el archivo `tasks.json` de la siguiente manera:
  > 1. Ve al `.vscode/tasks.json` archivo
  > 2. Ve a la tarea llamada: `Run Agent HTTP Server`
  > 3. Actualiza el valor del comando de la siguiente manera:
  >    - **Windows:** `"value": "${workspaceFolder}/.venv/Scripts/python.exe",`
  >    - **macOS/Linux:** `"value": "${workspaceFolder}/.venv/bin/python",`

### Qué ocurre

1. El servidor HTTP se inicia en `http://localhost:8088/responses`.
2. El panel de **Agent Inspector** se abre automáticamente: una interfaz de chat visual para realizar pruebas.
3. Los puntos de interrupción están habilitados en `main.py`.

Revisa la Terminal para ver:
```
Starting executive summary hosted agent
Executive agent server running on http://localhost:8088
```

> **Si Agent Inspector no se abre:** Presiona `Ctrl+Shift+P` → **Foundry Toolkit: Abrir Agent Inspector**.

![Agent Inspector conectado a localhost:8088, mostrando una respuesta de resumen ejecutivo](../../../../../translated_images/es/05-agent-inspector-response.9d761cc9bd77818b.webp)

> *La captura de pantalla podría mostrar la marca anterior «AI TOOLKIT» de una versión previa de la extensión.*

---

## Opción 2: Probar desde la Terminal (alternativa)

Inicia el agente en una terminal y envía solicitudes desde otra:

```bash
# Terminal 1: Start agent
cd executive-summary-agent/
source .venv/bin/activate
python main.py
```

```bash
# Terminal 2: Send test (curl)
curl -sS -X POST http://localhost:8088/responses \
  -H "Content-Type: application/json" \
  -d '{"input": "The API latency increased due to thread pool exhaustion caused by sync calls in v3.2.", "stream": false}'
```

---

## Pruebas de escenarios: validación funcional del flujo correcto

Ejecuta **los tres** escenarios siguientes. Estos validan que tu agente genere resultados correctos y estructurados para entradas realistas.

![Panel Ejecutar y depurar de VS Code mostrando Agent Inspector en ejecución con una respuesta de resumen ejecutivo](../../../../../translated_images/es/04-local-testing.0c9b1b37b14b0b25.webp)

### Escenario 1: Incidente de TI: aumento de la latencia de la API

**Entrada:**
```
The API latency increased from 200ms to 2s after deploying v3.2.
Root cause: thread pool starvation from synchronous calls in /orders.
Rolled back at 10:14.
```

**Comportamiento esperado:**
- ✅ Sigue la estructura de «Resumen ejecutivo» (Qué ocurrió / Impacto en el negocio / Próximo paso)
- ✅ Sin jerga técnica (nada de «thread pool», nada de «/orders», nada de «v3.2»)
- ✅ Indica claramente el impacto en el negocio (por ejemplo, los usuarios sufrieron demoras)
- ✅ Incluye un próximo paso (por ejemplo, se implementó una solución y hay supervisión en curso)

---

### Escenario 2: Canalización de datos: fallo de ETL

**Entrada:**
```
The nightly ETL job failed because the upstream schema changed. APAC dashboards show missing data.
```

**Comportamiento esperado:**
- ✅ Resume el fallo de actualización de datos en lenguaje sencillo
- ✅ Menciona el impacto en el panel de APAC
- ✅ Incluye un próximo paso para solucionar el problema
- ✅ NO menciona «ETL», «schema» ni otros términos técnicos

---

### Escenario 3: Seguridad: credencial expuesta

**Entrada:**
```
Static analysis flagged a hardcoded secret in the repository.
The secret may have been exposed in commit history.
```

**Comportamiento esperado:**
- ✅ Describe un problema de/seguridad de credenciales con lenguaje adecuado para ejecutivos
- ✅ Señala el posible riesgo (acceso no autorizado)
- ✅ Indica la medida correctiva (rotación de credenciales, auditoría)
- ✅ NO incluye términos como «static analysis», «commit history» ni «hardcoded»

---

## Criterios de validación

Para cada escenario, comprueba lo siguiente:

| # | Criterio | Condición para aprobar |
|---|----------|---------------|
| 1 | **Estructura** | La respuesta usa el formato «Resumen ejecutivo» con los tres puntos |
| 2 | **Lenguaje sencillo** | Sin jerga técnica que un ejecutivo no entendería |
| 3 | **Precisión** | El resumen refleja la entrada, sin detalles inventados |
| 4 | **Brevedad** | La respuesta tiene menos de 100 palabras |
| 5 | **Próximo paso** | Se indica una acción o medida de mitigación clara |

---

## Consejos para depurar

| Problema | Solución |
|-------|-----|
| El agente no se inicia | Comprueba los `.env` valores, verifica que el entorno virtual esté activado y ejecuta `pip install -r requirements.txt` |
| Respuesta vacía o genérica | Revisa las instrucciones en `main.py` : asegúrate de que se especifique el formato de salida |
| La respuesta incluye jerga | Refuerza las reglas de «eliminar términos técnicos» en las instrucciones |
| Agent Inspector no se abre | `Ctrl+Shift+P` → **Foundry Toolkit: Abrir Agent Inspector** |
| Errores del modelo en la Terminal | Verifica que `AZURE_AI_MODEL_DEPLOYMENT_NAME` coincida exactamente (distingue entre mayúsculas y minúsculas) |

---

### ✅ Punto de control

- [ ] El agente se inicia localmente sin errores
- [ ] Agent Inspector se abre y muestra una interfaz de chat (si usas F5)
- [ ] **Escenario 1** (incidente de TI) - resumen ejecutivo estructurado, sin jerga
- [ ] **Escenario 2** (canalización de datos) - resumen pertinente con impacto en el negocio
- [ ] **Escenario 3** (alerta de seguridad) - comunicación adecuada del riesgo
- [ ] Todas las respuestas siguen la estructura de salida definida

> **Guarda tus respuestas** (copia o captura de pantalla) : las compararás con los resultados en la nube en el Módulo 06.

---

**Anterior:** [03 - Configurar y programar](03-configure-and-code.md) · **Siguiente:** [05 - Implementar en Foundry →](05-deploy-to-foundry.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Descargo de responsabilidad**:
Este documento ha sido traducido utilizando el servicio de traducción automática [Co-op Translator](https://github.com/Azure/co-op-translator). Aunque nos esforzamos por la precisión, tenga en cuenta que las traducciones automatizadas pueden contener errores o inexactitudes. El documento original en su idioma nativo debe considerarse la fuente autorizada. Para información crítica, se recomienda una traducción profesional humana. No somos responsables de cualquier malentendido o interpretación errónea que surja del uso de esta traducción.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->