# 🧩 Montar SFTP como unidad en Windows (SSHFS-Win)

## 📌 Descripción

Guía rápida para mapear una conexión **SFTP** como una unidad de red en Windows (tipo `Z:`), permitiendo trabajar con ella como si fuera una carpeta local.

---

## ⚙️ Requisitos

* Windows 10 / 11
* Acceso SFTP:

  * Servidor (ej: `sftp.midominio.com`)
  * Usuario
  * Contraseña o clave

---

## 📥 Instalación

### 1. Instalar WinFsp

Descargar desde:
[https://github.com/winfsp/winfsp/releases](https://github.com/winfsp/winfsp/releases)
O desde:
[https://winfsp.dev/rel/](https://winfsp.dev/rel/)

Instalar normalmente (Next → Next → Install)

---

### 2. Instalar SSHFS-Win

Descargar desde:
[https://github.com/winfsp/sshfs-win/releases](https://github.com/winfsp/sshfs-win/releases)

👉 Descargar el archivo `.msi` (ej: `sshfs-win-x64.msi`)

Instalar normalmente.

---

## 🔐 Guardar credenciales (recomendado)

1. Panel de control
2. Administrador de credenciales
3. Credenciales de Windows
4. Agregar credencial

Rellenar:

* Dirección: `servidor_sftp`
* Usuario: `usuario`
* Contraseña: `password`

---

## 🔗 Mapear unidad de red

1. Abrir **Explorador de archivos**
2. Ir a **Este equipo**
3. Click en **Conectar a unidad de red**

### Configuración:

* Unidad: `Z:` (o la que quieras)
* Carpeta:

```
\\sshfs\usuario@servidor
```

### Ejemplo:

```
\\sshfs\adrian@sftp.midominio.com
```

✔ Marcar:

* "Conectar de nuevo al iniciar sesión"

---

## ⚠️ Alternativa (si falla)

Usar:

```
\\sshfs.r\usuario@servidor
```

👉 Mejora compatibilidad (especialmente en Azure SFTP)

---

## 🔌 Puerto personalizado

Si el servidor usa otro puerto:

```
\\sshfs\usuario@servidor!puerto
```

### Ejemplo:

```
\\sshfs\usuario@servidor!2222
```

---

## ✅ Resultado esperado

* Aparece unidad de red (`Z:`)
* Acceso a archivos como carpeta normal
* Permite copiar, pegar, arrastrar, guardar, etc.

---

## ⚠️ Problemas comunes

* ❌ Usuario incorrecto
* ❌ Contraseña incorrecta
* ❌ Puerto bloqueado
* ❌ Firewall
* ❌ Azure SFTP → usar `sshfs.r`

---

## 🧠 Notas

* No hay interfaz gráfica para SSHFS-Win
* Funciona integrado en Windows
* La conexión depende de red (puede ser más lenta que local)

---

## 🎯 Resumen rápido

```
Instalar → Guardar credenciales → Mapear con \\sshfs\usuario@servidor → Listo
```

---
