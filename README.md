# 🤖 Agente de IA para un blog de robótica

Agente de IA que usa un **modelo de lenguaje local (Ollama)** para redactar artículos de un blog de robótica y guardarlos como **borradores** a través de la API REST del blog. Hay dos versiones: un agente que llama directamente a las herramientas y otro que las usa mediante un **servidor MCP (Model Context Protocol)**.

> 🇬🇧 *AI agent that uses a local LLM (Ollama) to write robotics blog posts and save them as drafts through the blog's REST API, either by calling Python tools directly or through an MCP server.*

Trabaja junto al proyecto [**blog**](https://github.com/elenahermososilva-cyber/blog) (Django + Django REST Framework), que expone la API de artículos.

## ✨ Qué hace

1. Consulta los artículos ya publicados para no repetir temas.
2. Redacta un artículo nuevo a partir de la idea que le das.
3. Lo guarda en el blog **como borrador**, nunca publicado.

## 🛡️ Límites de seguridad del agente

- Solo puede usar dos herramientas: `listar_articulos` y `crear_borrador`. Cualquier otra se rechaza.
- Antes de crear un borrador tiene que consultar los artículos publicados.
- Puede crear **como máximo un borrador** por ejecución, y no puede publicar ni borrar.
- Se detiene tras **6 ciclos** de razonamiento como máximo.
- Las instrucciones del sistema le prohíben inventar hechos, citas o enlaces.
- En la versión MCP, la salida del modelo se valida con un esquema **Pydantic** (título y cuerpo) y se comprueba que Django confirma el estado `borrador`.

## 🗂️ Estructura

| Archivo | Para qué sirve |
|---|---|
| `herramientas.py` | Funciones que llaman a la API del blog: listar artículos y crear un borrador (con token) |
| `agente.py` | Agente con *tool calling* directo de Ollama y las reglas de seguridad |
| `servidor_mcp.py` | Servidor MCP (HTTP en `127.0.0.1:8001`) que expone las dos herramientas |
| `agente_con_mcp.py` | Agente que usa el servidor MCP y genera salida estructurada en JSON |
| `prueba_herramientas.py`, `prueba_mcp.py` | Scripts para probar las herramientas y el servidor MCP |

## 🧰 Tecnologías

Python 3.14 · [Ollama](https://ollama.com) (modelo por defecto `qwen3.5:4b`) · MCP (`mcp[cli]`) · Pydantic · Requests · [uv](https://docs.astral.sh/uv/)

## ▶️ Cómo ejecutarlo

**Requisitos:** el proyecto [blog](https://github.com/elenahermososilva-cyber/blog) en marcha (por defecto en `http://127.0.0.1:8000`), Ollama instalado con el modelo descargado y `uv`.

```bash
# 1. Instalar dependencias
uv sync

# 2. Configurar las variables (copia la plantilla y pon tu token de la API del blog)
cp .env.example .env

# 3a. Agente con herramientas directas
uv run --env-file .env agente.py

# 3b. Agente con MCP: primero el servidor, luego el agente (en otra terminal)
uv run --env-file .env servidor_mcp.py
uv run agente_con_mcp.py
```

### Variables de entorno

| Variable | Por defecto | Descripción |
|---|---|---|
| `BLOG_API_TOKEN` | — (obligatoria) | Token de la API del blog para crear borradores |
| `BLOG_API_URL` | `http://127.0.0.1:8000/api/articulos/` | Endpoint de artículos |
| `OLLAMA_MODEL` | `qwen3.5:4b` | Modelo de Ollama que se usa |

## 👩‍💻 Autora

**Elena Hermoso Silva**: [LinkedIn](https://www.linkedin.com/in/elena-hermoso-silva-252bab366/) · [GitHub](https://github.com/elenahermososilva-cyber)

Proyecto realizado en el Máster de FP en Inteligencia Artificial y Big Data (CPIFP Alan Turing, Málaga).
