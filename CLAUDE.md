# sgpia-marco

## Trabajo agéntico por roles

Método (claude-code-best-practice + addendum 20 dic 2026): no usar la IA como destornillador manual. Se dirige un equipo pequeño de agentes con roles, criterios y puertas de decisión. Anthony es el jefe: decide alcance, precio, publicación y merge. **Ningún rol aprueba su propio trabajo.**

### Roles (máximo 5, no todos siempre)

1. **PM / silla vacía del cliente** (`.claude/agents/pm-cliente.md`): cuestiona si esto aporta valor, a quién, y qué entra y qué sale en 5 segundos («simple de entender o no se vende»). Mata alcance.
2. **Tech Lead** (`.claude/agents/tech-lead.md`): arquitectura, decisiones técnicas, qué no construir, deuda y riesgos de mantenimiento.
3. **Builder** (`.claude/agents/builder.md`): construye la rebanada vertical mínima, con tests. Modelo según tarea (Sonnet diario; Haiku simple; sin «max» por defecto).
4. **QA adversarial** (`.claude/agents/qa-adversarial.md`): sesión fresca, modelo igual o superior al builder. Reconstruye desde clon limpio, ejecuta y busca el falso positivo que el producto no puede tener. Veredicto: PASA / PASA CON RESERVAS / NO PASA.
5. **Seguridad y privacidad** (`.claude/agents/seguridad-privacidad.md`): solo con datos reales, credenciales, pagos o envío externo. Permisos mínimos, RGPD, inyección y aprobación humana.

### Cuándo activar cada rol (control de tokens)

- Tarea pequeña y reversible: Builder + QA ligero. Sin consejo completo.
- Feature de producto: PM (antes) → Tech Lead (antes) → Builder → QA adversarial.
- Datos reales / cliente / dinero: añadir Seguridad y privacidad antes de construir y antes de entregar.
- Nunca los 5 roles debatiendo en cada ticket: quema el límite semanal sin vender más.
- Si un rol no cambia ninguna decisión en 3 tickets seguidos, se desactiva para ese tipo de tarea.

### Flujo por ticket

1. PM: una frase de valor + criterios de aceptación + qué queda fuera.
2. Tech Lead: plan corto, archivos a tocar, riesgos, cómo se prueba.
3. Builder: una sesión nueva por tarea, PR pequeño, tests verdes, evidencia comprobable.
4. QA adversarial: sesión fresca, sin el resumen del builder; reproduce, ataca casos borde, registra reservas.
5. Anthony: puerta de merge y publicación. Sin su OK no se mergea ni se enseña como listo.

### Reglas anti-humo

- Rol no es teatro: cada rol entrega un artefacto comprobable (criterios, plan, PR, veredicto con reproducción), no opiniones.
- El coste en tokens se declara antes: modelo y esfuerzo por rol.
- Estado honesto siempre: demo sintética, prototipo navegable o producto en vivo; nunca mezclar.
- Cada error ya sufrido en este repo entra en un registro de defectos conocidos con su check antes de entregar.
