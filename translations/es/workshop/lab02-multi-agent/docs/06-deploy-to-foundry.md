# Módulo 6: implementación en Foundry Agent Service

⏱️ ~10 min

En este módulo, implementarás tu flujo de trabajo multiagente probado localmente en [Microsoft Foundry](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) como un **Hosted Agent**. El proceso de implementación crea una imagen de contenedor Docker, la inserta en [Azure Container Registry (ACR)](https://learn.microsoft.com/azure/container-registry/container-registry-intro)y crea una versión de agente hospedado en [Foundry Agent Service](https://learn.microsoft.com/azure/foundry/agents/how-to/publish-agent).

> **Diferencia clave con el laboratorio 01:** El proceso de implementación es idéntico. Foundry trata tu flujo de trabajo multiagente como un único agente hospedado: la complejidad está dentro del contenedor, pero la superficie de implementación es la misma `/responses` punto de conexión.

### Canalización de implementación

```mermaid
flowchart LR
    A[VS Code: Deploy Hosted Agent] --> B[Docker build & push to ACR]
    B --> C[Foundry Agent Service: Create hosted agent version]
    C --> D[Hosted agent container starts in Foundry]
    D --> E[WorkflowBuilder runs 4 agents sequentially inside container]
    E --> F[Agent responds to /responses requests]
```

---

## Comprobación de requisitos previos

Antes de implementar, verifica todos los elementos siguientes:

1. **El agente supera las pruebas básicas locales:**
   - Completaste las dos pruebas básicas del [Módulo 5](05-test-locally.md) y el flujo de trabajo generó una salida completa con tarjetas de brechas y URL de Microsoft Learn.

2. **Tienes el rol [Foundry User](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) Para implementar, necesitas como mínimo el rol** (Foundry Project Manager **en el ámbito del proyecto** Nota):

   > **Los roles RBAC de Foundry cambiaron de nombre recientemente::** Foundry User **Foundry Owner**, **y**, Foundry Project Manager **antes se llamaban Azure AI User, Azure AI Owner y Azure AI Project Manager. Los identificadores de rol y los permisos no han cambiado.** Verifica en

   - Azure Portal [→ el recurso de tu](https://portal.azure.com) proyecto **de Foundry →** Control de acceso **IAM (Asignaciones de roles)** → **→ confirma que** Foundry User **o un rol superior** (aparezca en tu cuenta.) Has iniciado sesión en Azure desde VS Code

3. **Comprueba el icono Cuentas en la esquina inferior izquierda de VS Code. Debería aparecer el nombre de tu cuenta.:**
   - tiene los valores correctos

4. **`agent.yaml` Abre:**
   - y verifica lo siguiente: `PersonalCareerCopilot/agent.yaml` es
     ```yaml
     environment_variables:
       - name: AZURE_AI_MODEL_DEPLOYMENT_NAME
         value: ${AZURE_AI_MODEL_DEPLOYMENT_NAME}
     ```
   - `FOUNDRY_PROJECT_ENDPOINT` no **aparece aquí: Foundry lo inyecta en tiempo de ejecución. Solo es necesario declarar** . `AZURE_AI_MODEL_DEPLOYMENT_NAME` tiene las versiones correctas

5. **`requirements.txt` Paso 1: Iniciar la implementación:**
   ```
   agent-framework-foundry
   agent-framework-foundry-hosting
   mcp<2,>=1.24.0
   debugpy
   ```

---

## Opción A: Implementar desde Agent Inspector

### recomendado (Si el agente se está ejecutando con F5 y Agent Inspector está abierto:)

Mira la

1. esquina superior derecha **del panel Agent Inspector.** Haz clic en el botón
2. Deploy **icono de nube con una flecha hacia arriba ↑** Se abrirá el asistente de implementación. (Esquina superior derecha de Agent Inspector, donde se muestra el botón Deploy).
3. icono de nube

![Opción B: Implementar desde la paleta de comandos (Pulsa)](../../../../../translated_images/es/06-agent-inspector-deploy-button.cc0ac20f5b1a31b8.webp)

### para abrir la

1. Paleta de comandos `Ctrl+Shift+P` Escribe: **Foundry Toolkit: Deploy Hosted Agent**.
2. y selecciónalo. **Se abrirá el asistente de implementación.** Paso 2: Configurar la implementación
3. 2.1 Seleccionar el proyecto de destino

---

## Un menú desplegable muestra tus proyectos de Foundry.

### Selecciona el proyecto que usaste durante el taller

1. por ejemplo,
2. 2.2 Seleccionar el archivo del agente de contenedor (Se te pedirá que selecciones el punto de entrada del agente. `workshop-agents`).

### Ve a

1. y selecciona
2. 2.3 Configurar los recursos `workshop/lab02-multi-agent/PersonalCareerCopilot/` Configuración **`main.py`**.

### Valor recomendado

| Notas | Método de implementación | Contenedor |
|---------|------------------|-------|
| **recomendado** | **o** (Código) Contenedor crea una imagen Docker; Código carga el código fuente como archivo ZIP **versión preliminar** | Container Registry (ACR predeterminado) |
| **Foundry crea y administra uno por ti** | **CPU** | Valor predeterminado. Los flujos de trabajo multiagente no necesitan más CPU porque las llamadas al modelo están limitadas por E/S |
| **Memoria** | `0.5` | Valor predeterminado. Auméntala si agregas herramientas de procesamiento de datos de gran tamaño/Paso 3: Confirmar e implementar |
| **El asistente muestra un resumen de la implementación.** | `1.0Gi` | Revísalo y haz clic en |

---

## Confirm and Deploy

1. Observa el progreso en VS Code.
2. Qué ocurre durante la implementación **Observa el panel**.
3. Output

### selecciona el menú desplegable «Microsoft Foundry»

Compilación de Docker **: crea el contenedor a partir de tu** Inserción de Docker (: inserta la imagen en ACR):

1. **1-3 minutos en la primera implementación** Registro del agente `Dockerfile`
   ```
   Step 1/6 : FROM python:3.12-slim
   Step 2/6 : WORKDIR /app
   ...
   Successfully built abc123def456
   ```

2. **: Foundry crea un agente hospedado mediante los** metadatos. El nombre del agente es (Inicio del contenedor).

3. **: el contenedor se inicia en la infraestructura administrada de Foundry con una identidad administrada por el sistema.** La primera implementación tarda más `agent.yaml` Docker inserta todas las capas `PersonalCareerCopilot`.

4. **. Las implementaciones posteriores reutilizan las capas almacenadas en caché y son más rápidas.** Notas específicas para varios agentes

> **Los cuatro agentes están dentro de un solo contenedor** (Foundry ve un único agente hospedado. El grafo de WorkflowBuilder se ejecuta internamente.)Las llamadas MCP salen a Internet

### El contenedor necesita acceso a Internet para conectarse a

- **. La infraestructura administrada de Foundry lo proporciona de forma predeterminada..** Identidad administrada
- **Foundry crea automáticamente una.** identidad de Entra dedicada por agente `https://learn.microsoft.com/api/mcp`para cada agente hospedado en el momento de la implementación. En el entorno hospedado,
- **[se resuelve automáticamente en la identidad de este agente; no es necesario configurar manualmente la identidad administrada.](https://learn.microsoft.com/azure/foundry/agents/concepts/agent-identity).** Paso 4: Verificar el estado de la implementación **Abre la barra lateral de** Foundry Toolkit `DefaultAzureCredential` haz clic en el icono Foundry Toolkit de la barra de actividades

---

## En tu proyecto, en

1. Mis recursos **haz clic en** Agents (y selecciona la pestaña).
2. Hosted Agent **.**, Haz clic en **PersonalCareerCopilot**, o en el nombre de tu agente **Se abrirá el** entorno de pruebas del agente hospedado
3. en la pestaña **Detalles** (. Comprueba el).
4. Estado de la implementación **Estado** Entorno de pruebas del agente hospedado abierto en la pestaña Detalles, con los detalles de implementación que muestran el estado del agente como En ejecución **Estado** Significado **activo** → **El agente está en ejecución y listo para aceptar solicitudes**:

![creando](../../../../../translated_images/es/06-foundry-sidebar-agent-status.a45994bfb5c21284.webp)

| El contenedor se está iniciando | espera entre 30 y 60 segundos |
|--------|---------|
| **error** | No se pudo iniciar el contenedor |
| **consulta los registros; más abajo encontrarás instrucciones** | Nota (La pestaña) |
| **Detalles** | puede mostrar etiquetas como «Running» o «Started», mientras que el estado de la API subyacente usa (. Ambas indicaciones representan el mismo estado.) |

> **El inicio de varios agentes tarda más:** que el de un solo agente, porque el contenedor crea 4 instancias de agente al iniciarse. **es normal durante un máximo de 2 minutos.** Errores comunes de implementación y soluciones `active`/`creating`Error 1: Permiso denegado -

> **Solución** Asigna el rol `creating` Foundry User

---

## (antes

### Azure AI User `agents/write`

```
Error: lacks the required data action 
Microsoft.CognitiveServices/accounts/AIServices/agents/write
```

**) en el nivel del:** proyecto **[. Consulta](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry)** Módulo 8: Solución de problemas (para obtener instrucciones paso a paso. **Error 2: Docker no se está ejecutando**) Solución **Inicia Docker Desktop.** Espera a que aparezca «Docker Desktop is running». [Verifica:](08-troubleshooting.md) Windows

### Asegúrate de que el backend WSL 2 esté habilitado en la configuración de Docker Desktop.

```
Error: Docker build failed / Cannot connect to Docker daemon
```

**Vuelve a intentarlo.:**
1. Error 3: pip install falla durante la compilación de Docker
2. Solución
3. Verifica que `docker info`
4. **coincida::** Si la compilación sigue fallando, es posible que la red de Docker esté bloqueando PyPI. Comprueba
5. la configuración del proxy.

### Error 4: La herramienta MCP falla en el agente hospedado

```
Error: Could not find a version that satisfies the requirement agent-framework-foundry
```

**Si Gap Analyzer deja de generar URL de Microsoft Learn después de la implementación::** Causa raíz `requirements.txt` Es posible que la directiva de red bloquee el tráfico HTTPS saliente desde el contenedor.
```
agent-framework-foundry
agent-framework-foundry-hosting
mcp<2,>=1.24.0
debugpy
```

Solución `docker info` Por lo general, esto no es un problema con la configuración predeterminada de Foundry.

### Si ocurre, comprueba si la red virtual del proyecto de Foundry tiene un NSG que bloquee el tráfico HTTPS saliente.

La herramienta MCP tiene URL de respaldo integradas, por lo que el agente seguirá generando resultados

**sin URL activas:** Punto de control

**El comando de implementación se completó sin errores en VS Code:**
1. El agente aparece en la pestaña
2. Hosted Agent
3. cuando haces clic en (Agents).

---

### debajo de tu proyecto en la barra lateral de Foundry Toolkit

- [ ] El nombre del agente es
- [ ] o el nombre que elegiste **El estado del contenedor muestra** Started **o** Running
- [ ] Si hay errores `PersonalCareerCopilot` (Identificaste el error, aplicaste la solución y volviste a implementar correctamente)
- [ ] Anterior **05 - Probar localmente** Siguiente **07 - Verificar en Playground →**
- [ ] (Criterio) El agente está en ejecución

---

**Estado de implementación:** [Notas](05-test-locally.md) · **Método de implementación:** [Contenedor](07-verify-in-playground.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Descargo de responsabilidad**:
Este documento ha sido traducido utilizando el servicio de traducción automática [Co-op Translator](https://github.com/Azure/co-op-translator). Aunque nos esforzamos por la precisión, tenga en cuenta que las traducciones automatizadas pueden contener errores o inexactitudes. El documento original en su idioma nativo debe considerarse la fuente autorizada. Para información crítica, se recomienda una traducción profesional humana. No somos responsables de cualquier malentendido o interpretación errónea que surja del uso de esta traducción.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->