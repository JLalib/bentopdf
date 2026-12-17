# 📄 BentoPDF: Kit de herramientas PDF autohospedado y centrado en la privacidad

[![GitHub](https://img.shields.io/badge/GitHub-alam00000%2Fbentopdf-181717?logo=github)](https://github.com/alam00000/bentopdf)
[![Docker](https://img.shields.io/badge/Docker-ghcr.io%2Falam00000%2Fbentopdf--simple-2496ED?logo=docker)](https://github.com/alam00000/bentopdf/pkgs/container/bentopdf-simple)
[![License](https://img.shields.io/badge/License-AGPL--3.0%20%7C%20Commercial-orange)](https://www.bentopdf.com/licensing)

## 📋 Descripción general

**BentoPDF** es un kit de herramientas PDF potente, gratuito y de código abierto que funciona completamente en el lado del cliente. Todos los procesamientos ocurren en el navegador del usuario, garantizando que los archivos nunca salgan del dispositivo. Es autohospedable mediante Docker, archivos estáticos o en plataformas como Vercel y Netlify, y ofrece más de 50 herramientas para organizar, editar, convertir, proteger y optimizar documentos PDF. Procesamiento 100% en el navegador sin límites de archivos, sin registro y sin envío de datos a servidores externos.

## ✨ Características principales

- **Organizar y gestionar PDFs**: Fusionar, dividir, reordenar, rotar, extraer páginas, eliminar páginas, N-Up, alternar páginas, posterizar, añadir páginas en blanco, invertir orden, añadir y extraer adjuntos, dividir páginas, combinar en página única, crear folletos, comparar PDFs, ver metadatos, empaquetar en ZIP
- **Editar y modificar PDFs**: Editor PDF con anotaciones, resaltado, redacción, comentarios, formas, imágenes, búsqueda; editar texto existente reutilizando fuentes incrustadas; crear formularios rellenables con campos de texto, casillas, desplegables, firmas; rellenar formularios incluyendo XFA; numeración de páginas y Bates; marcas de agua, encabezados y pies de página; recortar, desesquivar, convertir fuentes a contornos, invertir colores, cambiar fondo y color de texto, aplanar, eliminar anotaciones, eliminar páginas en blanco, editar marcadores, sellos, tabla de contenidos, efecto escáner, ajustar colores
- **Convertir a PDF**: Imágenes (JPG, PNG, BMP, GIF, TIFF, WebP, SVG, HEIC, PSD, JP2, JPX, PNM, PGM, PBM, PPM, PAM, JXR); Office (Word DOCX/DOC/ODT/RTF, Excel XLSX/XLS/ODS/CSV, PowerPoint PPTX/PPT/ODP, ODT, ODS, ODP, ODG, RTF, CSV); Markdown, texto plano, JSON, XML; e-books (EPUB, MOBI, FB2); cómics (CBZ/CBR); XPS/OXPS; email (EML, MSG); Apple Pages, WordPerfect, WPS, Publisher, Visio
- **Convertir desde PDF**: A imagen (JPG, PNG, WebP, BMP, TIFF); a SVG; a escala de grises; extraer texto, JSON, CSV, Excel; extraer tablas; OCR para hacer PDFs escaneados buscables y copiables
- **Seguridad y optimización**: Comprimir, reparar, cifrar/descifrar con contraseña, cambiar permisos, firmar (dibujo, texto, imagen), firma digital criptográfica con certificados X.509 (clave privada nunca sale del navegador), validar firmas, redactar contenido, editar y eliminar metadatos, linearizar para web, sanitizar, fijar tamaño de página, analizar dimensiones, eliminar restricciones de PDFs firmados digitalmente
- **Automatización**: Constructor de flujos de trabajo PDF con editor visual de nodos para crear pipelines de procesamiento personalizados
- **Internacionalización**: Interfaz disponible en 13 idiomas completos: inglés, chino simplificado, chino tradicional, francés, alemán, indonesio, italiano, portugués, turco, vietnamita, coreano, ruso, persa
- **Despliegue flexible**: Autohospedado vía Docker (imagen simple sin marketing o comercial), hosting estático (Netlify, Vercel, GitHub Pages, Cloudflare Pages), Podman Quadlet para systemd, despliegue air-gapped/offline con script automatizado, subdirectorio personalizado, branding personalizado, desactivación selectiva de herramientas

## 📋 Requisitos del sistema

- **Node.js v18 o superior** (para desarrollo y build local)
- **npm, yarn o pnpm** (gestores de paquetes)
- **Docker y Docker Compose** (para despliegue contenedorizado recomendado)
- **Navegador moderno** con soporte para SharedArrayBuffer (requerido para conversión Office vía LibreOffice WASM)
- **Contexto seguro** (HTTPS o localhost) y aislamiento de origen cruzado (COOP/COEP) para funciones avanzadas

## 🐳 Instalación

### Docker Compose (recomendado)

Crea un archivo `docker-compose.yml` con la imagen autohospedada (sin marketing) y levanta el servicio.

```yaml
services:
  bentopdf:
    image: ghcr.io/alam00000/bentopdf-simple:latest
    container_name: bentopdf
    restart: unless-stopped
    ports:
      - 3000:8080
```

```bash
# Ejecutar
docker-compose up -d
```

### Docker directo (imagen simple)

Ejecuta la imagen preconstruida desde GitHub Container Registry. Puerto 3000 en el host mapeado al 8080 del contenedor.

```bash
docker run -p 3000:8080 ghcr.io/alam00000/bentopdf-simple:latest
```

### Docker directo (imagen comercial)

Imagen completa con landing page y marketing, usada en bentopdf.com. Requiere licencia comercial para despliegues propietarios.

```bash
docker run -p 3000:8080 ghcr.io/alam00000/bentopdf:latest
```

### Podman Quadlet (systemd)

Configuración para ejecutar como servicio systemd de usuario en Linux.

```ini
# ~/.config/containers/systemd/bentopdf.container
[Unit]
Description=BentoPDF - Privacy-first PDF toolkit
After=network-online.target

[Container]
Image=ghcr.io/alam00000/bentopdf-simple:latest
ContainerName=bentopdf
PublishPort=3000:8080
AutoUpdate=registry

[Service]
Restart=always

[Install]
WantedBy=default.target
```

```bash
# Habilitar
systemctl --user daemon-reload
systemctl --user enable --now bentopdf
```

### Build desde fuente (desarrollo)

Clona el repositorio, instala dependencias y levanta el servidor de desarrollo Vite.

```bash
git clone https://github.com/alam00000/bentopdf.git
cd bentopdf
npm install
npm run dev
# Disponible en http://localhost:5173
```

### Build producción local + preview

Compila la aplicación y sirve los estáticos con Vite preview.

```bash
npm run build
npm run preview
# Disponible en http://localhost:4173
```

### Hosting estático (Netlify, Vercel, GitHub Pages)

Descarga el artefacto `dist-{version}.zip` de GitHub Releases, extrae y sube a tu proveedor de hosting estático. Ver guía oficial [STATIC-HOSTING.md](https://github.com/alam00000/bentopdf/blob/main/STATIC-HOSTING.md).

```bash
# Descargar dist-{version}.zip desde https://github.com/alam00000/bentopdf/releases
# Extraer y servir la carpeta dist con cualquier servidor estático
npx http-server -c-1 ./dist-1.7.3
# http://localhost:8080
```

## ⚙️ Configuración

1. **Configuración WASM (PyMuPDF, Ghostscript, CoherentPDF)**: Las bibliotecas AGPL se cargan en runtime desde jsDelivr CDN por defecto. Para despliegues air-gapped o servidores internos, sobrescribe las URLs en build time via Docker build args o variables de entorno.

2. **Despliegue air-gapped / offline**: Script automatizado `prepare-airgap.sh` descarga WASM, OCR y fuentes, construye la imagen Docker y genera bundle portable con `setup.sh` para transferir a red aislada.

3. **Branding personalizado**: Reemplaza nombre, logo y texto de pie de página en build time. Funciona en ambos modos (simple y comercial).

4. **Desactivar herramientas específicas**: Lista de IDs de herramienta (URL sin .html) para ocultar de UI, búsqueda, atajos y acceso directo. En build time o runtime via `config.json` montado.

5. **Desactivar contador de estrellas GitHub**: Elimina la petición a `api.github.com` del bundle. En modo simple ya está desactivado por defecto.

6. **Idioma por defecto**: Establece el idioma inicial de la UI en build time. Usuario puede cambiarlo después.

7. **Despliegue en subdirectorio**: Compila con `BASE_URL` incluyendo barras inicial y final. Funciona en Docker y hosting estático.

8. **Proxy CORS para firma digital**: Requerido para obtener cadenas de certificado de autoridades externas. Despliegue en Cloudflare Workers con lista de orígenes permitidos.

9. **Modo compresión (gzip/brotli)**: Genera copias `.gz` y/o `.br` junto a archivos de texto y WASM para servidores con `gzip_static`/`brotli_static`.

10. **Usuario no root personalizado (PUID/PGID)**: Usa `Dockerfile.nonroot` para ejecutar con UID/GID específicos (NAS, Kubernetes).

11. **Puerto personalizado**: Cambia el puerto interno de nginx (default 8080) via variable de entorno `PORT`.

## 🚀 Primeros pasos

1. **Elige tu método de despliegue**: Docker Compose (recomendado), Docker directo, Podman Quadlet, build desde fuente, o hosting estático
2. **Configura el puerto**: Por defecto el puerto 3000 en el host mapea al 8080 del contenedor
3. **Accede a la aplicación**: Abre el navegador en `http://localhost:3000` (Docker) o la URL correspondiente según tu método
4. **Verifica el funcionamiento**: La interfaz debe cargar completamente en el navegador sin errores de consola
5. **Configura HTTPS para producción**: Necesario para funciones avanzadas (SharedArrayBuffer, COOP/COEP)
6. **Personaliza según necesidades**: Ajusta branding, idioma, herramientas habilitadas, configuración WASM según tu entorno

## 💡 Casos de uso

- Oficinas y equipos que necesitan manipular PDFs sin subir documentos confidenciales a la nube
- Entornos regulados (salud, finanzas, gobierno) que requieren procesamiento local y despliegue air-gapped
- Desarrolladores que integran herramientas PDF en aplicaciones web propias (licencia comercial)
- Usuarios individuales que buscan alternativa gratuita y privada a Adobe Acrobat
- Automatización de flujos de trabajo PDF recurrentes mediante el constructor visual de pipelines
- Conversión masiva de formatos Office, imágenes, e-books y correo a PDF sin límites de tamaño
- Firma digital criptográfica con certificados X.509 manteniendo la clave privada en el navegador
- OCR en documentos escaneados para hacerlos buscables y copiables sin servicios externos

## 🔒 Acceso remoto seguro

Para acceso remoto seguro en producción, se recomienda:
- Desplegar detrás de un reverse proxy (nginx, Traefik, Caddy) con terminación TLS
- Configurar headers de seguridad: `Cross-Origin-Opener-Policy: same-origin`, `Cross-Origin-Embedder-Policy: require-corp`
- Usar autenticación adicional (Authelia, Authentik, Cloudflare Access) si se expone a internet
- Restringir acceso por IP o VPN para entornos corporativos sensibles

## 🛠️ Gestión y mantenimiento

### Actualización de imagen Docker

Tira de la etiqueta `latest` o versión específica. Las imágenes se publican en GHCR y Docker Hub para ambas variantes (simple y comercial).

```bash
# Self-hosted (simple)
docker pull ghcr.io/alam00000/bentopdf-simple:latest
docker-compose up -d

# Comercial
docker pull ghcr.io/alam00000/bentopdf:latest
docker-compose up -d

# Versión fija
docker pull ghcr.io/alam00000/bentopdf-simple:2.8.12
```

### Gestión de versiones desde fuente

Scripts npm para versionado semántico (patch, minor, major) que actualizan `package.json`, generan changelog y etiquetan git.

```bash
# Patch (2.8.12 - 2.8.13)
npm run release

# Minor (2.8.12 - 2.9.0)
npm run release:minor

# Major (2.8.12 - 3.0.0)
npm run release:major
```

### Backup y persistencia

BentoPDF es **stateless**: no hay base de datos ni volúmenes requeridos. Los archivos procesados permanecen en el navegador del usuario. Solo persiste configuración si se monta `config.json` externo.

### Logs y monitorización

Logs de nginx accesibles via `docker logs bentopdf`. Healthcheck no incluido por defecto; se puede añadir en `docker-compose.yml`.

### Seguridad: non-root y puertos altos

Imagen base `nginx-unprivileged` (UID 101) escuchando en puerto 8080. Para UID/GID específico usar `Dockerfile.nonroot` con `PUID`/`PGID`.

## 📝 Licencia

**Dual licensing**:
- **AGPL-3.0** para uso open source y autohospedado (imagen `bentopdf-simple`)
- **Licencia comercial ($79 lifetime)** para despliegues propietarios, integración en productos comerciales, o uso de la imagen completa (`bentopdf`) con landing page y marketing

Ver detalles completos en: https://www.bentopdf.com/licensing

---

> 📖 **Artículo original**: [BentoPDF: Kit de herramientas PDF autohospedado y centrado en la privacidad](https://genbyte.blogspot.com/2026/11/bentopdf-kit-de-herramientas-pdf.html)  
> 🎥 **Vídeo tutorial**: [Canal GENBYTE en YouTube](https://www.youtube.com/@GENBYTE)  
> 💬 **Comunidad**: [Discord](https://discord.gg/Bgq3Ay3f2w) | 📧 **Contacto**: genbyte@proton.me