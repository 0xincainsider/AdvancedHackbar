# Changelog

Todos los cambios notables de HackBar serán documentados en este archivo.

## [3.0.0] - 2024-02-08

### 🎉 Nueva Versión Mayor - Reescritura Completa

#### ✨ Agregado
- **Arquitectura Modular**: Sistema completamente reorganizado con separación clara de responsabilidades
  - `config/payloads.js`: Configuración centralizada de todos los payloads
  - `utils/encoding.js`: Utilidades reutilizables de encoding y hashing
  - Sistema de componentes separados

- **Interfaz Moderna**:
  - Nuevo diseño dark mode profesional
  - Sistema de tabs para organizar payloads
  - Notificaciones visuales elegantes
  - Animaciones suaves
  - Diseño responsive

- **Payloads SQL Mejorados**:
  - Union Based (básico, null, order by)
  - Error Based (básico, database, version)
  - Boolean Based (true, false, substring)
  - Time Based (MySQL, MSSQL, PostgreSQL)
  - Information Schema completo
  - WAF Bypass avanzado

- **Nuevas Categorías de Payloads**:
  - XSS (básico, avanzado, bypass)
  - File Inclusion (LFI, RFI)
  - Command Injection
  - Múltiples métodos de encoding

- **Sistema de Hashing**:
  - MD5
  - SHA1
  - SHA256
  - SHA512

- **Gestión de Estado**:
  - Auto-guardado de campos
  - Persistencia de datos POST y Referer
  - Historial de requests

#### 🔄 Cambiado
- Migrado de sistema antiguo XUL a WebExtensions API moderna
- Reescritura completa del background script como Service Worker
- Nueva estructura de directorios más organizada
- Sistema de comunicación mejorado entre popup y background

#### 🐛 Corregido
- Problemas de compatibilidad con navegadores modernos
- Errores en la generación de payloads SQL
- Issues con encoding de caracteres especiales
- Problemas de UI en diferentes resoluciones

#### 📚 Documentación
- README completo con ejemplos de uso
- Guía de instalación detallada (INSTALL.md)
- Ejemplo de payloads personalizados (CUSTOM_PAYLOADS_EXAMPLE.js)
- Comentarios en código para facilitar contribuciones

#### 🎨 UI/UX
- Nuevo esquema de colores moderno
- Iconografía consistente con emojis
- Mejor organización de botones
- Tooltips informativos
- Sistema de notificaciones no intrusivo

#### 🛠️ Developer Experience
- Código modular y fácil de extender
- Sistema de configuración centralizado
- Estructura clara para agregar nuevos payloads
- Ejemplos documentados
- Separación de lógica de negocio y presentación

### 🔜 Por Venir en Futuras Versiones

#### [3.1.0] - Planeado
- Historial de payloads usados
- Favoritos/bookmarks de payloads
- Exportar/Importar configuración
- Templates personalizados
- Más payloads de NoSQL

#### [3.2.0] - Planeado
- Integración con Burp Suite
- Modo claro/oscuro toggle
- Payloads para APIs (JSON, XML, GraphQL)
- Generador de wordlists
- Fuzzing básico

#### [4.0.0] - Futuro
- Sistema de plugins
- Marketplace de payloads
- Análisis automático de vulnerabilidades
- Reportes de pentesting
- Colaboración en tiempo real

---

## [2.0.0] - Legacy (Versión Original)

### Características Principales (Sistema Antiguo)
- Manipulación básica de URLs
- Payloads SQL básicos
- Encoding URL y Base64
- Sistema XUL (Firefox antiguo)

### Problemas Conocidos
- No compatible con navegadores modernos
- UI desactualizada
- Código difícil de mantener
- Funcionalidades limitadas

---

## Formato del Changelog

Este changelog sigue el formato de [Keep a Changelog](https://keepachangelog.com/es/1.0.0/),
y este proyecto adhiere a [Semantic Versioning](https://semver.org/lang/es/).

### Tipos de Cambios
- `Agregado` para nuevas funcionalidades
- `Cambiado` para cambios en funcionalidad existente
- `Deprecado` para funcionalidades que serán removidas
- `Removido` para funcionalidades removidas
- `Corregido` para corrección de bugs
- `Seguridad` en caso de vulnerabilidades

### Versionado
- MAJOR (X.0.0): Cambios incompatibles con versiones anteriores
- MINOR (0.X.0): Nueva funcionalidad compatible con versiones anteriores
- PATCH (0.0.X): Correcciones de bugs compatibles con versiones anteriores
