# ZYX — AIOps Infrastructure Auditor (Sprint 1 Demo)

Prototipo en Python de un agente de auditoría e inventariado de infraestructuras basado en AIOps y RAG local. Extrae la telemetría en tiempo real de los contenedores de **Docker** en formato JSON y la envía junto a un *system prompt* especializado a un modelo local ejecutado en **Ollama** (`qwen3.8:27b`) para detectar estados, anomalías o recursos residuales y ofrecer recomendaciones técnicas.

## Stack actual
- **Lenguaje:** Python 3.14 (`docker`, `ollama`)
- **Infraestructura / Entorno:** Docker Desktop + WSL 2 + PyCharm
- **Modelo local (LLM):** `qwen3.8:27b` vía Ollama

## Uso rápido
1. Asegúrate de tener **Docker Desktop** y **Ollama** activos con el modelo `qwen3.8:27b` descargado.
2. Ejecuta `zyx_demo.py` para extraer el estado actual de los contenedores y obtener el diagnóstico de auditoría.

```
import json
import docker
import ollama

MODELO = "qwen3.8:27b"


def obtener_estado_docker():
  cliente = docker.from_env()
  contenedores = cliente.containers.list(all=True)

  inventario = []
  for c in contenedores:
    puertos = list(c.ports.keys()) if c.ports else []
    inventario.append({
        "nombre": c.name,
        "estado": c.status,
        "imagen": (
            c.image.tags[0] if c.image.tags else str(c.image.short_id)
        ),
        "puertos": puertos,
    })
  return inventario


def preguntar_a_zyx(pregunta, inventario):
  contexto_json = json.dumps(inventario, indent=2, ensure_ascii=False)

  prompt_sistema = (
      "Eres ZYX, un agente inteligente de auditoría e inventariado de"
      " infraestructuras. Responde siempre en español de forma clara y"
      " técnica basándote ÚNICAMENTE en el estado real de la infraestructura"
      " proporcionado. Si un dato no aparece en el JSON, dilo claramente sin"
      " inventarlo."
  )

  mensaje_usuario = (
      f"Estado actual de la infraestructura (Docker):\n{contexto_json}\n\n"
      f"Consulta del administrador: {pregunta}"
  )

  respuesta = ollama.chat(
      model=MODELO,
      messages=[
          {"role": "system", "content": prompt_sistema},
          {"role": "user", "content": mensaje_usuario},
      ],
  )
  return respuesta["message"]["content"]


if __name__ == "__main__":
  print("Extrayendo telemetría de Docker...")
  estado = obtener_estado_docker()
  print(json.dumps(estado, indent=2, ensure_ascii=False))

  pregunta = (
      ""
  )
  print(f"\nPregunta a ZYX: {pregunta}\n")
  respuesta_zyx = preguntar_a_zyx(pregunta, estado)
  print("=== Respuesta de ZYX ===")
  print(respuesta_zyx)
```
