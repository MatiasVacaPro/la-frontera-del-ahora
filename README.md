# La Frontera del Ahora

> _Una metáfora visual del tiempo humano como materia en movimiento._

Este proyecto intenta representar la vida **no como una cuenta regresiva**, sino como **materia en movimiento**.

- El **pasado** es agua: cambia, fluye, nunca se fija.
- El **futuro** es arena: quieta, moldeable, esperando forma.
- El **presente** es la frontera donde ambos se tocan.

**No es un calendario.**  
**No es un reloj.**  
Es una experiencia visual del tiempo existencial.

---

## 🌊 ¿Qué verás?

Al abrir `index.html`, verás:

- **Océano rojo** (tu vida vivida): olas orgánicas que respiran, generadas con ruido Perlin
- **Arena cálida** (tu vida por vivir): textura granulada, quieta, potencial puro
- **Frontera irregular**: el presente, donde agua y arena se encuentran
- **Grid fantasma**: 52×75 celdas (semanas×años), apenas visible
- **Línea dorada**: tu cumpleaños, un hilo vertical que atraviesa todo

No hay botones. No hay menús. Solo tiempo fluyendo.

---

## 🎨 Filosofía

> "Lo vivido debe sentirse como una cámara vertical mirando el océano.  
> Las olas deben subir y bajar, teñidas de rojo intenso, como memoria viva.  
> 
> Lo no vivido no debe sentirse vacío.  
> Debe sentirse como arena húmeda: capaz de sostener forma, pero aún sin historia."

Este proyecto **no busca exactitud matemática**. Busca **verdad emocional**.

Lee más en [`manifesto.md`](manifesto.md).

---

## 🚀 Cómo usarlo

### Opción 1: Navegador
```bash
open index.html
```
Presiona `F11` para pantalla completa.

### Opción 2: Como wallpaper (macOS)
1. Descarga [Plash](https://apps.apple.com/app/plash/id1494023538) (gratis)
2. Plash → "Add Website or File" → Selecciona `index.html`
3. Configura reload: 86400s (1 día)

---

## ⚙️ Personalización

Abre `index.html` en un editor de texto. Todo está comentado en español.

### Cambiar tu fecha de nacimiento
```javascript
// ========== CONFIGURA TU VIDA AQUÍ ==========
const BIRTH_DATE = new Date(2004, 7, 25); // Año, Mes (0-11), Día
const LIFE_EXPECTANCY_YEARS = 75;
```

### Ajustar colores del océano
```javascript
// Color base (rojo profundo)
const deepR = 90, deepG = 0, deepB = 0;

// Color de las crestas (rojo intenso)
const crestR = 255, crestG = 26, crestB = 26;
```

### Cambiar velocidad de respiración
```javascript
// Respiración más lenta: reduce 0.0005 a 0.0003
const breath = Math.sin(time * 0.0005) * 0.15 + 0.85;
```

Más detalles técnicos en los comentarios del código.

---

## 🤝 Cómo contribuir

Buscamos:
- ✨ Shaders
- 🌊 Texturas orgánicas
- 🎨 Ruido natural
- 💡 Iluminación poética
- 🫁 Movimiento que respire

**No** buscamos:
- ❌ UI/Dashboards
- ❌ Botones o menús
- ❌ Gráficas de datos
- ❌ Información estática

### Stack técnico
- Canvas / WebGL
- GLSL Shaders
- Three.js (opcional)
- Perlin/Simplex noise

### Ideas para contribuir
- Nuevas texturas de agua (shadertoy, GLSL)
- Nuevas arenas (partículas, granos)
- Nuevas formas de frontera
- Efectos de luz (bloom, god rays)
- Nuevas metáforas visuales

Lee [`ideas.md`](ideas.md) para más inspiración.

---

## 📜 Licencia

MIT - Úsalo, modifícalo, compártelo.

---

## 💭 Créditos

Este no es un proyecto técnico.  
Es un experimento de percepción.

Creado con la necesidad de ver el tiempo como algo más que números.
