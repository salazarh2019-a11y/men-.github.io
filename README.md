Markdown

# 🍲 Sistema de Menú Interactivo - El Buen Sazón

Este es un sistema de gestión de menú digital para el restaurante **El Buen Sazón**. Permite actualizar el menú diario en tiempo real, gestionar platos agotados y sincronizar la información automáticamente mediante Google Drive.

## 🚀 Características principales

* **📅 Registro por días:** Cada día de la semana (Lunes a Domingo) tiene su propio menú guardado. No necesitas borrar y escribir cada día.
* **🚫 Gestión de inventario:** Botón rápido para marcar platos como **AGOTADO** con efecto visual inmediato para el cliente.
* **☁️ Sincronización en la Nube:** Utiliza Google Apps Script como base de datos gratuita.
* **🔒 Panel de Control Seguro:** Apartado de edición protegido por clave personalizable.
* **📱 Diseño Responsivo:** Estética rústica (madera y pergamino) optimizada para celulares, tablets y pantallas de local.

## 🛠️ Tecnologías utilizadas

* **HTML5 / CSS3:** Diseño rústico con animaciones y efectos de profundidad.
* **JavaScript (Vanilla):** Lógica de sincronización, auto-guardado y gestión de estados.
* **Google Apps Script API:** Para el almacenamiento de datos en la nube.

## 📖 Cómo usarlo

1.  **Vista Cliente:** Es lo que verán los comensales al escanear un código QR o entrar al link.
2.  **Vista Editor:** * Haz clic en el engranaje (⚙️) en la parte inferior derecha.
    * Ingresa la clave (por defecto: `****`).
    * Modifica los platos o precios. Los cambios se guardan automáticamente a los 2 segundos de dejar de escribir.
    * Usa el botón "Cambiar Día" para organizar el menú de toda la semana.

---
*Desarrollado para El Buen Sazón
