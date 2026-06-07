# 🏦 HackLab Bank — Laboratorio de Pentesting Web

![Educativo](https://img.shields.io/badge/Propósito-Educativo-blue)
![OWASP Top 10](https://img.shields.io/badge/Cubre-OWASP%20Top%2010-red)
![Sin backend](https://img.shields.io/badge/Stack-HTML%20%2B%20JS%20puro-green)
![Licencia](https://img.shields.io/badge/Licencia-MIT-lightgrey)

> ⚠️ **AVISO:** Esta aplicación contiene vulnerabilidades **intencionales** con fines educativos.  
> Está inspirada en proyectos como [OWASP WebGoat](https://owasp.org/www-project-webgoat/), [DVWA](https://dvwa.co.uk/) y [Juice Shop](https://owasp.org/www-project-juice-shop/).

---

## ¿Qué es HackLab Bank?

**HackLab Bank** es una aplicación web que simula un portal bancario con vulnerabilidades **diseñadas deliberadamente** para que estudiantes de ciberseguridad puedan:

- Aprender a identificar vulnerabilidades del **OWASP Top 10**
- Practicar técnicas de **pentesting web** en un entorno seguro y legal
- Entender cómo piensan los atacantes para poder **defender mejor**

No requiere instalación, base de datos ni servidor. Es un único archivo HTML que funciona en cualquier navegador.

---

## ⚖️ Aviso Legal — MUY IMPORTANTE

```
Este laboratorio es SOLO para fines educativos.

✅ LEGAL: Atacar este laboratorio en tu propio equipo o servidor.
✅ LEGAL: Aprender las técnicas aquí mostradas con fines defensivos.
✅ LEGAL: Compartir este recurso con otros estudiantes de seguridad.

❌ ILEGAL: Usar estas técnicas en sistemas sin autorización explícita del propietario.
❌ ILEGAL: Acceder a sistemas ajenos aunque sean vulnerables.
❌ ILEGAL: Usar este conocimiento para causar daño a terceros.

El acceso no autorizado a sistemas informáticos es un delito tipificado en
prácticamente todos los países del mundo (art. 197 bis CP en España,
Computer Fraud and Abuse Act en EE.UU., Ley 1273 en Colombia, etc.)

Solo ataca sistemas donde tengas PERMISO ESCRITO del propietario.
```

---

## 🎯 Vulnerabilidades incluidas

| # | Vulnerabilidad | Categoría OWASP | Dificultad | Ubicación |
|---|---------------|-----------------|------------|-----------|
| 1 | SQL Injection — Login bypass | A03:2021 | 🟢 Fácil | Formulario de login |
| 2 | SQL Injection — Extracción de datos | A03:2021 | 🟡 Medio | Buscador de usuarios |
| 3 | XSS Stored | A03:2021 | 🟡 Medio | Sección de comentarios |
| 4 | IDOR | A01:2021 | 🟢 Fácil | Formulario de transferencia |
| 5 | Broken Access Control | A01:2021 | 🟢 Fácil | Panel de administración |
| 6 | Mass Assignment | A04:2021 | 🟡 Medio | Formulario de registro |
| 7 | Sensitive Data Exposure | A02:2021 | 🟢 Fácil | Perfil de usuario |
| 8 | CSRF | A01:2021 | 🔴 Difícil | Formulario de transferencia |
| 9 | Sin verificación de contraseña actual | A07:2021 | 🟢 Fácil | Cambio de contraseña |
| 10 | Contraseñas en texto plano | A02:2021 | 🟢 Fácil | Panel admin / búsqueda |

---

## 🚀 Cómo usar

### Opción 1 — Abrir directo en el navegador
Descarga `index.html` y ábrelo con doble clic. Listo.

### Opción 2 — Servidor local (recomendado con Burp Suite)

**Python:**
```bash
cd carpeta-del-proyecto
python3 -m http.server 8080
# Abre: http://localhost:8080
```

**Node.js:**
```bash
npx serve .
# Abre: http://localhost:3000
```

### Opción 3 — GitHub Pages / Netlify / Vercel
Sube el `index.html` y tendrás el laboratorio disponible públicamente para tu equipo o clase.

---

## 💡 Guía de ejercicios

### 1. SQL Injection — Login

**Objetivo:** Acceder sin credenciales válidas.

```
Usuario: ' OR '1'='1
Contraseña: (cualquier cosa)

Usuario: admin'--
Contraseña: (cualquier cosa)
```

**Por qué funciona:** La query construida es:
```sql
SELECT * FROM users WHERE username='' OR '1'='1' AND password='...'
```
La condición `'1'='1'` siempre es verdadera, devolviendo el primer usuario.

**Cómo prevenirlo:** Usar consultas preparadas (prepared statements) / ORM.

---

### 2. XSS Stored

**Objetivo:** Inyectar código JavaScript que se ejecute en el navegador de otros usuarios.

```html
<!-- Básico -->
<script>alert('XSS')</script>

<!-- Robo de cookie -->
<img src=x onerror="alert(document.cookie)">

<!-- Sin etiqueta script -->
<svg onload=alert('XSS')>

<!-- Redirección -->
<a href="javascript:alert('XSS')">click aquí</a>
```

**Por qué funciona:** El comentario se inserta con `innerHTML` sin sanitizar.

**Cómo prevenirlo:** Usar `textContent` en lugar de `innerHTML`, o sanitizar con DOMPurify.

---

### 3. IDOR (Insecure Direct Object Reference)

**Objetivo:** Acceder a datos de otros usuarios cambiando un ID.

En el formulario de **Transferencia**, prueba IDs del 1 al 5 como destinatario. La respuesta te devuelve el email y datos del usuario sin verificar si tienes autorización para verlos.

**Cómo prevenirlo:** Verificar en el servidor que el usuario autenticado tiene acceso al recurso solicitado.

---

### 4. Broken Access Control — Panel Admin

**Objetivo:** Acceder al panel admin sin ser administrador.

**Método 1:** Desde la consola del navegador (F12):
```javascript
session.role = 'admin'
// Luego haz clic en la pestaña Admin
```

**Método 2:** Regístrate eligiendo rol "Administrador" (Mass Assignment).

**Por qué funciona:** La verificación del rol solo ocurre en el cliente (JavaScript). El servidor no valida nada.

**Cómo prevenirlo:** Verificar permisos en cada endpoint del servidor, nunca confiar en el cliente.

---

### 5. Mass Assignment

**Objetivo:** Crear una cuenta con rol de administrador.

Ve al formulario de registro y selecciona "Administrador" como rol. El sistema lo acepta porque confía en el parámetro enviado por el cliente.

**Cómo prevenirlo:** El servidor debe ignorar el campo `role` del cliente y asignar siempre el rol por defecto.

---

### 6. Sensitive Data Exposure

**Objetivo:** Encontrar datos sensibles expuestos innecesariamente.

Ve a **Perfil → Respuesta de API**. Verás que el servidor devuelve:
- Contraseña en texto plano
- Token de sesión
- Todos los datos internos del usuario

**Cómo prevenirlo:** Nunca devolver campos sensibles. Usar DTOs (Data Transfer Objects) que solo incluyan los campos necesarios.

---

## 🛠️ Herramientas recomendadas para practicar

| Herramienta | Uso | Descarga |
|-------------|-----|----------|
| **Burp Suite Community** | Interceptar y modificar peticiones HTTP | [portswigger.net](https://portswigger.net/burp) |
| **OWASP ZAP** | Scanner automático de vulnerabilidades | [zaproxy.org](https://www.zaproxy.org/) |
| **Firefox DevTools** | Inspeccionar JS, cookies, almacenamiento | Incluido en Firefox |
| **Postman** | Probar APIs manualmente | [postman.com](https://www.postman.com/) |

---

## 📚 Recursos para seguir aprendiendo

- [OWASP Top 10](https://owasp.org/www-project-top-ten/) — Referencia oficial de vulnerabilidades
- [PortSwigger Web Security Academy](https://portswigger.net/web-security) — Gratis, excelente calidad
- [HackTheBox](https://www.hackthebox.com/) — Máquinas vulnerables reales
- [TryHackMe](https://tryhackme.com/) — Laboratorios guiados para principiantes
- [PentesterLab](https://pentesterlab.com/) — Ejercicios de pentesting web

---

## 🏗️ Tecnología

- **Stack:** HTML5 + CSS3 + JavaScript puro (vanilla)
- **Sin dependencias externas**
- **Sin backend ni base de datos**
- **Sin cookies ni almacenamiento persistente real**
- Todo el "banco" vive en memoria del navegador — cada recarga reinicia el estado

---

## 🤝 Contribuir

¿Quieres agregar más vulnerabilidades o ejercicios?

1. Haz fork del repositorio
2. Agrega la vulnerabilidad con su documentación
3. Abre un Pull Request

Ideas para futuras vulnerabilidades:
- [ ] XXE (XML External Entity)
- [ ] SSRF (Server-Side Request Forgery)
- [ ] Path Traversal
- [ ] Insecure Deserialization
- [ ] Rate Limiting bypass

---

## 📄 Licencia

MIT License — Libre para usar, modificar y distribuir con fines educativos.

---

**Recuerda:** Con el conocimiento viene la responsabilidad. Úsalo para construir un internet más seguro, no para dañarlo. 🛡️
