# Cómo impartir esta sesión

Gracias por impartir esta sesión!

Antes de impartir el taller, por favor:

1. Lee este documento y todos los recursos incluidos de principio a fin.
2. Mira la grabación de la sesión y el recorrido completo del taller de principio a fin.
3. Recorre ambos laboratorios prácticos de principio a fin en tu propio equipo **al menos una vez** antes del evento.
4. Valida tu proyecto de Microsoft Foundry, las implementaciones de modelos y las cuotas.
5. Ponte en contacto con la persona responsable del mantenimiento si algo no está claro.

---

## Resumen del archivo

| Recurso                      | Enlace                                                                             | Descripción                                                                                |
|-------------------------------|----------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------|
| Diapositivas del taller           | [Diapositivas del taller](../../../session-delivery-resources/foundry-toolkit-deck.pptx)                                               | Diapositivas de presentación de este taller, con notas para el presentador y videos de demostración integrados        |
| Grabación de la sesión    | _La persona responsable del mantenimiento la proporcionará_                                               | Grabación de la introducción al taller y del recorrido por las diapositivas                                              |
| Grabación completa del taller | _La persona responsable del mantenimiento la proporcionará_                                               | Grabación completa de ambos laboratorios desde la perspectiva de un participante                              |
| Documentación del taller        | [Repositorio](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab) | Repositorio de código fuente, archivos README de los laboratorios y módulos paso a paso                                       |
| Laboratorio 01: agente único         | [Laboratorio 01](../workshop/lab01-single-agent/README.md)                               | Laboratorio práctico: crear, probar e implementar el agente alojado *Explícalo como si fuera para un directivo* agente     |
| Laboratorio 02: flujo de trabajo multiagente | [Laboratorio 02](../workshop/lab02-multi-agent/README.md)                                | Laboratorio práctico: crear el evaluador de *ajuste entre currículum y puesto* de 4 agentes                     |
| Demostración 1: agente ejecutivo             | [agente del Lab01](../../../workshop/lab01-single-agent/agent)                                              | Demostración del Laboratorio 01: traducir la jerga técnica a un resumen ejecutivo                          |
| Demostración 2: evaluador de ajuste entre currículum y puesto | [CopilotoProfesionalPersonal](../../../workshop/lab02-multi-agent/PersonalCareerCopilot)                     | Demostración del Laboratorio 02: flujo de trabajo de 4 agentes que evalúa el ajuste entre el currículum y el puesto y genera recomendaciones     |

> **Nota para los formadores:** Los enlaces a las diapositivas y los videos se añadirán cuando se publiquen las grabaciones. Hasta entonces, ponte en contacto con la persona responsable del mantenimiento (consulta [Contactos](#contacts)) para obtener los recursos más recientes.

---

## Primeros pasos

En este taller se enseña a los desarrolladores a crear, probar e implementar agentes de IA en **Microsoft Foundry Agent Service** como **agentes alojados** directamente desde VS Code, mediante la extensión **Microsoft Foundry Toolkit** .

El taller se divide en varias secciones, incluidas diapositivas, **2 demostraciones en directo**, y **2 laboratorios prácticos**.

### Duración

#### Sesión completa (aproximadamente 2 horas)

| Duración            | Descripción                                                          |
|-----------------|----------------------------------------------------------------------|
| 0:00 - 10:00    | Introducción: agentes alojados, Foundry Agent Service y el kit de herramientas         |
| 10:00 - 20:00   | Demostración: agente ejecutivo de principio a fin                                     |
| 20:00 - 60:00   | Laboratorio 01: agente único (crear, probar localmente, implementar y usar el área de juegos)     |
| 60:00 - 110:00  | Laboratorio 02: flujo de trabajo multiagente (Evaluador de ajuste entre currículum y puesto)         |
| 110:00 - 120:00 | Conclusiones, preguntas y respuestas, y recursos para seguir aprendiendo                       |

#### Sesión breve (aproximadamente 75 minutos)

| Duración          | Descripción                                                  |
|---------------|--------------------------------------------------------------|
| 0:00 - 10:00  | Introducción y resumen                                           |
| 10:00 - 20:00 | Demostración: agente ejecutivo                                        |
| 20:00 - 70:00 | Solo el Laboratorio 01 (indica a los asistentes que hagan el Laboratorio 02 a su propio ritmo)        |
| 70:00 - 75:00 | Conclusiones y preguntas y respuestas                                              |

### Preparación

| Recurso                       | Enlace                                                                                          | Descripción                                       |
|--------------------------------|-----------------------------------------------------------------------------------------------|---------------------------------------------------|
| Documentación del taller         | [Repositorio](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab)             | Documentación del taller y código fuente                 |
| Instrucciones del Laboratorio 01            | [lab01-single-agent](../workshop/lab01-single-agent/README.md)                                | Laboratorio práctico: agente alojado único                 |
| Instrucciones del Laboratorio 02            | [lab02-multi-agent](../workshop/lab02-multi-agent/README.md)                                  | Laboratorio práctico: flujo de trabajo multiagente                |
| Lista de comprobación de requisitos previos        | [00-prerequisites.md](../workshop/lab01-single-agent/docs/00-prerequisites.md)                | Herramientas, cuentas y acceso a Azure necesarios        |
| Guía de inicio rápido de agentes alojados (azd) | [Más información](https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-hosted-agent?pivots=azd) | Guía de inicio rápido oficial para implementar un agente alojado con `azd` |
| Disponibilidad regional de agentes alojados | [Más información](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability) | Regiones admitidas para los agentes alojados (versión preliminar)     |

### Requisitos previos para los formadores

Antes de impartir el taller, asegúrate de tener:

- Una **suscripción de Azure** con permiso para crear recursos (Rol de propietario o colaborador en un grupo de recursos).
- Acceso a un **proyecto de Microsoft Foundry** en una [región que admita agentes alojados](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability).
- Cuota para **gpt-4.1** (o **gpt-4.1-mini**) en tu proyecto de Foundry.
- Las siguientes herramientas instaladas:
  - [Visual Studio Code](https://code.visualstudio.com/)
  - [Extensión Microsoft Foundry Toolkit](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio)
  - [CLI de Azure](https://learn.microsoft.com/cli/azure/install-azure-cli)
  - [Azure Developer CLI (`azd`)](https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd)
  - [Docker Desktop](https://www.docker.com/) (Opcional)
  - Python 3.12 o posterior

Ejecuta la [guía de inicio rápido de agentes alojados con `azd`](https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-hosted-agent?pivots=azd) al menos una vez antes de impartir el taller, para disponer de un proyecto de Foundry, una implementación de modelo y un Azure Container Registry que sepas que funcionan, como referencia en caso de que un participante tenga algún problema.

---

## Recorrido por las diapositivas

La presentación sigue el mismo flujo que los laboratorios. Puntos sugeridos para cada sección:

| Sección                     | Mensaje clave                                                                                                  |
|-----------------------------|--------------------------------------------------------------------------------------------------------------|
| Título y agenda            | Presenta el taller como un recorrido desde *VS Code hasta Foundry* sin necesidad de cambiar al portal.                                |
| ¿Por qué agentes alojados?          | Entorno de ejecución administrado, implementación basada en ACR y API compatible con OpenAI `/responses` limitada a los proyectos de Foundry.        |
| Diagrama de arquitectura        | Explica la arquitectura del [README](../README.md#architecture): estructura inicial, Inspector, ACR y Agent Service.   |
| Anatomía de un agente alojado   | `agent.yaml`, `Dockerfile`, `main.py`, `requirements.txt` : qué hace cada archivo.                              |
| Demostración en directo: agente ejecutivo  | Cambia a VS Code y ejecuta la [`workshop/lab01-single-agent/agent/`](../../../workshop/lab01-single-agent/agent) demostración de principio a fin (consulta [Demostración 1](#demo-1-executive-agent)). |
| Demostración en directo: evaluador de ajuste entre currículum y puesto | Cambia a VS Code y ejecuta la [`PersonalCareerCopilot/`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot) demostración de 4 agentes (consulta [Demostración 2](#demo-2-resume-to-job-fit-evaluator)). |
| Resumen del Laboratorio 01                | Da paso a los participantes. Indícales [`workshop/lab01-single-agent/README.md`](../workshop/lab01-single-agent/README.md). |
| Patrones multiagente        | Secuencial frente a concurrente frente a transferencia: una vista previa antes de que empiece el Laboratorio 02.                                           |
| Resumen del Laboratorio 02                | Da paso a los participantes. Indícales [`workshop/lab02-multi-agent/README.md`](../workshop/lab02-multi-agent/README.md). |
| Conclusiones y recursos       | Enlaces para seguir aprendiendo en la sección [Recursos adicionales](#additional-resources) .                      |

---

## Demostraciones

La sesión incluye dos demostraciones en directo. Dedica 10 minutos a cada una.

| Demostración | Laboratorio | Archivos | Qué mostrar |
|------|-----|-------|--------------|
| Agente ejecutivo | Laboratorio 01 | [`workshop/lab01-single-agent/agent/`](../../../workshop/lab01-single-agent/agent) | Agente alojado único; traduce la jerga técnica a un resumen ejecutivo |
| Evaluador de ajuste entre currículum y puesto | Laboratorio 02 | [`workshop/lab02-multi-agent/PersonalCareerCopilot/`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot) | Orquestación de 4 agentes; evalúa el ajuste entre el currículum y el puesto y genera una recomendación |

### Demostración 1: agente ejecutivo

Un agente independiente en [`workshop/lab01-single-agent/agent/`](../../../workshop/lab01-single-agent/agent). Úsalo como demostración de 10 minutos antes del Laboratorio 01.

1. Abre [`workshop/lab01-single-agent/agent/main.py`](../../../workshop/lab01-single-agent/agent/main.py) y recorre la definición del agente (indicación del sistema, modelo y marco de trabajo).
2. Pulsa `F5` para iniciar el **Agent Inspector** localmente.
3. Pega la indicación de ejemplo del [README](../README.md#see-it-in-action) y muestra la respuesta con el resumen ejecutivo.
4. Muestra [`workshop/lab01-single-agent/agent/agent.yaml`](../../../workshop/lab01-single-agent/agent/agent.yaml) y [`workshop/lab01-single-agent/agent/Dockerfile`](../../../workshop/lab01-single-agent/agent/Dockerfile) para explicar los artefactos de implementación.
5. Demuestra el flujo de implementación (compilación de Docker, envío a ACR y creación del agente alojado) sin esperar a que finalice.

### Demostración 2: evaluador de ajuste entre currículum y puesto

Un flujo de trabajo de 4 agentes en [`workshop/lab02-multi-agent/PersonalCareerCopilot/`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot). Úsalo como demostración de 10 minutos antes del Laboratorio 02.

1. Abre [`PersonalCareerCopilot/main.py`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py) y muestra cómo se conectan los cuatro agentes en una orquestación secuencial.
2. Pulsa `F5` para iniciar el **Agent Inspector** para el flujo de trabajo multiagente.
3. Pega una descripción breve del puesto y un currículum de ejemplo en el chat del Inspector.
4. Recorre la canalización de cuatro agentes: analizador de currículums, extractor de requisitos del puesto, evaluador de ajuste y generador de recomendaciones.
5. Señala cómo la salida de cada subagente pasa a ser el contexto del siguiente agente y destaca el patrón de transferencia.
6. Muestra [`PersonalCareerCopilot/agent.yaml`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot/agent.yaml) para compararlo con el equivalente de agente único de la Demostración 1.

---

## Consejos para impartir la sesión

- **Establece las expectativas desde el principio.** Los agentes alojados están en versión preliminar: menciona de antemano las limitaciones regionales y las cuotas para evitar sorpresas a los asistentes a mitad del laboratorio.
- **Ejecuta primero la tarea de requisitos previos.** Ambos laboratorios incluyen una tarea de `Validate prerequisites` VS Code: pide a los asistentes que la ejecuten antes de escribir código.
- **Mantén visible Agent Inspector.** La mayoría de los momentos de revelación ocurren cuando los participantes ven que se activa el `/responses` ciclo de ida y vuelta.
- **Ten preparado un proyecto de respaldo.** Si el proyecto de Foundry de algún participante alcanza el límite de cuota, comparte un proyecto aprovisionado de antemano para el paso de implementación, en lugar de detener a todo el grupo.
- **Forma parejas de asistentes.** El (multiagente) del Laboratorio 02 resulta mucho más fácil cuando los participantes pueden hablar sobre la orquestación con un compañero.
- **Usa los módulos de documentación como puntos de control.** La carpeta `docs/` de cada laboratorio está dividida en módulos numerados: úsalos como pausas naturales.
- **Descarga previamente la imagen base de Docker** en los equipos de laboratorio compartidos para evitar límites de velocidad del registro.

---

## Solución de problemas durante la sesión

| Síntoma                                      | Primer paso que puedes probar                                                                                       |
|----------------------------------------------|----------------------------------------------------------------------------------------------------------|
| Agent Inspector no puede conectarse               | Confirma que el puerto `8088` está libre y que la tarea `Run Agent HTTP Server` se está ejecutando.               |
| No se puede conectar el depurador                     | Comprueba que el puerto `5679` está libre; reinicia VS Code si `debugpy` ya está en uso.                           |
| `azd up` falla con un error de autenticación               | Ejecuta `az login` y `azd auth login`, y asegúrate de que esté seleccionado el inquilino correcto.                              |
| La implementación se queda bloqueada al enviar a ACR                 | Comprueba que Docker Desktop esté en ejecución y que el usuario tenga `AcrPush` permisos en el registro.                              |
| El modelo devuelve un error 404 / deployment-not-found     | El nombre de implementación del modelo en `agent.yaml` debe coincidir con el de la implementación del proyecto de Foundry.              |
| El agente alojado se queda bloqueado en `Provisioning`         | Comprueba que la región del proyecto [admita agentes alojados](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability) y que haya cuota disponible. |
| El área de juegos devuelve un error 401                       | Vuelve a autenticar la extensión de Foundry desde la barra de actividades de VS Code.                                     |

Para obtener instrucciones más detalladas, cada laboratorio incluye su propio `08-troubleshooting.md` documento: dirige allí a los participantes:

- Laboratorio 01: [`workshop/lab01-single-agent/docs/08-troubleshooting.md`](../workshop/lab01-single-agent/docs/08-troubleshooting.md)
- Laboratorio 02: [`workshop/lab02-multi-agent/docs/08-troubleshooting.md`](../workshop/lab02-multi-agent/docs/08-troubleshooting.md)

---

## Personalización de esta sesión

Puedes adaptar el taller a tu público. Algunas variaciones habituales:

- **Público con experiencia en backend:** Dedica más tiempo a `agent.yaml`, Docker y ACR; acorta la demostración del área de juegos.
- **Público de desarrolladores ciudadanos:** permanece en la interfaz de usuario de la extensión de Foundry para crear la estructura inicial; reduce los pasos de la CLI.
- **Sesión de 60 minutos en un solo bloque:** imparte solo la introducción, la demostración y el Laboratorio 01.
- **Solo para el taller (sin diapositivas) formato:** abre los dos archivos README de los laboratorios y úsalos como guion principal.

Si amplías los laboratorios, contribuye con los cambios mediante un PR para que otros instructores también se beneficien.

---

## Recursos adicionales

- [Documentación de Microsoft Foundry](https://learn.microsoft.com/azure/ai-foundry/)
- [Descripción general de los agentes hospedados](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents)
- [Inicio rápido: implementa tu primer agente hospedado (`azd`)](https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-hosted-agent?pivots=azd)
- [Implementar un agente hospedado (guía práctica)](https://learn.microsoft.com/azure/foundry/agents/how-to/deploy-hosted-agent)
- [Microsoft Agent Framework](https://learn.microsoft.com/agent-framework/)
- [Microsoft Foundry Toolkit para VS Code](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio)

---

## Contactos

Si tienes preguntas sobre cómo impartir esta sesión, abre un problema en el [repositorio del taller](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab/issues) y menciona al responsable del mantenimiento.

| Rol                | Nombre           | GitHub                                                  |
|---------------------|----------------|---------------------------------------------------------|
| Responsable del mantenimiento / de contacto| Shivam Goyal   | [@ShivamGoyal03](https://github.com/ShivamGoyal03)      |

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Descargo de responsabilidad**:
Este documento ha sido traducido utilizando el servicio de traducción automática [Co-op Translator](https://github.com/Azure/co-op-translator). Aunque nos esforzamos por la precisión, tenga en cuenta que las traducciones automatizadas pueden contener errores o inexactitudes. El documento original en su idioma nativo debe considerarse la fuente autorizada. Para información crítica, se recomienda una traducción profesional humana. No somos responsables de cualquier malentendido o interpretación errónea que surja del uso de esta traducción.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->