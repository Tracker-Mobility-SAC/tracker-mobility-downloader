<div align="center">

<img src="src/assets/img/logo-toolbar-tracker-mobility.png" alt="Tracker Mobility Logo" width="450">

<br/>
<br/>

# 📱 Sistema de Gestión de Visitas en Campo

<h3 align="center">
  <i>Proyecto desarrollado para Tracker Mobility SAC</i>
</h3>

<br/>

<p align="center">
  <img src="https://img.shields.io/badge/versión-1.2.0-4A90E2?style=for-the-badge&labelColor=1a1a2e" alt="Versión">
  <img src="https://img.shields.io/badge/licencia-Propietaria-E74C3C?style=for-the-badge&labelColor=1a1a2e" alt="Licencia">
  <img src="https://img.shields.io/badge/Android-7.0+-3DDC84?style=for-the-badge&logo=android&logoColor=white&labelColor=1a1a2e" alt="Android">
  <img src="https://img.shields.io/badge/Estado-Producción-2ECC71?style=for-the-badge&labelColor=1a1a2e" alt="Estado">
</p>

<br/>

<h2>🚀 Solución empresarial para la digitalización de procesos de validación en campo</h2>

<br/>

<p align="center">
  <strong>⚡ Desarrollado por Metasoft Solutions SAC</strong>
</p>

<br/>

<p align="center">
  <a href="https://pub-f4bd5db9be684595ae70cb0b206be30a.r2.dev/tracker-mobility-1.2.0.apk">
    <img src="https://img.shields.io/badge/⬇️_DESCARGAR_APK-57MB-3DDC84?style=for-the-badge&logo=android&logoColor=white&labelColor=1a1a2e" alt="Descargar APK">
  </a>
  <a href="LEGAL.md">
    <img src="https://img.shields.io/badge/📄_DOCUMENTACIÓN_LEGAL-Ver-F39C12?style=for-the-badge&labelColor=1a1a2e" alt="Legal">
  </a>
  <a href="mailto:soporte@metasoft.pe">
    <img src="https://img.shields.io/badge/💬_SOPORTE-24/7-2ECC71?style=for-the-badge&labelColor=1a1a2e" alt="Soporte">
  </a>
</p>

<br/>

---

</div>

<br/>

## 📋 Descripción del Proyecto

<blockquote>
<p>
Esta es una <strong>aplicación móvil empresarial</strong> desarrollada por <strong>Metasoft Solutions SAC</strong> para su cliente <strong>Tracker Mobility SAC</strong>, diseñada para optimizar y digitalizar los procesos de visitas domiciliarias y validación de información en campo.
</p>
</blockquote>

La plataforma proporciona a Tracker Mobility SAC una herramienta robusta y segura para gestionar visitas de campo, capturar evidencias documentales y enviar los resultados al sistema central (ERP) de la empresa.

<br/>
<br/>

## 🌐 Este Repositorio

Contiene la **página de descarga** de la aplicación: un sitio estático, sin dependencias ni compilación, disponible en [tracker-mobility-sac.github.io/tracker-mobility-downloader](https://tracker-mobility-sac.github.io/tracker-mobility-downloader/). El APK está alojado en Cloudflare R2, no en el repositorio.

| Archivo | Contenido |
|:--------|:----------|
| [`index.html`](index.html) | La página: textos, versión, tamaño y enlace directo al APK |
| [`src/assets/js/app.js`](src/assets/js/app.js) | Botón de descarga, carrusel, aviso en iOS y año del pie de página |
| [`src/assets/styles/main.css`](src/assets/styles/main.css) | Colores y estilos de la página |
| [`src/assets/css/components.css`](src/assets/css/components.css) | Texto del logo |
| [`src/assets/img/`](src/assets/img/) | Logo, icono y capturas de la aplicación |

### Publicar una versión de la aplicación

1. Subir el APK a R2 con el nombre `tracker-mobility-<versión>.apk` y comprobar que su URL responde.
2. Poner esa URL en `CONFIG.APK_FILE` (`src/assets/js/app.js`), que usan el botón y el enlace directo, y en el enlace directo de `index.html`, que es el que funciona sin JavaScript.
3. Actualizar en `index.html` la versión, el tamaño y el aviso para quienes tienen otra versión instalada.
4. Cambiar el sufijo `?v=<versión>-build<código>-<fecha>` de los CSS y del JS en `index.html`, para que el navegador no use los archivos guardados.
5. Actualizar en este README la versión, la URL y el tamaño del APK.
6. Llevar los cambios a `master`: GitHub Pages publica la raíz de esa rama. El trabajo se integra en `develop`.

Para ver la página en local basta con servir la carpeta, por ejemplo con `npx serve`.

<br/>
<br/>

<div align="center">

## ✨ Características Principales

<br/>

</div>

<table>
<tr>
<td width="33%" align="center">
<img src="https://img.icons8.com/fluency/96/000000/marker.png" width="72"/>
<br/><br/>
<h3>📍 Ubicación del Domicilio</h3>
<p>Abre en Google Maps la dirección de la visita</p>
</td>
<td width="33%" align="center">
<img src="https://img.icons8.com/fluency/96/000000/camera.png" width="72"/>
<br/><br/>
<h3>📸 Captura de Evidencias</h3>
<p>Fotografías del domicilio y de los documentos</p>
</td>
<td width="33%" align="center">
<img src="https://img.icons8.com/fluency/96/000000/offline.png" width="72"/>
<br/><br/>
<h3>📡 Modo Offline</h3>
<p>El formulario se guarda en el teléfono y el verificador lo envía al tener conexión</p>
</td>
</tr>
<tr>
<td width="33%" align="center">
<img src="https://img.icons8.com/fluency/96/000000/security-checked.png" width="72"/>
<br/><br/>
<h3>🔐 Seguridad</h3>
<p>Acceso con credenciales corporativas y sesión guardada de forma cifrada</p>
</td>
<td width="33%" align="center">
<img src="https://img.icons8.com/fluency/96/000000/document.png" width="72"/>
<br/><br/>
<h3>📋 Gestión de Visitas</h3>
<p>Registro y seguimiento completo</p>
</td>
<td width="33%" align="center">
<img src="https://img.icons8.com/fluency/96/000000/audit.png" width="72"/>
<br/><br/>
<h3>🔍 Informes</h3>
<p>Consulta de los informes de las visitas realizadas</p>
</td>
</tr>
</table>

<br/>
<br/>

<div align="center">

## 💻 Requisitos del Sistema

<br/>

</div>

<div align="center">

| Requisito | Especificación |
|:----------|:---------------|
| 🤖 **Sistema Operativo** | Android 7.0 (Nougat) o superior |
| 💾 **Almacenamiento** | Más de 57 MB libres (tamaño del APK), además del espacio para las fotos |
| 📷 **Cámara** | 5MP o superior |
| 🌐 **Conectividad** | WiFi o Datos móviles para iniciar sesión, ver las visitas y enviarlas |

</div>

<br/>
<br/>

---

<br/>

<div align="center">

## 🏢 Información Corporativa

<br/>

</div>

<table align="center">
<tr>
<td width="30%" align="center">
<img src="https://img.icons8.com/fluency/96/000000/company.png" width="96"/>
</td>
<td width="70%">
<br/>

### Metasoft Solutions SAC

**Empresa peruana especializada en el desarrollo de soluciones tecnológicas empresariales**, enfocada en la transformación digital de procesos corporativos mediante software innovador, seguro y escalable.

<br/>
</td>
</tr>
</table>

<br/>

<div align="center">

| 📌 Información | 📝 Detalle |
|:---------------|:-----------|
| 🏢 **Razón Social** | Metasoft Solutions Sociedad Anónima Cerrada |
| 🆔 **RUC** | [Número de RUC] |
| 🌎 **País** | Perú 🇵🇪 |
| 💼 **Sector** | Desarrollo de Software y Soluciones Tecnológicas |

</div>

<br/>

### 📞 Contacto Corporativo

<br/>

<div align="center">

| 📱 Canal | 🔗 Contacto |
|:---------|:------------|
| 🌐 **Sitio Web** | [www.metasoft.pe](https://www.metasoft.pe) |
| 📧 **Email General** | [info@metasoft.pe](mailto:info@metasoft.pe) |
| 💬 **Soporte Técnico** | [soporte@metasoft.pe](mailto:soporte@metasoft.pe) |
| ⚖️ **Asuntos Legales** | [legal@metasoft.pe](mailto:legal@metasoft.pe) |

</div>

<br/>
<br/>

---

<br/>

<div align="center">

## 👥 Equipo de Desarrollo

<br/>

### 💼 Desarrolladores Principales

<br/>

</div>

<table>
<tr>
<td align="center" width="50%">

<img src="https://img.icons8.com/fluency/96/000000/user-male-circle.png" width="120"/>

<br/>

### Janover Gonzalo Saldaña Vela

**🚀 Desarrollador Full Stack · Líder Técnico**

<br/>

<p align="center">
  <a href="mailto:janover@metasoft.pe">
    <img src="https://img.shields.io/badge/📧_Email-janover@metasoft.pe-4A90E2?style=for-the-badge&labelColor=1a1a2e" alt="Email">
  </a>
</p>

<br/>

**🎯 Especialización:**

- 📱 Desarrollo móvil Android
- 🏗️ Arquitectura de software
- 🔧 Sistemas backend

<br/>

**✅ Responsabilidades:**

- Arquitectura de la aplicación
- Módulo de sincronización
- Implementación de seguridad
- Optimización de rendimiento

<br/>

</td>
<td align="center" width="50%">

<img src="https://img.icons8.com/fluency/96/000000/user-male-circle.png" width="120"/>

<br/>

### Claudio Jesús Moreno Rosales

**🎨 Desarrollador Full Stack · Especialista UX**

<br/>

<p align="center">
  <a href="mailto:claudio@metasoft.pe">
    <img src="https://img.shields.io/badge/📧_Email-claudio@metasoft.pe-4A90E2?style=for-the-badge&labelColor=1a1a2e" alt="Email">
  </a>
</p>

<br/>

**🎯 Especialización:**

- 🎨 Diseño de experiencia de usuario
- 📱 Frontend móvil
- ✅ Control de calidad

<br/>

**✅ Responsabilidades:**

- Diseño de interfaz de usuario
- Módulo de captura de evidencias
- Apertura de direcciones en Google Maps
- Testing y QA

<br/>

</td>
</tr>
</table>

<br/>

<div align="center">

### 🤝 Colaboradores

<br/>

</div>

<table align="center">
<tr>
<td align="center" width="25%">
<img src="https://img.icons8.com/fluency/48/000000/test-tube.png" width="48"/><br/><br/>
<b>Equipo de QA</b><br/>
<sub>Pruebas y calidad</sub>
</td>
<td align="center" width="25%">
<img src="https://img.icons8.com/fluency/48/000000/paint-palette.png" width="48"/><br/><br/>
<b>Equipo de Diseño</b><br/>
<sub>Identidad visual</sub>
</td>
<td align="center" width="25%">
<img src="https://img.icons8.com/fluency/48/000000/server.png" width="48"/><br/><br/>
<b>Infraestructura</b><br/>
<sub>Servidores y despliegue</sub>
</td>
<td align="center" width="25%">
<img src="https://img.icons8.com/fluency/48/000000/law.png" width="48"/><br/><br/>
<b>Legal</b><br/>
<sub>Cumplimiento normativo</sub>
</td>
</tr>
</table>

<br/>
<br/>

---

<br/>

<div align="center">

## 📦 Tecnologías Utilizadas

<br/>

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white&labelColor=1a1a2e" alt="Android">
  <img src="https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white&labelColor=1a1a2e" alt="Flutter">
  <img src="https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white&labelColor=1a1a2e" alt="Dart">
</p>

<br/>

<table align="center">
<tr>
<td align="center" width="16.66%">
<img src="https://img.icons8.com/fluency/48/000000/android-os.png" width="48"/><br/><br/>
<b>Flutter</b><br/>
<sub>Dart</sub>
</td>
<td align="center" width="16.66%">
<img src="https://img.icons8.com/fluency/48/000000/database.png" width="48"/><br/><br/>
<b>Hive</b><br/>
<sub>Almacenamiento local</sub>
</td>
<td align="center" width="16.66%">
<img src="https://img.icons8.com/fluency/48/000000/module.png" width="48"/><br/><br/>
<b>BLoC</b><br/>
<sub>Clean Architecture</sub>
</td>
<td align="center" width="16.66%">
<img src="https://img.icons8.com/fluency/48/000000/lock.png" width="48"/><br/><br/>
<b>Secure Storage</b><br/>
<sub>Sesión cifrada</sub>
</td>
<td align="center" width="16.66%">
<img src="https://img.icons8.com/fluency/48/000000/cloud.png" width="48"/><br/><br/>
<b>Dio</b><br/>
<sub>Cliente HTTP</sub>
</td>
<td align="center" width="16.66%">
<img src="https://img.icons8.com/fluency/48/000000/api-settings.png" width="48"/><br/><br/>
<b>RESTful</b><br/>
<sub>API Backend</sub>
</td>
</tr>
</table>

<br/>
<br/>

---

<br/>

<div align="center">

## 📄 Documentación

<br/>

</div>

<p align="center">
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/📜_LICENSE-Licencia_Propietaria-E74C3C?style=for-the-badge&labelColor=1a1a2e" alt="License">
  </a>
  <a href="LEGAL.md">
    <img src="https://img.shields.io/badge/⚖️_LEGAL-Términos_y_Políticas-F39C12?style=for-the-badge&labelColor=1a1a2e" alt="Legal">
  </a>
  <a href="mailto:dev@metasoft.pe">
    <img src="https://img.shields.io/badge/📚_Docs_Técnicas-Contactar-4A90E2?style=for-the-badge&labelColor=1a1a2e" alt="Docs">
  </a>
</p>

<br/>

<table align="center">
<tr>
<td align="center" width="50%">
<img src="https://img.icons8.com/fluency/48/000000/document.png" width="56"/><br/><br/>
<b><a href="LICENSE">Licencia</a></b><br/>
<sub>Software propietario</sub>
</td>
<td align="center" width="50%">
<img src="https://img.icons8.com/fluency/48/000000/law-document.png" width="56"/><br/><br/>
<b><a href="LEGAL.md">Legal</a></b><br/>
<sub>Términos y políticas</sub>
</td>
</tr>
</table>

<br/>
<br/>

---

<br/>

<div align="center">

## 📞 Soporte y Contacto

<br/>

</div>

<table align="center">
<tr>
<td align="center" width="33%">
<img src="https://img.icons8.com/fluency/96/000000/technical-support.png" width="80"/><br/><br/>
<h3>🆘 Soporte Técnico</h3>
<p><a href="mailto:soporte@metasoft.pe">soporte@metasoft.pe</a></p>
<p><b>⏰ 24/7 Disponible</b></p>
</td>
<td align="center" width="33%">
<img src="https://img.icons8.com/fluency/96/000000/sales-performance.png" width="80"/><br/><br/>
<h3>💼 Ventas</h3>
<p><a href="mailto:ventas@metasoft.pe">ventas@metasoft.pe</a></p>
<p><b>⏰ Lun-Vie 8:00-18:00</b></p>
</td>
<td align="center" width="33%">
<img src="https://img.icons8.com/fluency/96/000000/law.png" width="80"/><br/><br/>
<h3>⚖️ Legal</h3>
<p><a href="mailto:legal@metasoft.pe">legal@metasoft.pe</a></p>
<p><b>⏰ Lun-Vie 9:00-18:00</b></p>
</td>
</tr>
</table>

<br/>
<br/>

---

<br/>

<div align="center">

## ⚖️ Aspectos Legales

<br/>

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Copyright-©_Metasoft_Solutions_SAC-4A90E2?style=for-the-badge&labelColor=1a1a2e" alt="Copyright">
  <img src="https://img.shields.io/badge/Derechos-Todos_Reservados-E74C3C?style=for-the-badge&labelColor=1a1a2e" alt="Derechos">
</p>

<br/>

<table align="center" width="90%">
<tr>
<td align="center">
<br/>

Este software es **propiedad exclusiva** de **Metasoft Solutions SAC** y está protegido por las leyes de propiedad intelectual de la República del Perú y tratados internacionales. 

**El uso no autorizado está prohibido** y sujeto a sanciones legales.

Para información detallada sobre términos de uso, licencia y políticas, consulte el archivo **[LEGAL.md](LEGAL.md)**.

<br/>
</td>
</tr>
</table>

<br/>

<div align="center">

### 📋 Cumplimiento Normativo

<br/>

</div>

<table align="center">
<tr>
<td align="center" width="33%">
<img src="https://img.icons8.com/fluency/48/000000/privacy.png" width="56"/><br/><br/>
<b>Ley N° 29733</b><br/>
<sub>Protección de Datos Personales</sub>
</td>
<td align="center" width="33%">
<img src="https://img.icons8.com/fluency/48/000000/copyright.png" width="56"/><br/><br/>
<b>D.Leg. N° 822</b><br/>
<sub>Derecho de Autor</sub>
</td>
<td align="center" width="33%">
<img src="https://img.icons8.com/fluency/48/000000/certificate.png" width="56"/><br/><br/>
<b>INDECOPI</b><br/>
<sub>Normativa sobre Software</sub>
</td>
</tr>
</table>

<br/>
<br/>

---

<br/>
<br/>

<div align="center">

<img src="src/assets/img/logo-toolbar-tracker-mobility.png" alt="Tracker Mobility Logo" width="300">

<br/>
<br/>

### Proyecto desarrollado para

## **Tracker Mobility SAC**

<p align="center">
  <i>Cliente de Metasoft Solutions SAC</i>
</p>

<br/>
<br/>

---

<br/>

### Desarrollado con excelencia por

## **Metasoft Solutions SAC**

<br/>

<p align="center">
  <a href="https://www.metasoft.pe">
    <img src="https://img.shields.io/badge/🌐_VISITAR_SITIO_WEB-www.metasoft.pe-4A90E2?style=for-the-badge&labelColor=1a1a2e" alt="Website">
  </a>
</p>

<br/>

<p align="center">
  <i>✨ Innovación Tecnológica para Empresas ✨</i>
</p>

<br/>
<br/>

---

<br/>

<p align="center">
  <img src="https://img.shields.io/badge/Hecho_con-❤️_en_Perú-E74C3C?style=for-the-badge&labelColor=1a1a2e" alt="Perú">
  <img src="https://img.shields.io/badge/Copyright-©_Metasoft_Solutions-4A90E2?style=for-the-badge&labelColor=1a1a2e" alt="Copyright">
</p>

<br/>

</div>

