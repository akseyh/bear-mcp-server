

# Servidor MCP de Bear

[![MseeP.ai Security Assessment Badge](https://mseep.net/pr/akseyh-bear-mcp-server-badge.png)](https://mseep.ai/app/akseyh-bear-mcp-server)

[![Verified on MseeP](https://mseep.ai/badge.svg)](https://mseep.ai/app/4ba4aa63-76ae-41d7-9d41-851d9acf7013)

Este proyecto es un servidor del Protocolo de Contexto de Modelo (MCP) que proporciona acceso a [Bear Notes](https://bear.app).

Bear almacena las notas en una base de datos SQLite. Este servidor MCP ejecuta algunos comandos SQL para acceder a estas notas.
https://bear.app/faq/where-are-bears-notes-located

![Ejemplo de búsqueda de nota de carrera](./assets/career-note-search-example.png)

## Características

- Leer notas
- Buscar notas por texto
- Listar todas las etiquetas

## Instalación

```bash
# Clonar el proyecto
git clone https://github.com/akseyh/bear-mcp-server

# Cambiar de directorio
cd bear-mcp-server

# Instalar dependencias
npm install

# Compilar el proyecto
npm run build
```

## Configuración de Claude Desktop

Actualiza tu archivo claude_desktop_config.json

### Docker
```json
{
    "mcpServers": {
        "bear": {
            "command": "docker",
            "args": [
                "run",
                "-v",
                "/Users/[YOUR_USER_NAME]/Library/Group Containers/9K33E3U3T4.net.shinyfrog.bear/Application Data:/app/db",
                "-i",
                "akseyh/bear-mcp-server"
            ]
        }
    }
}
```

### NPM
```json
{
  "mcpServers": {
    "bear": {
      "command": "npx",
      "args": [
          "bear-mcp-server"
      ]
    }
  }
}
```

Cuando se inicia el servidor, se ponen a disposición las siguientes herramientas MCP:

- `get_notes`: Recupera todas las notas
- `get_tags`: Lista todas las etiquetas
- `get_notes_like`: Busca notas que contengan texto específico

## Requisitos

- Node.js
- Aplicación Bear (macOS)
- Acceso a la base de datos de Bear

## Licencia

ISC
