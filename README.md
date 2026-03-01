# 🔍 Simulador Semiótico: Anuncios Inmobiliarios

Una aplicación web interactiva diseñada para la asignatura de **Diseño Digital Publicitario**. Este simulador permite a los estudiantes realizar un análisis comparativo de anuncios inmobiliarios a través de la teoría de los signos, demostrando cómo diferentes decisiones de diseño construyen realidades visuales completamente distintas.

## 🎯 Objetivo del Proyecto
Facilitar la comprensión práctica de conceptos semióticos complejos (Semántica, Sintáctica, Pragmática y Realidad Mediatizada) mediante la exploración interactiva de casos de estudio reales o simulados ("Enfoque Corporativo" vs. otras alternativas).

## ✨ Características Principales

* **Barra de Estudiante (Sticky):** Un panel superior fijado que permite al alumno ingresar sus datos (nombre, correo institucional), buscar términos y acceder a acciones rápidas (Exportar a PDF, Enviar).
* **Módulo Teórico Visual:** Tarjetas conceptuales que resumen los pilares de la semiótica visual de Charles Sanders Peirce aplicados al diseño.
* **Simulador con *Hotspots*:** Áreas de imagen interactiva donde los estudiantes pueden pasar el cursor sobre puntos pulsantes para revelar *tooltips* con análisis específicos de cada signo visual.
* **Visualización de Datos:** Contenedor preparado para la integración con Chart.js para mostrar métricas del análisis.
* **Cuestionario de Evaluación:** Un formulario completo con preguntas de opción múltiple, validación visual de respuestas (correctas/incorrectas), área de justificación de texto y un panel dinámico de puntuación.
* **Flujo de Entrega Simulado:** Modal interactivo para confirmar el envío de la actividad directamente al correo del docente encargado.
* **Diseño Responsivo y Optimizado para Impresión:** Adaptable a dispositivos móviles y con una hoja de estilos de impresión (`@media print`) que oculta elementos innecesarios de la interfaz para generar PDFs limpios.

## 🛠️ Tecnologías Utilizadas

* **HTML5:** Estructura semántica del documento.
* **CSS3:** Diseño responsivo utilizando CSS Grid y Flexbox. Uso intensivo de variables nativas (`:root`) para un sistema de diseño coherente y animaciones por *keyframes*.
* **Fuentes Tipográficas:** [Google Fonts](https://fonts.google.com/) (`Fraunces` para títulos con carácter y `Outfit` para lectura clara).
* **Librerías Externas:** [Chart.js (v4.4.1)](https://www.chartjs.org/) cargado vía CDN para los gráficos estadísticos.

## 🚀 Instalación y Uso

Dado que el proyecto está construido con tecnologías web estándar (Frontend puro), no requiere de ningún entorno de servidor o compilación para su visualización básica.

1. Clona este repositorio o descarga los archivos.
2. Asegúrate de tener conexión a internet (para cargar las fuentes tipográficas y la librería Chart.js).
3. Abre el archivo `index.html` en cualquier navegador web moderno (Chrome, Firefox, Safari, Edge).

## 🗂️ Estructura de la Interfaz

1.  **Cabecera (`.site-header`):** Contexto de la actividad (Semana 1).
2.  **Teoría (`.theory-row`):** Repaso de conceptos fundamentales.
3.  **Simulador (`.sim-grid`):** Visor de imágenes con *hotspots* (`.hs`) y *tooltips* (`#g-tip`).
4.  **Gráficos (`.chart-wrap`):** Contenedor de Chart.js con pestañas interactivas.
5.  **Formulario (`.form-section`):** Cuestionario y lógica de validación del estudiante.
6.  **Cierre y Footer:** Conclusiones del ejercicio y créditos de la asignatura.