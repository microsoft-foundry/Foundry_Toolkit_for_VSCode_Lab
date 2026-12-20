# Módulo 7: resumen y próximos pasos

⏱️ ~5 min

**¡Enhorabuena!** Has creado, probado y (si estás en la Ruta A) implementado un agente de IA alojado mediante Microsoft Foundry y Foundry Toolkit para VS Code.

---

## Qué has creado

Un **"Explícalo como si fuera un ejecutivo"** agente que:
- Recibe informes técnicos de incidentes o actualizaciones operativas por HTTP (`POST /responses`)
- Los convierte en resúmenes ejecutivos en lenguaje sencillo
- Sigue un formato de salida estructurado (Qué ocurrió / Impacto empresarial / Próximo paso)
- Rechaza solicitudes fuera de tema e intentos de inyección de prompts
- Se ejecuta como agente alojado en contenedor en Microsoft Foundry Agent Service

---

## Conceptos clave aprendidos

| Concepto | Lo que practicaste |
|---------|-------------------|
| **Arquitectura de Agent Framework** | `FoundryChatClient` → `Agent` → `ResponsesHostServer` canalización |
| **Ciclo de vida del agente alojado** | Crear estructura → Configurar → Probar localmente → Implementar → Verificar en la nube |
| **Diseño de prompts del sistema** | Rol, público, formato de salida, reglas, restricciones de seguridad y ejemplos |
| **Diferencias entre local y alojado** | Identidad (credencial personal frente a identidad administrada), punto de conexión y ruta de red |
| **Límites de seguridad** | Defensa contra la inyección de prompts, respeto del rol y gestión adecuada de casos extremos |
| **Flujo de trabajo de Foundry Toolkit** | Creación del proyecto, implementación del modelo, creación del esqueleto del agente, Agent Inspector e implementación con un solo clic |

---

## Lo que completaste

### Ruta A (Suscripción de Foundry)

- [x] Configuraste Foundry Toolkit y creaste un proyecto de Foundry con un modelo implementado
- [x] Creaste el esqueleto de un agente alojado con una estructura de proyecto generada automáticamente
- [x] Redactaste instrucciones estructuradas para el agente con reglas de seguridad
- [x] Lo probaste localmente con 3 escenarios funcionales (Agent Inspector)
- [x] Lo implementaste en Foundry Agent Service (en contenedores)
- [x] Lo verificaste en el entorno de pruebas en la nube con 4 pruebas de casos límite de/seguridad

### Ruta B (Foundry Local)

- [x] Configuraste Foundry Toolkit con un punto de conexión de modelo local
- [x] Creaste el esqueleto de un proyecto de agente alojado
- [x] Redactaste instrucciones estructuradas para el agente con reglas de seguridad
- [x] Lo probaste localmente con 3 escenarios funcionales
- [x] Validaste el comportamiento del agente sin necesitar recursos en la nube

---

## Próximos pasos

### Sigue aprendiendo

| Recurso | Descripción |
|----------|-------------|
| **[Laboratorio 02: orquestación multiagente](../../lab02-multi-agent/docs/README.md)** | Crea un flujo de trabajo con 4 agentes (evaluador de adecuación de currículum al puesto) con patrones de orquestación |
| **[Añade herramientas a tu agente](https://learn.microsoft.com/azure/foundry/agents/concepts/tool-catalog)** | Conecta API, bases de datos o funciones personalizadas mediante el catálogo de herramientas |
| **[Añade conocimientos (RAG)](https://learn.microsoft.com/azure/foundry/agents/concepts/what-is-foundry-iq)** | Fundamenta tu agente con documentos, almacenes vectoriales o búsqueda de Bing |
| **[Documentación de Microsoft Foundry](https://learn.microsoft.com/azure/foundry/)** | Referencia completa de la plataforma |
| **[Referencia del SDK de Agent Framework](https://learn.microsoft.com/agent-framework/)** | Documentación de la API del `agent-framework` paquete |
| **[Novedades de Foundry Toolkit](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio&ssr=false#version-history)** | Notas de la versión de la extensión y registro de cambios |

### Ideas para ampliar tu agente

- **Añade una herramienta de fecha** - Permite que el agente incluya el contexto «a fecha de hoy» en los resúmenes
- **Conéctate a una base de datos de incidentes** - Obtén detalles reales de incidentes mediante una función de herramienta
- **Añade una herramienta de fundamentación con Bing** - Permite que el agente busque noticias recientes para obtener contexto adicional
- **Prueba distintos modelos** - Compara `gpt-4.1` con `gpt-4.1-mini` la calidad de los resultados
- **Evalúa con Foundry** - Usa la característica Evaluations para medir la calidad del agente a gran escala

### Para usuarios de la Ruta B: actualiza a la implementación en la nube

Cuando estés listo para implementar en la nube:
1. Obtén una suscripción de Azure ([azure.microsoft.com/gratis](https://azure.microsoft.com/free/))
2. Completa [el Módulo 01, Configuración](01-setup.md#step-2-set-up-based-on-your-access) (crear el proyecto, implementar el modelo y asignar RBAC)
3. Actualiza tu `.env` con el punto de conexión del proyecto de Foundry y el nombre de la implementación del modelo
4. Continúa desde [Módulo 05: implementación en Foundry](05-deploy-to-foundry.md)

---

## Limpia los recursos (opcional)

Si quieres quitar los recursos de Azure creados durante este taller:

### Opción 1: elimina el grupo de recursos (lo elimina todo)

```bash
az group delete --name rg-hosted-agents-workshop --yes --no-wait
```

### Opción 2: elimina solo el agente alojado

1. Abre [ai.azure.com](https://ai.azure.com) → tu proyecto → **Crear** → **Agentes**.
2. Haz clic en tu agente → haz clic en **Eliminar**.

### Opción 3: elimina la implementación del modelo

1. En la barra lateral de Foundry, expande tu proyecto → **Modelos**.
2. Haz clic con el botón derecho en la implementación del modelo → **Eliminar**.

> **Nota sobre los costos:** Los agentes alojados solo generan costos mientras se ejecutan. Si detienes o eliminas el agente, no habrá cargos continuos. La implementación del modelo puede generar un pequeño cargo por la capacidad reservada; elimínala si ya no la necesitas.

---

**Anterior:** [06: verificación en el entorno de pruebas](06-verify-in-playground.md) · **Siguiente:** [08: solución de problemas (Referencia) →](08-troubleshooting.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Descargo de responsabilidad**:
Este documento ha sido traducido utilizando el servicio de traducción automática [Co-op Translator](https://github.com/Azure/co-op-translator). Aunque nos esforzamos por la precisión, tenga en cuenta que las traducciones automatizadas pueden contener errores o inexactitudes. El documento original en su idioma nativo debe considerarse la fuente autorizada. Para información crítica, se recomienda una traducción profesional humana. No somos responsables de cualquier malentendido o interpretación errónea que surja del uso de esta traducción.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->