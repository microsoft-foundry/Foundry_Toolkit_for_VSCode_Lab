# Configuración: extensión, proyecto y modelo

⏱️ ~15 min

En este módulo, instalarás y verificarás la extensión Foundry Toolkit, crearás (o te conectarás a) un proyecto de Foundry y desplegarás un modelo que utilizará tu agente.

## Paso 1: Instalar Foundry Toolkit

**Foundry Toolkit para VS Code** es la extensión principal de este taller. Permite crear proyectos, desplegar modelos, crear la estructura de agentes y realizar pruebas locales (Agent Inspector), además de desplegar en la nube, todo desde VS Code.

1. Abre VS Code y, a continuación, pulsa `Ctrl+Shift+X` para abrir el panel de **Extensiones** .
2. Busca **Foundry Toolkit**.
3. Instala **Foundry Toolkit para VS Code** (Editor: Microsoft, ID: `ms-windows-ai-studio.windows-ai-studio`).
4. Tras la instalación, el icono de **Foundry Toolkit** aparece en la barra de actividades (barra lateral izquierda).

> *Nota: En versiones anteriores de la extensión, la barra de actividades puede mostrar «AI TOOLKIT». La funcionalidad es idéntica.*

![Icono de Foundry Toolkit seleccionado en la barra de actividades de VS Code, con la barra lateral mostrando Mis recursos (proyecto con Modelos, Agentes, Herramientas, Conocimientos y Evaluaciones) y Herramientas para desarrolladores](../../../../../translated_images/es/01-foundry-sidebar-view.38c79ec78b053df4.webp)

## Paso 2: Configurar según tu acceso

> **Elige tu ruta:** Expande la sección siguiente que coincida con tu configuración. Solo tienes que completar **una** ruta.

<details>
<summary><strong>🅰️ Ruta A: Azure en la nube (requiere una suscripción de Azure)</strong></summary>

### Azure CLI

1. Instálalo desde [learn.microsoft.com/cli/azure/install-azure-cli](https://learn.microsoft.com/cli/azure/install-azure-cli).
2. Verifica: `az --version` (se espera la versión 2.80.0 o posterior).
3. Inicia sesión: `az login`

### Opciones de autenticación

El [Microsoft Agent Framework](https://learn.microsoft.com/agent-framework/overview/) utiliza [`DefaultAzureCredential`](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview) que prueba varios métodos de autenticación en orden. Elige el que mejor se adapte a tu entorno:

#### Opción 1: Cuentas de VS Code (recomendado para talleres)
1. Haz clic en el icono de **Cuentas** (silueta de persona) (silueta de persona) en la esquina inferior izquierda de VS Code.
2. Selecciona **Iniciar sesión para usar Microsoft Foundry** (o **Iniciar sesión con Azure**).
3. Se abrirá un navegador: inicia sesión con la cuenta de Azure que tenga acceso a tu suscripción.
4. Vuelve a VS Code. Deberías ver el nombre de tu cuenta en la esquina inferior izquierda.

#### Opción 2: Azure CLI
```bash
az login
az account set --subscription "<your-subscription-id>"
```

#### Opción 3: Entidad de servicio (Entorno empresarial/CI)
Para entornos restringidos o CI/y canalizaciones de CD, configura estas variables de entorno en tu `.env` archivo:
```env
AZURE_TENANT_ID=<your-tenant-id>
AZURE_CLIENT_ID=<your-client-id>
AZURE_CLIENT_SECRET=<your-client-secret>
```

> **Cómo `DefaultAzureCredential` funciona:** Primero prueba las variables de entorno, luego la identidad administrada, después el inicio de sesión de VS Code y, por último, Azure CLI; utiliza el primer método que funcione. Consulta [la documentación de la cadena de credenciales](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview).

### Azure Developer CLI (azd)

1. Instálalo: `winget install microsoft.azd` (Windows) o consulta la [documentación de instalación](https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd).
2. Verifica: `azd version`
3. Inicia sesión: `azd auth login`

### Docker Desktop (opcional)

Docker solo es necesario si quieres crear contenedores localmente. La extensión Foundry gestiona las compilaciones automáticamente durante el despliegue.

1. Instálalo desde [docs.docker.com/get-docker](https://docs.docker.com/get-docker/).
2. Verifica: `docker info`

### Suscripción de Azure y RBAC

1. Inicia sesión en [portal.azure.com](https://portal.azure.com).
2. Ve a **Suscripciones** y confirma que haya al menos una suscripción **Activa**.
3. Anota tu **ID de suscripción** ; lo necesitarás en el módulo 01.

![Panel Suscripciones de Azure Portal que muestra una suscripción activa con su ID de suscripción](../../../../../translated_images/es/00-azure-portal-subscriptions.062ae2c370326bac.webp)

#### Tabla de escenarios de RBAC

[Agente hospedado](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) el despliegue requiere permisos de **acción de datos** que los roles estándar de Azure `Owner` y `Contributor` los roles **no** incluyen. Usa la tabla siguiente para determinar qué roles necesitas:

| Escenario | Roles necesarios | Dónde asignarlos |
|----------|---------------|----------------------|
| Crear un nuevo proyecto de Foundry | **Azure AI Owner** en el recurso de Foundry | Recurso de Foundry en Azure Portal |
| Desplegar en un proyecto existente (recursos nuevos) | **Azure AI Owner** + **Contributor** en la suscripción | Suscripción y recurso de Foundry |
| Desplegar en un proyecto totalmente configurado | **Reader** en la cuenta y **Azure AI User** en el proyecto | Cuenta y proyecto en Azure Portal |
| Solo pruebas locales (sin despliegue) | **Azure AI User** en el proyecto | Proyecto en Azure Portal |

> **Punto clave:** Los roles de Azure `Owner` y `Contributor` solo abarcan permisos de *administración* permisos (operaciones de ARM). Necesitas [**Azure AI User**](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles) (o superior) para *acciones de datos* como `agents/write` , que se necesita para crear y desplegar agentes.

## Conectarse a un proyecto de Foundry o crear uno

![Comandos de Foundry Toolkit en la paleta de comandos de VS Code](../../../../../translated_images/es/01-command-palette-foundry-commands.a5967a795e0fc9be.webp)

1. Pulsa `Ctrl+Shift+P` → escribe **Foundry Toolkit: Create Project** → selecciónalo.
2. Selecciona tu **suscripción de Azure** en el menú desplegable.
3. Selecciona o crea un **grupo de recursos** (p. ej., `rg-hosted-agents-workshop`).
4. Selecciona una **región** compatible con agentes hospedados: `East US`, `West US 2`, o `Sweden Central`. Consulta [la disponibilidad por región](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability).
5. Escribe un nombre para el proyecto (p. ej., `workshop-agents`).
6. Espera entre 2 y 5 minutos mientras se aprovisiona. Aparecerá una notificación de progreso en VS Code.
7. Cuando termine, tu proyecto aparecerá en la barra lateral de **Foundry Toolkit** en **Mis recursos**.

![Barra lateral de Foundry Toolkit que muestra el proyecto en Mis recursos con sus nodos Modelos y Agentes](../../../../../translated_images/es/02-foundry-sidebar-new-project.eb1e27c07d876c41.webp)

## Desplegar un modelo y asignar RBAC

Tu agente hospedado necesita un modelo de IA para generar respuestas.

#### Matriz de selección de modelos
Según tus necesidades, puedes elegir entre distintos niveles de modelos:

| Modelo | Ideal para | Costo | Notas |
|-------|----------|------|-------|
| `gpt-4.1` | Respuestas matizadas y de alta calidad | Más alto | Mejores resultados, recomendado para las pruebas finales |
| `gpt-4.1-mini/gpt-5-mini` | Iteración rápida y menor costo | Más bajo | Adecuado para el desarrollo del taller y las pruebas rápidas |
| `gpt-4.1-nano` | Tareas ligeras | El más bajo | La opción más rentable, pero con respuestas más sencillas |

1. Pulsa `Ctrl+Shift+P` → **Foundry Toolkit: Open Model Catalog** (o haz clic en **Catálogo de modelos** en la barra lateral, en **Herramientas para desarrolladores** → **Descubrir**).
2. Busca **gpt-4.1** en el catálogo.
3. Busca **OpenAI GPT-4.1-mini** (o `gpt-5-mini` para obtener más calidad) y haz clic en **Desplegar**.

![Catálogo de modelos que muestra modelos gpt-4.1 disponibles para desplegar en Microsoft Foundry](../../../../../translated_images/es/02-model-catalog-gpt41.4a48eddc2c53e3cc.webp)

4. En la configuración del despliegue:
   - **Nombre del despliegue:** Deja el nombre predeterminado o escribe uno personalizado. **Recuerda este nombre.**
   - **Destino:** Selecciona **Desplegar en Foundry Toolkit** → elige tu proyecto.
5. Haz clic en **Desplegar** y espera entre 1 y 3 minutos.

> **Recomendación:** Usa `gpt-4.1-mini/gpt-5-mini` para el taller: es rápido, asequible y ofrece buenos resultados.

### Anota estos valores

Tras el despliegue, anota estos dos valores (los necesitarás en el módulo 03):

| Valor | Dónde encontrarlo |
|-------|-----------------|
| **Punto de conexión del proyecto** | Haz clic en tu proyecto en la barra lateral → la vista de detalles muestra la URL (p. ej., `https://<account>.services.ai.azure.com/api/projects/<project>`) |
| **Nombre del despliegue del modelo** | Expande el proyecto → **Modelos** → el nombre junto al modelo desplegado (p. ej., `gpt-4.1-mini/gpt-5-mini`) |

### Asignar un rol de RBAC

> ⚠️ **Este es el paso que se suele pasar por alto con más frecuencia.** Sin el rol adecuado, el despliegue del módulo 05 fallará.

#### ¿Qué rol necesito?
Según tu escenario, necesitas las siguientes combinaciones de roles:

| Escenario | Roles necesarios | Dónde asignarlos |
|----------|---------------|----------------------|
| Crear un nuevo proyecto de Foundry | **Azure AI Owner** en el recurso de Foundry | Recurso de Foundry en Azure Portal |
| Desplegar en un proyecto existente (recursos nuevos) | **Azure AI Owner** + **Contributor** en la suscripción | Suscripción y recurso de Foundry |
| Desplegar en un proyecto totalmente configurado | **Reader** en la cuenta y **Azure AI User** en el proyecto | Cuenta y proyecto en Azure Portal |

**Punto clave:** Los roles de Azure `Owner` y `Contributor` solo abarcan permisos de *administración* permisos. Necesitas **Azure AI User** (o superior) para *acciones de datos* como `agents/write` , necesario para crear y desplegar agentes.

1. Abre [portal.azure.com](https://portal.azure.com).
2. Busca el nombre de tu **proyecto de Foundry** → haz clic en el resultado de tipo **"proyecto de Foundry Toolkit"** (NO la cuenta principal).
3. Haz clic en **Control de acceso (IAM)** en el panel de navegación izquierdo.
4. Haz clic en **+ Agregar** → **Agregar asignación de rol**.
5. **Pestaña Rol:** Busca **Azure AI User**, selecciónalo y haz clic en **Siguiente**.
6. **Pestaña Miembros:** Selecciona **Usuario, grupo o entidad de servicio** → haz clic en **+ Seleccionar miembros** → búscate y selecciónate → haz clic en **Seleccionar**.
7. Haz clic en **Revisar y asignar** → **Revisar y asignar** de nuevo.
8. **Espera entre 1 y 2 minutos** a que se propague.

> **Por qué este rol?** Azure `Owner`/`Contributor` solo concede permisos de administración. El rol **Azure AI User** concede la acción de `agents/write` datos necesaria para crear y desplegar agentes. Consulta [la documentación de RBAC de Foundry](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles).

![Página Control de acceso (IAM) de Azure Portal que muestra la asignación del rol Azure AI User](../../../../../translated_images/es/02-azure-portal-iam-add-role.70e6e2c2c80f4c3f.webp)

</details>

<details>
<summary><strong>🅱️ Ruta B: local / nivel gratuito (no se necesita una suscripción de Azure)</strong></summary>

### Foundry Local

Foundry Local te permite ejecutar modelos de IA en tu propio equipo, sin necesidad de una cuenta en la nube. Puedes acceder a los modelos de Foundry Local mediante Foundry Toolkit desde el catálogo de modelos, así:

1. Ve a la extensión Foundry Toolkit.
2. En la navegación de Foundry Toolkit, ve a **Herramientas para desarrolladores** > y selecciona **Catálogo de modelos**
3. En la nueva ventana, selecciona **local** en la barra de navegación. 
4. Desplázate hacia abajo hasta **Phi 4 Mini,** y haz clic en el **botón para agregar** aparecerá una ventana emergente indicando que se está descargando el modelo.
5. Una vez descargado el modelo, puedes continuar con el siguiente paso.

</details>

### ✅ Punto de control


- [ ] `Ctrl+Shift+P` → «Foundry Toolkit» muestra los comandos disponibles
- [ ] La extensión Foundry Toolkit está instalada y la barra lateral se carga sin errores
- [ ] VS Code se abre y funciona correctamente
- [ ] `python --version` muestra la versión 3.12 o posterior
- [ ] El icono de Foundry Toolkit está visible en la barra de actividades de VS Code
- [ ] **Ruta A:** `az login` se completa correctamente; la suscripción está Activa
- [ ] **Ruta B:** Foundry Local está en ejecución (`foundry local status`)
- [ ] **Ruta A:** El proyecto de Foundry está visible en la barra lateral, el modelo está desplegado y el rol Azure AI User está asignado
- [ ] **Ruta B:** Foundry Local está en ejecución con un modelo
- [ ] Has anotado tu **punto de conexión** y el **nombre del despliegue del modelo**



**Anterior:** [00 - Requisitos previos](00-prerequisites.md) · **Siguiente:** [02 - Crear un agente hospedado →](02-create-hosted-agent.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Descargo de responsabilidad**:
Este documento ha sido traducido utilizando el servicio de traducción automática [Co-op Translator](https://github.com/Azure/co-op-translator). Aunque nos esforzamos por la precisión, tenga en cuenta que las traducciones automatizadas pueden contener errores o inexactitudes. El documento original en su idioma nativo debe considerarse la fuente autorizada. Para información crítica, se recomienda una traducción profesional humana. No somos responsables de cualquier malentendido o interpretación errónea que surja del uso de esta traducción.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->