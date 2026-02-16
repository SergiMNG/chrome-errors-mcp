# Chrome Errors MCP

Servidor MCP que lee la consola de Chrome y ayuda a corregir errores de código.

## Requisitos

- Node.js >= 18.0.0

## Instalación

```bash
npm install
```

## Compilación

```bash
npm run build
```

El código compilado se generará en la carpeta `dist/`.

### Modo desarrollo

Para compilar automáticamente cada vez que guardes cambios:

```bash
npm run watch
```

## Inspector MCP

```bash
npm run inspector
```

## Arrancar Chrome en modo debug

Para que el servidor MCP pueda conectarse a Chrome, necesitas iniciar el navegador con el protocolo de depuración remota habilitado.

### macOS

```bash
/Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome --remote-debugging-port=9222
```

### Linux

```bash
google-chrome --remote-debugging-port=9222
```

O si usas Chromium:

```bash
chromium --remote-debugging-port=9222
```

### Windows

```cmd
"C:\Program Files\Google\Chrome\Application\chrome.exe" --remote-debugging-port=9222
```

O si está en Program Files (x86):

```cmd
"C:\Program Files (x86)\Google\Chrome\Application\chrome.exe" --remote-debugging-port=9222
```

> **Nota:** Asegúrate de cerrar todas las instancias de Chrome antes de ejecutar estos comandos. Chrome debe iniciarse completamente en modo debug.
