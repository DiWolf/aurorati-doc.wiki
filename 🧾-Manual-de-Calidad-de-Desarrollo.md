**AuroraTI**  
*Nombre legal: Soluciones Integrales en Tecnologías de la Información del Mayab S.A.S. de C.V.*

---

> 🛡️ Este documento representa el estándar de calidad adoptado por AuroraTI para sus desarrollos profesionales.  
> Está disponible de forma pública como muestra de nuestros procesos internos, sin comprometer datos sensibles.  
> Última actualización: julio de 2025.

---

## 🎯 Propósito

Este manual establece los estándares mínimos que debe cumplir todo proyecto desarrollado bajo el stack Node.js + TypeScript + PostgreSQL + Express + EJS, desplegado en Microsoft Azure, bajo el entorno AlmaLinux. Garantiza escalabilidad, mantenibilidad, seguridad y trazabilidad a nivel empresarial.

---

## 🧱 1. Arquitectura

- Se debe utilizar **Clean Architecture** con estructura inmutable.
- Las capas deben mantenerse separadas: `domain`, `application`, `infrastructure`, `interfaces`, `shared`, `test`.
- Todas las dependencias deben fluir de afuera hacia adentro, nunca al revés.
- Se permite el uso de patrones como:
  - Repository
  - Factory
  - Strategy
  - Service
- Toda nueva funcionalidad debe nacer desde un **caso de uso**.

---

## 📋 2. Gestión de Backlog (Azure DevOps)

### Estructura jerárquica:
- **Epic:** Módulo funcional completo (ej. Módulo de Seguimientos)
- **Feature:** Parte funcional del Epic (ej. Registro de seguimiento)
- **User Story:** "Como [rol], quiero [acción], para [beneficio]"
- **Task:** Acción técnica puntual (ej. Crear DTO, pruebas unitarias, etc.)

### Convenciones:
- Todo ítem debe tener:
  - Descripción clara
  - Prioridad
  - Estimación
  - Criterios de aceptación
  - Definición de Done y Ready

---

## 🧪 3. Pruebas

- Cobertura mínima del 80%
- Uso obligatorio de Jest
- Pruebas unitarias por:
  - Casos de uso
  - Validaciones de dominio
  - Repositorios simulados (mocks)
- Pruebas de integración para endpoints críticos
- Se deben correr automáticamente en CI

---

## 🔐 4. Seguridad

- Validación en capa correcta (no en controlador)
- Uso de Zod o validadores similares
- Sanitización de entrada
- Uso de Helmet (headers)
- Rate limiting
- Logs estructurados
- Trazabilidad por usuario
- Auditoría de cambios críticos

---

## 🚀 5. DevOps / CI/CD

- Uso de Azure DevOps para pipelines
- Branch: `main` protegido
- Validación automática de:
  - Lint
  - Pruebas unitarias
  - Build
- Uso de Azure Key Vault para secretos
- Despliegue a entornos de Staging > Producción

---

## 📚 6. Documentación

- `README.md` técnico obligatorio
- `openapi.yaml` para APIs REST
- Uso de TSDoc en todo archivo `.ts`
- Changelog versionado
- Diagrama de módulos actualizado

---

## 📊 7. Métricas

- Reporte de cobertura de pruebas (badge)
- Dashboard de bugs abiertos/cerrados por sprint
- Seguimiento de errores en producción (Application Insights)

---

## 📦 8. Calidad por módulo

Antes de cerrar un desarrollo, asegúrate de cumplir:

- [ ] Está dentro de una Epic / Feature válida
- [ ] Tiene casos de uso correctamente definidos
- [ ] Pruebas unitarias al 80% o más
- [ ] Documentación generada
- [ ] Seguridad validada
- [ ] Revisado por código estático (eslint)
- [ ] Revisado por GPT Auditor si aplica

---

Este manual es vivo y puede evolucionar. Toda excepción debe estar justificada y documentada.
