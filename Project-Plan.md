# 🎧 Proyecto: Visuales con Caracteres Controlados por Audio

Este proyecto busca explorar el vínculo entre audio y visuales usando caracteres en pantalla. A través de distintos objetivos, se va construyendo un sistema que analiza audio (archivos o en vivo) y genera visualizaciones en tiempo real.

---

## 🧩 Objetivo 1: Controlar Audio

- **Descripción:** Aprender a cargar un archivo de audio, reproducirlo, pausarlo y detenerlo.
- **Herramientas:** SFML (Simple and Fast Multimedia Library)
- **Resultado Esperado:** Un programa que permita cargar un archivo de audio y controlar su reproducción mediante comandos.
- **Tareas:**
  1. Configurar SFML en tu entorno de desarrollo.
  2. Escribir un programa que cargue un archivo de audio y permita controlar su reproducción.
  3. Ajustar el volumen.

---

## 🔍 Objetivo 2: Analizar el Audio

- **Descripción:** Obtener parámetros del audio, como la amplitud (volumen) y las frecuencias, para usarlos en la generación de visuales.
- **Herramientas:** SFML, FFT (Transformada Rápida de Fourier)
- **Resultado Esperado:** Un programa que muestre en tiempo real la amplitud del audio y/o las frecuencias dominantes.
- **Tareas:**
  1. Acceder a los datos de audio en bruto.
  2. Implementar un análisis básico de amplitud (volumen).
  3. Implementar FFT para analizar las frecuencias.

---

## 🎨 Objetivo 3: Generar Visuales con Caracteres

- **Descripción:** Usar los parámetros del audio (amplitud, frecuencias) para controlar la aparición y disposición de caracteres en la pantalla.
- **Herramientas:** SFML o Consola
- **Resultado Esperado:** Un programa que muestre caracteres en la pantalla controlados por el audio.
- **Tareas:**
  1. Mapear los parámetros del audio (amplitud, frecuencia) a caracteres.
  2. Mostrar caracteres en la consola o en una ventana gráfica.
  3. Ajustar visualización en tiempo real.

---

## ✨ Objetivo 4: Mejorar la Visualización

- **Descripción:** Refinar la visualización para que sea más atractiva y responda mejor al audio.
- **Herramientas:** SFML o OpenGL (si es necesario)
- **Resultado Esperado:** Visualización más dinámica y estéticamente agradable.
- **Tareas:**
  1. Añadir colores, animaciones o efectos visuales.
  2. Experimentar con formas de mapear el audio a caracteres.
  3. Optimizar el rendimiento.

---

## 🎙️ Objetivo 5: Integrar Audio en Vivo

- **Descripción:** Permitir que el programa funcione con audio en vivo (micrófono o entrada en tiempo real).
- **Herramientas:** SFML o PortAudio
- **Resultado Esperado:** Un programa que genere visuales a partir de audio en vivo.
- **Tareas:**
  1. Configurar la captura de audio en tiempo real.
  2. Adaptar el análisis y visualización para tiempo real.
  3. Ajustar latencia y rendimiento.

---

## 🧩 Objetivo 6: Proyecto Final

- **Descripción:** Integrar todos los componentes en un programa completo que genere visuales con caracteres controlados por parámetros de audio.
- **Herramientas:** Combinación de SFML y otras herramientas necesarias.
- **Resultado Esperado:** Un programa funcional y bien estructurado que cumpla con la idea original.
- **Tareas:**
  1. Refactorizar el código para modularidad.
  2. Añadir una interfaz de usuario.
  3. Documentar el proyecto y probar con diferentes tipos de audio.

---

