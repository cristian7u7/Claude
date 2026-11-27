# Claude

Repositorio de trabajo para proyectos creados con Claude Code.

## Estructura

```
.
├── docs/            # Documentación, notas y decisiones del proyecto
├── .github/         # Plantillas de GitHub (PRs)
├── CLAUDE.md        # Instrucciones para Claude al trabajar en este repo
├── .editorconfig    # Formato común (indentación, finales de línea)
├── .gitattributes   # Normalización de finales de línea
└── .gitignore       # Archivos que no se suben (dependencias, secretos, builds)
```

## Cómo trabajar

1. Crea una rama para cada cambio.
2. Haz commits pequeños con mensajes claros.
3. Abre un Pull Request usando la plantilla de `.github/`.

## Secretos

Nunca subas claves ni contraseñas. Usa un archivo `.env` local (está en `.gitignore`)
y documenta las variables necesarias en `.env.example`.
