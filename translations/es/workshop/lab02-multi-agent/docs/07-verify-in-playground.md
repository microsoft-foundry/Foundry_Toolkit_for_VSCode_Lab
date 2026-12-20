# Módulo 7 - Verificar en Playground

⏱️ ~10 min

En este módulo, probarás el flujo de trabajo multiagente implementado en VS Code y Foundry Portal para confirmar que el agente se comporta igual que en las pruebas locales.

---

## ¿Por qué volver a probar después de implementar?

El entorno alojado se diferencia del local en algunos aspectos importantes:

| | Local | Alojado |
|--|-------|--------|
| **Identidad** | Tu inicio de sesión personal (`DefaultAzureCredential`) | Identidad de Entra dedicada por agente (aprovisionada automáticamente durante la implementación) |
| **Punto de conexión** | `http://localhost:8088/responses` | URL administrada por Foundry Agent Service |
| **Red** | Tu equipo → Azure OpenAI + MCP | Red troncal de Azure (menor latencia) |

Una variable de entorno mal configurada, un problema de RBAC o una llamada saliente de MCP bloqueada se manifestarían aquí primero.

---

## Opción A: Probar en VS Code Playground (recomendado como primer paso)

### Paso 1: Acceder al agente alojado

1. Haz clic en el icono de **Foundry Toolkit** en la barra de actividad.
2. En **My Resources**, haz clic en **Agents** dentro de tu proyecto, selecciona la pestaña **Hosted Agent** y luego haz clic en tu agente.

![Playground del agente alojado abierto en la pestaña Details, con Deployment Details mostrando el estado del agente como Running](../../../../../translated_images/es/06-foundry-sidebar-agent-status.a45994bfb5c21284.webp)

### Paso 2: Comprobar el estado

1. El **Playground del agente alojado** se abre en la pestaña **Details** .
2. Comprueba que **Deployment Details** → **Status** sea **active** (VS Code puede mostrar "Running" o "Started"; ambos indican que está listo).

### Paso 3: Abrir Playground

1. Haz clic en la pestaña **Playground** .
2. Se abre una ventana de chat en una pestaña de VS Code.

### Paso 4: Ejecutar las pruebas básicas

Ejecuta las tres pruebas básicas siguientes: la prueba 1 reutiliza el prompt del [Módulo 5](05-test-locally.md). Escribe cada mensaje en el cuadro de entrada de Playground y pulsa **Send** (o **Enter**).

#### Prueba 1 - Currículum completo + descripción del puesto (flujo estándar)

Pega el prompt completo del currículum y la descripción del puesto del Módulo 5, prueba 1 (Jane Doe + Senior Cloud Engineer en Contoso Ltd).

**Resultado esperado:**
- Puntuación de adecuación con desglose del cálculo (escala de 100 puntos)
- Sección de habilidades coincidentes
- Sección de habilidades faltantes
- **Una tarjeta de brecha por cada habilidad faltante** con URL de Microsoft Learn
- Hoja de ruta de aprendizaje con cronograma

#### Prueba 2 - Prueba rápida (entrada mínima)

```
RESUME: 3 years Python developer, knows Django and PostgreSQL, no cloud experience.

JOB: Cloud DevOps Engineer requiring AWS, Kubernetes, Terraform, CI/CD. 5 years needed.
```

**Resultado esperado:**
- Puntuación de adecuación más baja (< 40)
- Evaluación honesta con una ruta de aprendizaje por etapas
- Varias tarjetas de brechas (AWS, Kubernetes, Terraform, CI/CD, brecha de experiencia)

#### Prueba 3 - Candidato con alta adecuación

```
RESUME:
10 years Azure Cloud Architect. AZ-305 certified. Expert in AKS, Terraform, Azure DevOps, 
Azure Functions, Helm, Prometheus, Grafana, Python, Go. Led platform team of 8.

JOB:
Senior Cloud Engineer. Required: AKS, Terraform, Azure DevOps, Python. Preferred: Helm, Go.
5+ years experience. AZ-305 preferred.
```

**Resultado esperado:**
- Puntuación de adecuación alta (≥ 80)
- Enfoque en la preparación para entrevistas y el perfeccionamiento
- Pocas tarjetas de brechas o ninguna
- Cronograma breve centrado en la preparación

### Paso 5: Comparar con los resultados locales

Abre tus notas o la pestaña del navegador del Módulo 5 donde guardaste las respuestas locales. Para cada prueba:

- ¿Tiene la respuesta la **misma estructura** (puntuación de adecuación, tarjetas de brechas, hoja de ruta)?
- ¿Sigue la **misma rúbrica de puntuación** (desglose de 100 puntos)?
- ¿Siguen apareciendo las **URL de Microsoft Learn** en las tarjetas de brechas?
- ¿Hay **una tarjeta de brecha por cada habilidad faltante** (sin truncar)?

> **Las pequeñas diferencias de redacción son normales** : el modelo no es determinista. Céntrate en la estructura, la coherencia de las puntuaciones y el uso de herramientas MCP.

---

## Opción B: Probar en Foundry Portal

El [Foundry Portal](https://ai.azure.com) ofrece un Playground web útil para compartir con compañeros de equipo o partes interesadas.

### Paso 1: Abrir Foundry Portal

1. Abre el navegador y accede a [https://ai.azure.com](https://ai.azure.com).
2. Inicia sesión con la misma cuenta de Azure que has usado durante todo el taller.

### Paso 2: Acceder al proyecto

1. En la página principal, busca **Recent projects** en la barra lateral izquierda.
2. Haz clic en el nombre de tu proyecto (por ejemplo, `workshop-agents`).
3. Si no lo ves, haz clic en **All projects** y búscalo.

### Paso 3: Buscar el agente implementado

1. En la navegación izquierda del proyecto, haz clic en **Build** → **Agents** (o busca la sección **Agents** .).
2. Deberías ver una lista de agentes. Busca tu agente implementado (por ejemplo, `PersonalCareerCopilot`).
3. Haz clic en el nombre del agente para abrir su página de detalles.

### Paso 4: Abrir Playground

1. La página del agente se abre en la pestaña **Playground** . Si hay otra pestaña seleccionada, haz clic en **Playground**.
2. Comprueba que el selector **Version** de la parte superior derecha muestre la versión que acabas de implementar.
3. Se abre una interfaz de chat.

### Paso 5: Ejecutar las mismas pruebas básicas

Repite las 3 pruebas de la sección anterior de VS Code Playground. Compara cada respuesta tanto con los resultados locales (Módulo 5) como con los resultados de VS Code Playground (opción A anterior).

---

## Verificación específica del sistema multiagente

Además de comprobar el funcionamiento básico, verifica estos comportamientos específicos del sistema multiagente:

### Ejecución de herramientas MCP

| Comprobación | Cómo verificar | Condición para aprobar |
|-------|---------------|----------------|
| Las llamadas MCP se ejecutan correctamente | Las tarjetas de brechas contienen URL de `learn.microsoft.com` . | URL reales, no mensajes alternativos |
| Varias llamadas MCP | Cada brecha de prioridad alta/media tiene recursos | No solo la primera tarjeta de brecha |
| El mecanismo alternativo de MCP funciona | Si faltan URL, comprueba si hay texto alternativo | El agente sigue generando tarjetas de brechas (con o sin URL) |

### Coordinación de agentes

| Comprobación | Cómo verificar | Condición para aprobar |
|-------|---------------|----------------|
| Se ejecutaron los 4 agentes | La salida contiene la puntuación de adecuación Y las tarjetas de brechas | La puntuación proviene de MatchingAgent y las tarjetas de GapAnalyzer |
| Ejecución secuencial | El tiempo de respuesta es razonable (< 2 min) | Si es > 3 min, comprueba si hay errores en el registro de la terminal |
| Integridad del flujo de datos | Las tarjetas de brechas hacen referencia a habilidades del informe de coincidencias | Sin habilidades inventadas que no figuren en la descripción del puesto |

---

## Rúbrica de validación

Utiliza esta rúbrica para evaluar el comportamiento alojado del flujo de trabajo multiagente:

| # | Criterios | Condición para aprobar | ¿Aprobado? |
|---|----------|---------------|-------|
| 1 | **Corrección funcional** | El agente responde al currículum y a la descripción del puesto con una puntuación de adecuación y un análisis de brechas | |
| 2 | **Coherencia de la puntuación** | La puntuación de adecuación utiliza una escala de 100 puntos con desglose del cálculo | |
| 3 | **Tarjetas de brechas completas** | Una tarjeta por cada habilidad faltante (sin truncar ni combinar) | |
| 4 | **Integración de herramientas MCP** | Las tarjetas de brechas incluyen URL reales de Microsoft Learn | |
| 5 | **Coherencia estructural** | La estructura de la salida coincide entre las ejecuciones locales y alojadas | |
| 6 | **Tiempo de respuesta** | El agente alojado responde en un plazo de 2 minutos para una evaluación completa | |
| 7 | **Sin errores** | Sin errores HTTP 500, tiempos de espera agotados ni respuestas vacías | |

> Para aprobar, deben cumplirse los 7 criterios en las 3 pruebas básicas en al menos un Playground (VS Code o Portal).

---

## Solución de problemas de Playground

| Síntoma | Causa probable | Solución |
|---------|-------------|-----|
| Playground no se carga | El contenedor no está en estado `active` . | Vuelve al [Módulo 6](06-deploy-to-foundry.md)y verifica el estado de la implementación. Espera si está en `creating` |
| El agente devuelve una respuesta vacía | El nombre de la implementación del modelo no coincide | Comprueba que `agent.yaml` → `environment_variables` → `AZURE_AI_MODEL_DEPLOYMENT_NAME` coincida con el modelo implementado |
| El agente devuelve un mensaje de error | [RBAC](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) permiso no concedido | Asigna **[Foundry User](https://aka.ms/foundry-ext-project-role)** (anteriormente Azure AI User) en el ámbito del proyecto |
| No hay URL de Microsoft Learn en las tarjetas de brechas | Las conexiones salientes de MCP están bloqueadas o el servidor MCP no está disponible | Comprueba si el contenedor puede acceder a `learn.microsoft.com`. Consulta el [Módulo 8](08-troubleshooting.md) |
| Solo hay una tarjeta de brecha (truncada) | Falta el bloque "CRITICAL" en las instrucciones de GapAnalyzer | Revisa el [Módulo 3, paso 2.4](03-configure-agents.md) |
| La puntuación de adecuación difiere enormemente de la local | Se ha implementado un modelo o instrucciones diferentes | Compara las variables de entorno `agent.yaml` con las locales `.env`. Vuelve a implementar si es necesario |
| "Agent not found" en Portal | La implementación aún se está propagando o ha fallado | Espera 2 minutos y actualiza. Si sigue sin aparecer, vuelve a implementar desde el [Módulo 6](06-deploy-to-foundry.md) |

---

### Punto de control

- [ ] Agente probado en VS Code Playground: las 3 pruebas básicas se aprobaron
- [ ] Agente probado en [Foundry Portal](https://ai.azure.com) Playground: las 3 pruebas básicas se aprobaron
- [ ] Las respuestas son estructuralmente coherentes con las pruebas locales (puntuación de adecuación, tarjetas de brechas, hoja de ruta)
- [ ] Las URL de Microsoft Learn están presentes en las tarjetas de brechas (la herramienta MCP funciona en el entorno alojado)
- [ ] Una tarjeta de brecha por cada habilidad faltante (sin truncamiento)
- [ ] Sin errores ni tiempos de espera agotados durante las pruebas
- [ ] Rúbrica de validación completada (se cumplen los 7 criterios)

---

**Anterior:** [06 - Implementar en Foundry](06-deploy-to-foundry.md) · **Siguiente:** [08 - Solución de problemas →](08-troubleshooting.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Descargo de responsabilidad**:
Este documento ha sido traducido utilizando el servicio de traducción automática [Co-op Translator](https://github.com/Azure/co-op-translator). Aunque nos esforzamos por la precisión, tenga en cuenta que las traducciones automatizadas pueden contener errores o inexactitudes. El documento original en su idioma nativo debe considerarse la fuente autorizada. Para información crítica, se recomienda una traducción profesional humana. No somos responsables de cualquier malentendido o interpretación errónea que surja del uso de esta traducción.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->