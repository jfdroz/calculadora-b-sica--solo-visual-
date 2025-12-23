# 🧮 Calculadora HTML

![HTML5](https://img.shields.io/badge/HTML5-%23E34F26?logo=html5&logoColor=white) ![Status](https://img.shields.io/badge/status-draft-orange) ![License](https://img.shields.io/badge/license-MIT-blue)


## ✨ Descripción
**Calculadora HTML** es un prototipo simple que contiene la estructura semántica de una calculadora usando HTML5 puro. El repo incluye una maqueta visual con `fieldset`, `output` y botones; **no incluye lógica JavaScript ni estilos CSS** por defecto (ideal como punto de partida para practicar HTML, accesibilidad y añadir funcionalidad).

> 📌 Nota: El archivo principal es `index.html` y actualmente actúa como una interfaz estática.

---

## 🚀 Vista rápida / Demo
- Abrir `index.html` en cualquier navegador para ver la interfaz.
- Sugerencia: para una experiencia de desarrollo, usa la extensión **Live Server** en VS Code o un servidor local con:

```bash
# con Python 3 (desde la carpeta del proyecto)
python -m http.server 8000
# o con npx
npx serve .
```

Abre http://localhost:8000 y navega a `index.html`.

---

## ✅ Características actuales
- Interfaz semántica usando etiquetas HTML5: `header`, `main`, `footer`, `fieldset`, `legend`, `output`.
- Botones con `type="button"` y `data-value` para los dígitos (preparado para enlazar lógica JS).
- Estructura accesible: uso de `aria-label` y `output` para mostrar resultados (base para mejorar la accesibilidad).

---

## 🛠️ Mejora rápida — Snippet de JS sugerido
Si quieres añadir funcionalidad mínima (evaluar expresiones), aquí tienes un ejemplo sencillo. Úsalo como punto de partida y mejora la validación para evitar usar `eval` en producción.

```html
<script>
const out = document.querySelector('output');
let expr = '';

document.querySelectorAll('button').forEach(btn => {
  const v = btn.dataset.value;
  if (v) btn.addEventListener('click', () => { expr += v; out.textContent = expr; });
});

document.querySelector('button[title="AC"]').addEventListener('click', () => { expr = ''; out.textContent = '0.00'; });
// Agrega manejadores para operadores, C (borrar último dígito) y '=' (evaluar) según convenga
</script>
```

---

## 📁 Estructura del proyecto
| Archivo | Descripción |
|---|---|
| `index.html` | Interfaz HTML de la calculadora (maqueta estática) |

---

## 💡 Ideas de mejoras (priorizadas)
1. Añadir **CSS** (tema claro/oscuro y layout responsive).
2. Implementar **JavaScript** para calcular operaciones con validación segura.
3. Añadir **soporte de teclado** y pruebas de accesibilidad (ARIA, focus visible).
4. Tests unitarios para la lógica de cálculo.
5. Publicar en **GitHub Pages** y añadir screenshots/GIF de la app en funcionamiento.

---

## 🤝 Cómo contribuir
1. Haz fork del repositorio.
2. Crea una branch descriptiva: `git checkout -b feature/<nombre>`.
3. Commit con mensajes claros y abre un Pull Request.
4. Sigue el formato de código y añade tests si corresponde.

> 💬 Si quieres, puedo abrir una PR con una implementación inicial en JS y CSS — dime si prefieres que lo haga.

---

## 🧾 Licencia
Incluye una licencia en el repo (por ejemplo MIT). Actualmente no hay archivo `LICENSE`; si quieres, puedo añadir una plantilla MIT.

---

## ✉️ Autor y contacto
Creado por **jfdrozz** — contacto en footer del `index.html`: `jfdrozz@gmail.com`.

---

Gracias por usar este proyecto como base — si quieres, puedo:
- Añadir CSS básico y tema oscuro 🌗
- Implementar la lógica completa en JS con tests ✅
- Traducir el README al inglés 🇬🇧

Dime cuál prefieres y lo hago. ✨
