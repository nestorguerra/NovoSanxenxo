# Taller IA · Novo Nordisk · Endocrinología 2026

Web-compañera del taller (prompts copiables + enlaces a herramientas + descargas) y los materiales que se usan en las dinámicas. Pensada para publicarse en **GitHub Pages** y abrirse desde el móvil o el portátil durante la sesión.

## Contenido del repositorio

```
index.html                                   ← la web del taller (página principal)
Playbook_IA_NovoNordisk_Endocrinologia_2026.pdf   ← la guía oficial (30+ páginas)
STEP1_Semaglutida_NEJM2021.pdf               ← Paper STEP 1 (Wilding et al., NEJM 2021)
STEP-UP_Semaglutida_72mg.pdf                 ← Paper STEP UP (Wharton et al., fase 3b)
README.md                                    ← este archivo
```

Los botones **↓ PDF** de la web apuntan a estos archivos con rutas relativas, así que las descargas funcionan en cuanto todo está en la misma carpeta (la raíz del repositorio). Los papers se repiten en varias dinámicas (NotebookLM, presentación con Gemini y póster con imágenes): es lo esperado.

## Cómo publicarlo en GitHub Pages

### Opción A · desde la web de GitHub (sin instalar nada)
1. Crea un repositorio nuevo en GitHub (por ejemplo `taller-ia-novo`), público.
2. Pulsa **Add file → Upload files** y arrastra **todos** los archivos de esta carpeta (el `index.html`, los 3 PDF y el README). Importante: que queden en la **raíz** del repositorio, no dentro de una subcarpeta.
3. **Commit changes**.
4. Ve a **Settings → Pages**. En *Build and deployment* elige **Deploy from a branch**, rama `main` y carpeta `/ (root)`. Guarda.
5. Espera 1-2 minutos. GitHub te dará la URL pública: `https://TU-USUARIO.github.io/taller-ia-novo/`.
6. Ábrela y prueba un botón de descarga: debe bajarte el PDF.

### Opción B · desde la terminal (git)
```bash
cd taller-ia-novo-endocrinologia
git init
git add .
git commit -m "Taller IA Novo Nordisk – web + materiales"
git branch -M main
git remote add origin https://github.com/TU-USUARIO/taller-ia-novo.git
git push -u origin main
```
Después activa Pages igual que en los pasos 4-6 de la Opción A.

## Notas
- **No cambies los nombres de los PDF** ni los muevas a subcarpetas: los enlaces de descarga del `index.html` los buscan por su nombre exacto en la misma carpeta. Si renombras alguno, actualiza también su `href` en el HTML.
- La página no necesita servidor ni build: es HTML estático. Las fuentes (Source Serif 4 e IBM Plex Mono) se cargan desde Google Fonts, así que conviene tener conexión.
- Los botones "Copiar" de cada prompt funcionan en `https://` (GitHub Pages lo es). En `file://` abierto en local, copiar puede fallar según el navegador; subido a Pages funciona siempre.

## Aviso
Material formativo. La herramienta de calculadoras del módulo de *vibe coding* es educativa, no es un producto sanitario. Verifica siempre las cifras y no introduzcas datos identificables de pacientes en herramientas no certificadas.

Néstor Guerra · NCompany · nestor@ncompany.es
