# 📘 Bitácora Técnica de Aprendizaje  
## Git, GitHub y Control de Versiones  

**Autor:** Jared Asturizaga  
**Carrera:** Ingeniería de Sistemas Informáticos  
**Universidad:** UNIVALLE  
**Gestión:** 1.2026  

---

## 🎯 Propósito de esta Bitácora

Este repositorio documenta mi proceso de aprendizaje en el uso de Git y GitHub, herramientas fundamentales en el desarrollo de software moderno.

El objetivo no es únicamente aprender comandos, sino:

- Comprender el control de versiones
- Construir disciplina técnica
- Documentar procesos correctamente
- Crear un historial profesional visible
- Desarrollar buenas prácticas desde el inicio

Este documento forma parte de mi crecimiento como futuro Ingeniero de Sistemas Informáticos.

---

# 🧠 1. ¿Qué es Git?

Git es un sistema de control de versiones distribuido.

Permite:

- Registrar cambios en el código
- Volver a versiones anteriores
- Trabajar en equipo sin sobrescribir trabajo
- Mantener historial completo del proyecto

Git funciona de manera local, es decir, puede utilizarse sin conexión a internet.

---

# 🌐 2. ¿Qué es GitHub?

GitHub es una plataforma en la nube que aloja repositorios Git.

Permite:

- Compartir proyectos
- Colaborar con otros desarrolladores
- Mostrar portafolio profesional
- Respaldar proyectos en línea

GitHub utiliza Git como motor de control de versiones.

---

# 💻 3. Instalación de Git en Windows

Descargué Git desde su página oficial e instalé en Windows.

Ruta de instalación:

```
C:\Program Files\Git
```

### Verificación de instalación

```bash
git --version
```

Resultado obtenido:

```
git version 2.53.0.windows.1
```

Esto confirma que Git está correctamente instalado y agregado al PATH del sistema.

---

# ⚙️ 4. Configuración Inicial de Git

Configuré mi identidad global para que cada commit quede correctamente registrado.

```bash
git config --global user.name "Jared Asturizaga"
git config --global user.email "avj2028059@est.univalle.edu"
```

Esto permite que cada cambio tenga:

- Autor
- Correo
- Fecha
- Mensaje descriptivo

---

# 📂 5. Creación del Repositorio en GitHub

Creé un repositorio llamado:

```
bitacora-git
```

Seleccioné conexión mediante **SSH**, obteniendo la siguiente URL:

```
git@github.com:jotadev2904/bitacora-git.git
```

### ¿Por qué SSH?

SSH permite autenticación segura sin ingresar usuario y contraseña en cada operación.

---

# 🗂 6. Inicialización del Proyecto Local

Ubicación del proyecto:

```
C:\UNIVALLE\ING. DE SISTEMAS INFORMÁTICOS\GESTION 1.2026\PROGRAMACION WEB II\VSCODE FILES\bitacora-git
```

Inicialización:

```bash
git init
```

Este comando crea la carpeta oculta:

```
.git
```

La carpeta `.git` contiene:

- Historial de commits
- Configuración del repositorio
- Referencias de ramas
- Registro interno de cambios

Es el corazón del repositorio.

---

# 🧾 7. Primer Commit

```bash
git add .
git commit -m "Inicio de bitacora Git"
```

### Explicación

`git add .`  
Envía los archivos al área de preparación (staging area).

`git commit`  
Crea un punto en el historial del proyecto.

Cada commit contiene:

- Identificador único (hash)
- Autor
- Fecha
- Mensaje
- Snapshot del proyecto

---

# 🔗 8. Conexión con el Repositorio Remoto

```bash
git remote add origin git@github.com:jotadev2904/bitacora-git.git
git push -u origin main
```

### Explicación

- `origin` → nombre del repositorio remoto
- `-u` → establece la rama remota como referencia por defecto
- `main` → rama principal del proyecto

Después de esto, el proyecto quedó sincronizado entre:

- Repositorio local
- Repositorio en GitHub

---

# 🔄 9. Flujo de Trabajo Diario

Cada vez que realizo cambios:

```bash
git add .
git commit -m "Descripción clara del cambio"
git push
```

Este flujo permite:

- Registrar cambios
- Mantener historial ordenado
- Sincronizar con GitHub

---

# 📝 10. Sintaxis Básica de Markdown

## Títulos

```markdown
# Título principal
## Subtítulo
### Sección
```

## Negrita y cursiva

```markdown
**Negrita**
*Cursiva*
```

## Código en línea

```markdown
`git init`
```

## Bloques de código

```markdown
```bash
git init
git add .
git commit -m "mensaje"
```
```

## Listas

```markdown
- Elemento 1
- Elemento 2
- Elemento 3
```

---

# 🚀 Reflexión Profesional

Este repositorio no representa únicamente un ejercicio académico.

Representa el inicio de mi historial profesional en el uso de herramientas de control de versiones.

Mi objetivo es que cada repositorio futuro:

- Esté documentado correctamente
- Tenga commits claros
- Refleje evolución técnica
- Muestre disciplina y constancia

GitHub no será solo un espacio para subir tareas, sino una evidencia pública de crecimiento profesional.

---

# 📌 Conclusión

El aprendizaje de Git y GitHub no se limita a comandos.

Implica comprender:

- Control de versiones
- Trabajo colaborativo
- Buenas prácticas
- Documentación técnica
- Responsabilidad sobre el código

Este es el primer capítulo de una trayectoria que seguirá creciendo.