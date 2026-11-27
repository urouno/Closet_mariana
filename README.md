# Clóset de Mariana · Otoño cálido

Aplicación web (PWA) de estilista de color y combinaciones de outfits personalizada para la paleta **Otoño cálido** (contraste medio, subtono cálido/dorado, metal oro y oro rosa).

- **App en GitHub Pages:** https://urouno.github.io/Closet_mariana/
- **Hoja de cálculo:** `PER_App_Closet_Mariana` (Google Sheets)
- **Backend Apps Script:** [`apps-script/Code.gs`](apps-script/Code.gs)

## Configuración única de Google Apps Script

1. Abre la hoja **PER_App_Closet_Mariana** en Google Sheets.
2. Ve a **Extensiones → Apps Script**.
3. Borra el código inicial de `Código.gs`, pega el contenido de [`apps-script/Code.gs`](apps-script/Code.gs) y guarda (`Ctrl+S` / `Cmd+S`).
4. Haz clic en **Implementar → Nueva implementación**:
   - **Tipo:** Aplicación web
   - **Ejecutar como:** Yo
   - **Quién tiene acceso:** Cualquier usuario
5. Autoriza los permisos y copia la URL que termina en **`/exec`**.
6. Abre https://urouno.github.io/Closet_mariana/, pega la URL y pulsa **Conectar**.
