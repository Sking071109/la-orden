# 🎮 La Orden del Bit - Misión XAR-7

## 📋 Descripción del Proyecto

¡Bienvenido, Caballero en Entrenamiento! La **Orden del Bit** necesita tu ayuda. Has sido seleccionado para completar una misión crítica en el inhóspito planeta XAR-7. Un ladrón ha robado las bases de datos del Núcleo Central y tu tarea es recuperarlas.

Pero aquí está el reto: la misión es **interactiva**. Cada decisión que tomes cambiará el curso de la historia. ¿Podrás tomar las decisiones correctas y completar la misión?

Tu trabajo es programar el sistema de decisiones del juego para que funcione correctamente.

**El juego debe:**
- Mostrar una narrativa inmersiva con diferentes escenas
- Permitir al jugador tomar decisiones críticas
- Cambiar la historia según las elecciones del jugador
- Mostrar diferentes finales (buenos, malos y secretos)
- Permitir reiniciar el juego al terminar

---

## 🎯 Objetivos de Aprendizaje

En este proyecto practicarás:
- ✅ Manipulación del DOM con `querySelector`
- ✅ Captura de elementos HTML
- ✅ Eventos con `addEventListener` en botones
- ✅ Condicionales `if` y `else` para tomar decisiones
- ✅ Cambio dinámico de contenido (imágenes, textos)
- ✅ Modificación de estilos con `classList`
- ✅ Creación dinámica de elementos con `createElement`
- ✅ Variables de estado (para controlar el flujo del juego)
- ✅ Manejo de múltiples caminos narrativos

---

## 🚀 Sprint de Desarrollo

### **FASE 1: Conectar el DOM**
**Objetivo:** Capturar todos los elementos HTML que necesitas manipular

- [ ] Capturar el elemento de la imagen del juego
- [ ] Capturar el elemento del texto narrativo
- [ ] Capturar el contenedor de botones
- [ ] Capturar el área de feedback de finales
- [ ] Probar que los elementos se capturen correctamente (usa `console.log()`)

**💡 Pista:** Ya hay un ejemplo completo, solo te faltan 3 elementos por capturar.

---

### **FASE 2: Escena de Introducción**
**Objetivo:** Mostrar la introducción del juego con el botón de inicio

- [ ] Cambiar la imagen a la escena de introducción (`images/1.png`)
- [ ] Mostrar el texto narrativo de introducción
- [ ] Crear un botón "INICIAR MISIÓN"
- [ ] Hacer que el botón cambie la escena a 'decision1' al hacer clic
- [ ] Agregar el botón al contenedor

**💡 Pista:** Usa `document.createElement()` para crear botones y `addEventListener()` para detectar clicks.

---

### **FASE 3: Primera Decisión (3 caminos)**
**Objetivo:** Crear la lógica de la primera decisión con 3 opciones

- [ ] Cambiar la imagen a la escena de decisión (`images/2.png`)
- [ ] Mostrar el texto narrativo de la primera decisión
- [ ] Limpiar los botones anteriores
- [ ] Crear **BOTÓN A**: "🔍 ANALIZAR SEÑALES" → lleva al final bueno
- [ ] Crear **BOTÓN B**: "⚡ AVANZAR SIN ANÁLISIS" → lleva al final malo (gusano)
- [ ] Crear **BOTÓN C**: "🆘 INVESTIGAR EMERGENCIA" → lleva al encuentro con mercaderes
- [ ] Agregar los 3 botones al contenedor

**💡 Pista:** Cada botón debe cambiar `currentScene` a una escena diferente. Usa `if` para detectar cuándo mostrar esta escena.

---

### **FASE 4: Encuentro con Mercaderes**
**Objetivo:** Crear la segunda decisión (ayudar o no a los mercaderes)

- [ ] Cambiar la imagen a la escena de mercaderes (`images/5.png`)
- [ ] Mostrar el texto narrativo del encuentro
- [ ] Limpiar los botones anteriores
- [ ] Crear **BOTÓN 1**: "🔧 AYUDAR A REPARAR" → lleva al final secreto
- [ ] Crear **BOTÓN 2**: "❌ CONTINUAR SOLO" → lleva al final malo (tormenta)
- [ ] Agregar ambos botones al contenedor

**💡 Pista:** Esta escena solo aparece si el jugador eligió el BOTÓN C en la fase anterior.

---

### **FASE 5: Mostrar Finales con Feedback**
**Objetivo:** Mostrar los 4 diferentes finales con su feedback visual

Hay 4 finales posibles:
1. **Final Bueno** (imagen 3) - Misión exitosa ✅
2. **Final Malo - Gusano** (imagen 4) - Devorado ❌
3. **Final Secreto** (imagen 6) - Maestro Digital 🌟
4. **Final Malo - Tormenta** (imagen 7) - Misión fallida ❌

Para cada final debes:
- [ ] Cambiar la imagen correspondiente
- [ ] Mostrar el texto narrativo del final
- [ ] Cambiar `gameEnded` a `true`
- [ ] Mostrar el feedback visual con las clases CSS correctas
- [ ] Marcar el ending como visible removiendo la clase 'hidden'

**💡 Pista:** Usa el objeto `feedbacks` que ya contiene el HTML de cada final. Aplica las clases CSS según el tipo de final.

---

### **FASE 6: Botón de Reinicio**
**Objetivo:** Permitir que el jugador reinicie el juego

- [ ] Crear un botón "🔄 VOLVER A JUGAR"
- [ ] Hacer que el botón reinicie todas las variables (`currentScene = 'intro'`, `gameEnded = false`)
- [ ] Ocultar el feedback de finales (agregar clase 'hidden')
- [ ] Mostrar de nuevo la escena de introducción
- [ ] Agregar el botón al contenedor

**💡 Pista:** Este botón solo aparece cuando el juego termina (`gameEnded === true`).

---

## ✅ Resultado Esperado

Al finalizar, tu juego debe:

1. **Introducción funcional:**
   - Muestra la escena inicial con la imagen correcta
   - Tiene un botón "INICIAR MISIÓN" que funciona

2. **Sistema de decisiones:**
   - Presenta 3 opciones en la primera decisión
   - Cada opción lleva a un camino diferente
   - La opción C lleva a una segunda decisión con 2 caminos

3. **Múltiples finales:**
   - **RUTA 1:** Analizar Señales → ✅ Final Bueno
   - **RUTA 2:** Avanzar sin Análisis → ❌ Final Malo (Gusano)
   - **RUTA 3:** Emergencia → Ayudar → 🌟 Final Secreto
   - **RUTA 4:** Emergencia → No Ayudar → ❌ Final Malo (Tormenta)

4. **Feedback visual diferenciado:**
   - Final Bueno: Fondo verde con mensaje de éxito
   - Finales Malos: Fondo rojo con mensaje de fracaso
   - Final Secreto: Fondo morado con mensaje épico

5. **Experiencia completa:**
   - Cada escena muestra la imagen correcta
   - Los textos narrativos cambian dinámicamente
   - Los botones aparecen y desaparecen según el contexto
   - El juego se puede reiniciar al terminar
   - No hay errores en la consola

---

## 🗺️ Mapa de Rutas del Juego

```
INTRO (imagen 1)
   ↓
[▶ INICIAR MISIÓN]
   ↓
DECISIÓN 1 (imagen 2)
   ├─ [🔍 Analizar] → ✅ FINAL BUENO (imagen 3)
   │
   ├─ [⚡ Avanzar] → ❌ FINAL MALO - Gusano (imagen 4)
   │
   └─ [🆘 Emergencia] → MERCADERES (imagen 5)
                           ↓
                        DECISIÓN 2
                        ├─ [🔧 Ayudar] → 🌟 FINAL SECRETO (imagen 6)
                        └─ [❌ No Ayudar] → ❌ FINAL MALO - Tormenta (imagen 7)
```

---

## 🛠️ Tecnologías

- **HTML5** - Estructura (ya completa)
- **CSS3** - Estilos y animaciones (ya completo)
- **JavaScript (Vanilla)** - Lógica del juego (tu tarea)

---

## 📚 Recursos de Ayuda

- **Better Comments Guía:**
  - `// TODO:` = Tareas que debes completar
  - `// !` = ¡Importante! Presta atención especial
  - `// ?` = Pregunta o ayuda conceptual
  - `// *` = Información adicional útil

- **Consola del navegador:** Usa `console.log()` para verificar que tu código funciona
- **F12:** Abre las herramientas de desarrollador para ver errores

---

## 🎓 Consejos del Senior Developer

> *"Este juego tiene múltiples caminos. No intentes programarlo todo de una vez. Ve paso a paso: primero la intro, luego la primera decisión, luego los finales. Así es como trabajamos los profesionales."*

> *"Los comentarios en `acript.js` son tus mejores amigos. Léelos con atención. Cada TODO tiene pistas que te guiarán."*

> *"Si algo no funciona, usa `console.log(currentScene)` para ver en qué escena estás. El debug es parte del proceso."*

> *"Recuerda: en JavaScript, cada `{` debe tener su `}`. Usa la indentación para ver la estructura del código."*

---

## 🏆 Bonus Challenge (Opcional)

Si terminas el ejercicio, intenta:
- Agregar efectos de sonido a los botones
- Crear animaciones de transición entre escenas
- Agregar un sistema de puntos según las decisiones
- Validar que las narrativas se lean completamente antes de continuar
- Crear un contador de veces que has jugado
- Agregar nuevas imágenes, escenas y decisiones. ¡Deja volar tu imaginación!

---

## 🎯 Criterios de Éxito

Tu misión se considera completa cuando:
- ✅ El juego inicia correctamente con la introducción
- ✅ Los 3 botones de la primera decisión funcionan
- ✅ Cada botón lleva a la escena correcta
- ✅ Los 4 finales se pueden alcanzar
- ✅ El feedback visual es diferente para cada tipo de final
- ✅ El botón de reinicio funciona correctamente
- ✅ No hay errores en la consola del navegador

---

**¡Que la lógica te acompañe, joven programador! 💻✨**

---

**Desarrollado para:** Bootcamp de Programación para Jóvenes  
**Dificultad:** ⭐⭐ Intermedio  
**Conceptos:** DOM, Eventos, Condicionales, Variables de Estado  
**Versión:** 1.0
