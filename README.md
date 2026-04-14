# CYBERDECK_Notepad

App PWA estilo hacker — Notas, Links, Capturas, Scanboard y Pomodoro.

## Estructura de archivos

```
cyberdeck-final/
├── index.html       — App principal
├── manifest.json    — Config PWA
├── sw.js            — Service Worker (offline)
├── icons/
│   ├── icon-192.png
│   └── icon-512.png
└── README.md
```

## Subir a GitHub Pages

1. Crear repo nuevo en GitHub (público)
2. Subir todos los archivos via "Upload files"
3. Settings → Pages → Branch: main / folder: root → Save
4. Esperar 1-2 min y abrir: `https://TU-USUARIO.github.io/NOMBRE-REPO`
5. En Chrome: ícono ⊕ en la barra → Instalar

## Funciones

| Sección | Descripción |
|---------|-------------|
| NOTE | Notas de texto, links y capturas |
| SCANBOARD | Kanban TO DO / IN PROGRESS / DONE |
| POMODORO | Timer personalizable con historial |

Datos guardados en `localStorage` — 100% local, sin servidores.
