# Estrategia de ramas de SAID

Modelo adoptado: **GitHub Flow + rama de integración `develop`**.

`main` es la rama de producción (siempre desplegable). `develop` acumula el trabajo
integrado y es el punto de partida de las ramas de trabajo. Las ramas de trabajo son
cortas y se eliminan después de fusionarse.

## Ramas principales

| Rama | Propósito | Se crea desde | Se fusiona en |
| --- | --- | --- | --- |
| `main` | Código en producción / despliegue a Vercel | — | — |
| `develop` | Integración de cambios antes de producción | `main` | `main` (vía `release/*`) |

## Prefijos de ramas de trabajo

| Prefijo | Uso | Ejemplo |
| --- | --- | --- |
| `feature/` | Funcionalidad nueva | `feature/frontend-dashboard` |
| `fix/` | Corrección de un defecto | `fix/login-layout` |
| `hotfix/` | Corrección urgente en producción | `hotfix/pago-fallido` |
| `release/` | Preparación de una versión | `release/0.1.0` |
| `docs/` | Documentación | `docs/branching-strategy` |
| `chore/` | Mantenimiento, dependencias, CI/CD | `chore/ci-cd` |
| `refactor/` | Refactor sin cambio de comportamiento | `refactor/auth-service` |
| `test/` | Pruebas | `test/login-flow` |
| `experiment/` | Pruebas de concepto | `experiment/nuevo-router` |

Reglas de nombre: `prefijo/descripcion-en-kebab-case`, minúsculas, sin acentos y
descripción corta pero descriptiva.

## Flujo

### Funcionalidad o corrección normal

```bash
git fetch origin
git switch develop
git pull origin develop
git switch -c feature/nombre-corto
# ...commits con Conventional Commits...
git push -u origin feature/nombre-corto
# Abrir Pull Request hacia develop
```

Después de aprobado el PR, fusionar en `develop` con **merge** (no rebase: las ramas
pueden ser compartidas) y borrar la rama de trabajo.

### Corrección urgente (hotfix)

```bash
git switch main
git pull origin main
git switch -c hotfix/nombre-corto
# ...commit...
git push -u origin hotfix/nombre-corto
# PR hacia main Y, después, hacia develop
```

`hotfix/*` nace siempre de `main`, nunca de `develop`.

### Preparación de versión

```bash
git switch develop
git switch -c release/0.1.0
# Ajustes finales, changelog, versionado semántico
# PR hacia main y, si hay cambios, hacia develop
```

## Mensajes de commit

Formato: `tipo(alcance): descripción en imperativo`.

Tipos: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`, `perf`, `ci`, `revert`.

Ejemplos:

- `feat(auth): add login validation`
- `fix(frontend): serve logo from public root`
- `docs(repo): document branching strategy`

## Protecciones recomendadas en GitHub

En `Settings > Branches > Branch protection rules`, aplicar a `main` y `develop`:

- exigir Pull Request antes de fusionar;
- exigir pases de CI (cuando existan);
- exigir resolución de conversaciones;
- bloquear force-push y borrado;
- exigir firma de commits si el equipo la usa.
