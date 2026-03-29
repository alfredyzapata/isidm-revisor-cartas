# ISIDM — Revisor de Cartas Descriptivas

Skill para Claude Code que actúa como **revisor académico oficial** de las
Cartas Descriptivas del ISIDM (Instituto Superior de Investigación y Docencia
para el Magisterio), Zapopan, Jalisco.

## ¿Qué hace este skill?

Evalúa las Cartas Descriptivas elaboradas por los docentes de posgrado del ISIDM,
verificando:

- **Cumplimiento normativo** (Procedimiento DGESuM Agosto 2024)
- **Consistencia numérica** (créditos, horas HBCA/HTI)
- **Coherencia pedagógica** (alineación objetivos→contenidos→evaluación)
- **Calidad académica** (nivel de posgrado, bibliografía APA 7, rúbricas)
- **Orientación correcta** (MCE profesionalizante vs. DIE investigación)

Emite un **dictamen formal** con 75 criterios organizados en 10 secciones + 4
verificaciones transversales.

## Programas que cubre

| Programa | Nivel | Créditos | Semestres | Orientación |
|----------|-------|----------|-----------|-------------|
| MCE — Maestría en Ciencias de la Educación | Maestría | 80 | 4 | Profesionalizante |
| DIE — Doctorado en Investigación Educativa | Doctorado | 94 | 6 | Investigación |

## Instalación

### Opción 1 — Instalación directa (personal)

```bash
git clone https://github.com/TU-USUARIO/isidm-revisor-cartas.git \
  ~/.claude/skills/revisor-cartas
```

Luego invoca con:
```
/revisor-cartas
```

### Opción 2 — Como plugin (recomendado para equipos)

1. Crea un marketplace en tu organización GitHub (ver [documentación de plugins](https://code.claude.com/docs))
2. Añade este repositorio a tu marketplace
3. Instala con:

```bash
/plugin marketplace add TU-ORG/claude-plugins
/plugin install isidm-revisor-cartas@TU-ORG
```

Luego invoca con:
```
/TU-ORG:revisor-cartas
```

## Uso

1. Carga la Carta Descriptiva del docente (DOCX, PDF o texto pegado)
2. Invoca el skill: `/revisor-cartas`
3. El sistema identificará automáticamente si es MCE o DIE
4. Recibirás un dictamen estructurado con:
   - Resultado global (✅ Aprobada / ⚠️ Con observaciones / ❌ Requiere correcciones)
   - Evaluación sección por sección (Secciones 0-10)
   - Verificaciones de coherencia transversal
   - Fortalezas identificadas
   - Observaciones prioritarias con orientación de corrección
   - Instrucciones para segunda entrega (si aplica)

## Base normativa

- Procedimiento DGESuM versión **Agosto 2024**
- Acuerdo SEP **17/11/17** (sistema de créditos)
- Acuerdo SEP **20/10/22** (modalidades mixtas)
- Normativa interna ISIDM / SEJ

## Estructura del repositorio

```
isidm-revisor-cartas/
├── .claude-plugin/
│   └── plugin.json                    # Manifiesto del plugin
├── skills/
│   └── revisor-cartas/
│       ├── SKILL.md                   # Instrucciones principales del skill
│       └── knowledge/
│           ├── programa-mce.md        # Conocimiento completo del MCE
│           ├── programa-die.md        # Conocimiento completo del DIE
│           ├── normativa-dgesum.md    # Procedimiento DGESuM + Acuerdos SEP
│           └── criterios-evaluacion.md # 75 criterios de evaluación
└── README.md
```

## Institución

**Instituto Superior de Investigación y Docencia para el Magisterio (ISIDM)**
Prol. Av. Tepeyac No. 6565, Col. Haciendas del Tepeyac
C.P. 45053, Zapopan, Jalisco
Tel. 33 36 20 54 24 y 33 36 20 54 59

Dependencia: Secretaría de Educación Jalisco (SEJ) →
Subsecretaría de Formación y Atención al Magisterio →
Dirección de Posgrados en Educación

---

*Skill desarrollado con Claude Code | Versión 1.0.0 | Marzo 2026*
