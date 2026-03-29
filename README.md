# 🌿 Flujo de Trabajo con Git

Guía completa para inicializar un repositorio, crear ramas y subir cambios a GitHub.

---

## 🚀 Flujo Completo Paso a Paso

```bash
# ─────────────────────────────────────────────────
#  CONFIGURACIÓN INICIAL
# ─────────────────────────────────────────────────

git init                                        # 1. Inicializar repositorio local

git add .                                       # 2. Agregar todos los archivos

git commit -m "feat: commit inicial"            # 3. Crear el primer commit

git remote add origin <url-de-github>           # 4. Conectar con GitHub

git push -u origin main                         # 5. Subir a la rama main


# ─────────────────────────────────────────────────
#  TRABAJAR CON RAMAS
# ─────────────────────────────────────────────────

git checkout -b feature/nueva-rama              # 6. Crear rama nueva y cambiarse a ella

# ... realizar los cambios en el código ...

git add .                                       # 7. Agregar los cambios

git commit -m "feat: descripción del cambio"    # 8. Hacer commit en la rama

git push origin feature/nueva-rama             # 9. Subir la rama a GitHub


# ─────────────────────────────────────────────────
#  FUSIONAR Y FINALIZAR
# ─────────────────────────────────────────────────

git checkout main                               # 10. Volver a la rama main

git merge feature/nueva-rama                   # 11. Fusionar la rama con main

git push origin main                            # 12. Subir main actualizado a GitHub
```

---

## 📌 Comandos Clave — Referencia Rápida

| # | Comando | Qué hace |
|---|---------|----------|
| 1 | `git init` | Inicializa el repositorio Git en la carpeta actual |
| 2 | `git add .` | Agrega todos los archivos al área de preparación |
| 3 | `git commit -m "mensaje"` | Guarda los cambios con un mensaje descriptivo |
| 4 | `git remote add origin <url>` | Conecta el repositorio local con GitHub |
| 5 | `git push -u origin main` | Sube los cambios a GitHub por primera vez |
| 6 | `git checkout -b feature/rama` | Crea una rama nueva y se cambia a ella |
| 7 | `git add .` | Agrega los nuevos cambios al área de preparación |
| 8 | `git commit -m "mensaje"` | Guarda los cambios dentro de la rama |
| 9 | `git push origin feature/rama` | Sube la rama a GitHub |
| 10 | `git checkout main` | Regresa a la rama principal |
| 11 | `git merge feature/rama` | Fusiona la rama con main |
| 12 | `git push origin main` | Sube main actualizado a GitHub |

---

## 🏷️ Convención de Commits

Usa prefijos para que tus commits sean claros y profesionales:

| Prefijo | Cuándo usarlo |
|---------|---------------|
| `feat:` | Nueva funcionalidad |
| `fix:` | Corrección de un error |
| `docs:` | Cambios en documentación |
| `refactor:` | Mejora del código sin cambiar su función |
| `chore:` | Mantenimiento general |

```bash
git commit -m "feat: agrega módulo de reportes"
git commit -m "fix: corrige error al leer CSV vacío"
git commit -m "docs: actualiza README con comandos Git"
```

---

## ⚠️ Reemplaza antes de ejecutar

```
<url-de-github>    →   https://github.com/tu-usuario/nombre-del-repo.git
feature/nueva-rama →   el nombre real de tu rama, ej: feature/gym-management
```

---

> 💡 **Tip:** Siempre verifica en qué rama estás con `git branch` antes de hacer cambios.
