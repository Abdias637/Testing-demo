### Ejecución de Pruebas

Para ejecutar las pruebas en tu entorno local:

* **Todas las pruebas Unitarias y de Widget:**
    ```bash
    flutter test
    ```
* **Pruebas de Integración (E2E):** (Asegúrate de tener un emulador/dispositivo conectado)
    ```bash
    flutter test integration_test/app_test.dart
    ```
* **Pruebas Golden:**
    * Para generar o actualizar las imágenes *golden*:
        ```bash
        flutter test --update-goldens
        ```
    * Para ejecutar las pruebas *golden* (comparar con las imágenes existentes):
        ```bash
        flutter test
        ```
* **Análisis Estático (Lints):**
    ```bash
    dart analyze
    # Opcional, si tienes Flutter SDK en tu PATH:
    # flutter analyze
    ```
* **Pruebas de Carga (con k6):** (Requiere tener k6 instalado globalmente)
    ```bash
    k6 run scripts/load_test.js
    ```
* **Rendimiento (DevTools):**
    ```bash
    flutter run --profile
    # Luego, abre DevTools desde la URL en la consola o manualmente.
    ```

---

## 🔗 Recursos Adicionales

* [Documentación oficial de Flutter Testing](https://docs.flutter.dev/testing)
* [Paquete `integration_test`](https://pub.dev/packages/integration_test)
* [Paquete `golden_toolkit`](https://pub.dev/packages/golden_toolkit)
* [DevTools Performance](https://docs.flutter.dev/tools/devtools/performance)
* [k6 - Herramienta de Carga](https://k6.io/open-source/)

---

**Autor:** [Tu Nombre/Alias]
**Fecha:** [Fecha de Finalización]
