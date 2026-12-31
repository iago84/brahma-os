# BRAHMA OS — auditoría, checklist y roadmap
Fecha: 2026-12-31. Rama: audit/2026-12-31-roadmap.

## Diagnóstico provisional
Es la dirección preferente para una distribución Linux con IA local, reversible y con consentimiento explícito. Existe plan de perfiles PC/ARM, pipeline live-build y BRAHMA CORE, pero no se ha observado ninguna ejecución de Actions. En el árbol actual sí aparecen base.list, desktop-pc.list y services.list; su contenido y compatibilidad deben verificarse antes de dar por resuelto el build.

## Checklist P0 — ISO y base
- [x] Confirmar que existen las listas base.list, desktop-pc.list y services.list; su contenido aún requiere validación de paquetes.
- [ ] Ejecutar build ISO en runner limpio y conservar logs completos (workflow es manual/tag; aún sin ejecución verificada).
- [ ] Arrancar ISO en VM UEFI y BIOS si se declara soporte.
- [ ] Probar instalación, primer arranque, red, audio, GPU y actualización.
- [ ] Publicar SHA256, SBOM, versión y artefactos reproducibles.
- [ ] Definir un único perfil PC soportado antes de abrir ARM/mobile.
- [ ] Documentar rollback y recuperación del sistema.

## Checklist P0 — BRAHMA CORE
- [ ] Mapear qué código está realmente integrado frente a documentación de copias locales.
- [ ] Verificar API, autenticación, permisos, auditoría y política de aprobación.
- [ ] Implementar cola durable, idempotencia, cancelación y recuperación.
- [ ] Conectar chat Ollama con límites, timeouts y control de recursos.
- [ ] Completar ingesta real de documentos; no etiquetar metadata-only como RAG.
- [ ] Tests de seguridad: autorización, traversal, prompt injection y operaciones privilegiadas.

## Checklist P1 — integración
- [ ] Definir contratos para NAIRA AGENT, MEMORY, MODEL y TOOLS.
- [ ] Mantener acciones privilegiadas detrás de autorización explícita y rollback.
- [ ] Probar CPU-first y hardware de referencia.
- [ ] Crear actualizaciones firmadas y política de soporte.

## Roadmap
P0.1 cerrar build ISO PC → P0.2 boot/install/upgrade VM → P0.3 hardening CORE → P1.1 integrar servicios NAIRA por API → P1.2 piloto hardware → P2 evaluar perfiles ARM/mobile.

## Criterio de salida
No declarar distro estable hasta tener ISO reproducible, arranque e instalación verificados, actualización/rollback y pruebas de seguridad. No duplicar el trabajo de NAIRA-SO-SYSTEM.