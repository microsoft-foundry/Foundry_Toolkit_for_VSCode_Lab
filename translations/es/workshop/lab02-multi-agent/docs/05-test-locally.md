# Módulo 5: Probar localmente

⏱️ ~15 min

En este módulo, ejecutarás el flujo de trabajo multiagente localmente, lo probarás con Agent Inspector y verificarás que los cuatro agentes y la herramienta MCP funcionen correctamente antes de implementarlos.

---

## Paso 1: Iniciar el servidor de agentes

### Opción A: Usar la tarea de VS Code (recomendado)

1. Abre `workshop/lab02-multi-agent/PersonalCareerCopilot/` como carpeta de VS Code.
2. Pulsa `Ctrl+Shift+P` → escribe **Tasks: Run Task** → selecciona **Run Agent HTTP Server**.
3. La tarea inicia el servidor con debugpy conectado en el puerto `5679` y el agente en el puerto `8088`.
4. Espera a que el resultado muestre el mensaje de inicio, seguido del mensaje de disponibilidad del propio servidor (pueden aparecer otras líneas de registro entre ambos):

```
INFO:resume-job-fit:Starting Resume -> Job Fit Evaluator HTTP server...
...
INFO:hypercorn.error:Running on http://0.0.0.0:8088 (CTRL + C to quit)
```

### Opción B: Usar F5 (modo de depuración)

1. Pulsa `F5` → selecciona **Debug Local Agent HTTP Server**.
2. El servidor se inicia con compatibilidad total con puntos de interrupción; es útil para inspeccionar las respuestas de MCP o los resultados de los agentes.

---

## Paso 2: Abrir Agent Inspector

1. Pulsa `Ctrl+Shift+P` → escribe **Foundry Toolkit: Open Agent Inspector**.
2. Agent Inspector se abre como un panel de VS Code conectado a `http://localhost:8088`.
3. Deberías ver la interfaz del agente lista para aceptar mensajes.

![Agent Inspector abierto y listo: Playground muestra el mensaje de bienvenida](../../../../../translated_images/es/04-debug-console-matching-input.ed5c06395e25aec0.webp)

> **Si Agent Inspector no se abre:** Asegúrate de que el servidor se haya iniciado por completo (que aparezca el registro `Running on http://0.0.0.0:8088` log). Si el puerto 5679 está ocupado, consulta [Módulo 8: Solución de problemas](08-troubleshooting.md).

---

## Paso 2b: (Opcional) Abrir Workflow Visualizer

Foundry Toolkit incluye un **Workflow Visualizer** en tiempo real que muestra cómo interactúan los agentes mientras se ejecuta el grafo. Es especialmente útil para depurar sistemas multiagente.

1. Pulsa `Ctrl+Shift+P` → escribe **Foundry Toolkit: Open Visualizer for Hosted Agents**.
2. Se abrirá una nueva pestaña de VS Code con el grafo de ejecución en tiempo real.
3. Al enviar mensajes en Agent Inspector, el visualizador se actualiza automáticamente: los nodos verdes indican los agentes que han finalizado y las aristas animadas muestran el flujo de datos entre ellos.

> **Conflicto de puertos:** Si el puerto del visualizador ya está en uso, cámbialo en Configuración de VS Code → **Extensiones** → **Microsoft Foundry Configuration** → **Hosted Agents: Visualizer Port**.

---

## Paso 3: Ejecutar pruebas de humo

Ejecuta estas dos pruebas en orden. Cada una prueba una parte progresivamente mayor del flujo de trabajo.

### Prueba 1: Currículum básico + descripción del puesto

Pega lo siguiente en Agent Inspector:

```
Resume:
Jane Doe
Senior Software Engineer with 5 years of experience in Python, Django, and AWS.
Built microservices handling 10K+ requests/second. Led a team of 4 developers.
Certifications: AWS Solutions Architect Associate.
Education: B.S. Computer Science, State University.

Job Description:
Senior Cloud Engineer at Contoso Ltd.
Required: Python, Azure, Kubernetes, Terraform, CI/CD pipelines.
Preferred: Go, monitoring (Prometheus/Grafana), cost optimization.
Experience: 5+ years in cloud infrastructure.
Certifications: Azure Solutions Architect Expert preferred.
```

**Estructura de salida esperada:**

La respuesta debe incluir los resultados de los cuatro agentes, en este orden:

1. **Resultado de Resume Parser** - Dos secciones etiquetadas: `[PARSED RESUME]` (perfil del candidato con habilidades agrupadas) y `[JOB DESCRIPTION PASS-THROUGH]` (texto literal de la descripción del puesto que alimenta al JD Agent)
2. **Resultado de JD Agent** - Requisitos estructurados con las habilidades obligatorias y preferidas separadas
3. **Resultado de Matching Agent** - Puntuación de ajuste (0-100) con desglose, habilidades coincidentes, habilidades que faltan y brechas
4. **Resultado de Gap Analyzer** - Una tarjeta de brecha individual por cada habilidad que falte, cada una con URL de Microsoft Learn

![Agent Inspector muestra la respuesta completa con la puntuación de ajuste, las tarjetas de brechas y las URL de Microsoft Learn](../../../../../translated_images/es/05-inspector-test1-complete-response.8c63a52995899333.webp)

![Panel de respuesta de Agent Inspector con recursos de aprendizaje y enlaces de Microsoft Learn](../../../../../translated_images/es/04-inspector-streaming-output.df2781aaa02df6bc.webp)

### Qué verificar en la prueba 1

| Comprobación | Resultado esperado | ¿Correcto? |
|-------|----------|-------|
| La respuesta incluye una puntuación de ajuste | Número entre 0 y 100 con desglose | |
| Se enumeran las habilidades coincidentes | Python, CI/CD (parcial), etc. | |
| Se enumeran las habilidades que faltan | Azure, Kubernetes, Terraform, etc. | |
| Hay tarjetas de brechas para cada habilidad que falta | Una tarjeta por habilidad | |
| Se incluyen URL de Microsoft Learn | Enlaces `learn.microsoft.com` reales | |
| No hay mensajes de error en la respuesta | Salida estructurada y sin errores | |

### Prueba 2: Caso límite: candidato con gran ajuste

Pega un currículum que coincida estrechamente con la descripción del puesto para comprobar cómo GapAnalyzer gestiona los casos de gran ajuste:

```
Resume:
Alex Chen
Senior Cloud Engineer with 7 years of experience.
Skills: Python, Azure (AKS, Functions, DevOps), Kubernetes, Terraform, CI/CD (GitHub Actions, Azure Pipelines), Go, Prometheus, Grafana, cost optimization.
Certifications: Azure Solutions Architect Expert, Azure DevOps Engineer Expert.
Led infrastructure migration to Azure for 3 enterprise clients.
Education: M.S. Computer Science, Tech University.

Job Description:
Senior Cloud Engineer at Contoso Ltd.
Required: Python, Azure, Kubernetes, Terraform, CI/CD pipelines.
Preferred: Go, monitoring (Prometheus/Grafana), cost optimization.
Experience: 5+ years in cloud infrastructure.
Certifications: Azure Solutions Architect Expert preferred.
```

**Comportamiento esperado:**
- La puntuación de ajuste debe ser **80+** (coinciden la mayoría de las habilidades)
- Las tarjetas de brechas deben centrarse en el perfeccionamiento/y la preparación para entrevistas, no en el aprendizaje de los fundamentos
- Las instrucciones de GapAnalyzer dicen: «Si la puntuación de ajuste >= 80, céntrate en el perfeccionamiento/y la preparación para entrevistas»

---

## Paso 4: Probar con tus propios datos (opcional)

Prueba a pegar tu propio currículum y una descripción real de un puesto. Esto ayuda a verificar que:

- Los agentes gestionan distintos formatos de currículum (cronológico, funcional, híbrido)
- JD Agent gestiona distintos estilos de descripciones de puestos (viñetas, párrafos, estructuradas)
- La herramienta MCP devuelve recursos pertinentes para habilidades reales
- Las tarjetas de brechas se personalizan según tus antecedentes específicos

> **Privacidad: ruta A (Foundry en la nube):** El texto del currículum y de la descripción del puesto se envía a tu implementación de Azure OpenAI para la inferencia. La infraestructura del taller no lo registra ni lo almacena. Usa nombres ficticios (por ejemplo, «Jane Doe») si lo prefieres.
>
> **Privacidad: ruta B (Foundry Local):** Las inferencias de los cuatro agentes se ejecutan por completo en tu dispositivo. El texto de tu currículum y de la descripción del puesto **nunca sale de tu equipo**. La única llamada saliente es la que hace la herramienta MCP para obtener recursos de `https://learn.microsoft.com/api/mcp`; esa consulta solo contiene el nombre de la habilidad, no tus datos personales.

---

### Punto de control

- [ ] El servidor se inició correctamente en el puerto `8088` (el registro muestra `Running on http://0.0.0.0:8088`)
- [ ] Agent Inspector se abrió y se conectó al agente
- [ ] Prueba 1: respuesta completa con puntuación de ajuste, habilidades coincidentes y/habilidades que faltan, tarjetas de brechas y URL de Microsoft Learn
- [ ] Prueba 2: el candidato con gran ajuste obtiene una puntuación de 80 o más y recomendaciones centradas en el perfeccionamiento
- [ ] Están presentes todas las tarjetas de brechas (una por cada habilidad que falta, sin truncamiento)
- [ ] No hay errores ni seguimientos de pila en el terminal del servidor

---

**Anterior:** [04: Patrones de orquestación](04-orchestration-patterns.md) · **Siguiente:** [06: Implementar en Foundry →](06-deploy-to-foundry.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Descargo de responsabilidad**:
Este documento ha sido traducido utilizando el servicio de traducción automática [Co-op Translator](https://github.com/Azure/co-op-translator). Aunque nos esforzamos por la precisión, tenga en cuenta que las traducciones automatizadas pueden contener errores o inexactitudes. El documento original en su idioma nativo debe considerarse la fuente autorizada. Para información crítica, se recomienda una traducción profesional humana. No somos responsables de cualquier malentendido o interpretación errónea que surja del uso de esta traducción.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->