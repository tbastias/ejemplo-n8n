# Ejemplo n8n local

## Instalación

1. Ejecutar comandos para crear volumenes

```
docker volume create n8n_data
docker run -it --rm --name n8n -p 5678:5678 -v n8n_data:/home/node/.n8n docker.n8n.io/n8nio/n8n
```

**Alternativa recomendada:** Levantar archivo `docker-compose.yml`

```
services:

  n8n:
    image: docker.n8n.io/n8nio/n8n
    ports:
      - "5678:5678"
    volumes:
      - n8n_data:/home/node/.n8n
    depends_on:
      - ollama

  ollama:
    image: ollama/ollama
    ports:
      - "11434:11434"
    volumes:
      - ollama_models:/root/.ollama
    environment:
      - OLLAMA_HOST=0.0.0.0:11434

volumes:
  n8n_data:
  ollama_models:
```

2. Ver desplegado n8n

Dirigirse a `http://localhost:5678` y ver la aplicación de n8n lista para usar.

3. Buscar LLM adecuado

Entre las opciones que mejor se adaptan al uso de Ollama local y funciones de n8n, los modelos recomendados son **qwen** y **granite**.

Dirigirse a `https://ollama.com/search` y buscar algún modelo para poder utilizar. Importante enfocarse en el uso de modelos que tengan la característica **"tools"**, ya que el uso que le daremos es a través de un agente de IA.

4. Instalar modelo en Ollama

Ejecutar el comando `docker exec -it n8n-example-ollama-1 ollama list` para ver los modelos listados.

Para descargar un modelo en específico ejecutar `docker exec -it n8n-example-ollama-1 ollama pull MODEL_ID` reemplazad `MODEL_ID` por un valor real por ejemplo `qwen3:8b`.

---

## Ejecución y uso (ejemplo básico para testing)

1. Dirigirse a `http://localhost:5678/workflow/new` y agregar un **Chat Trigger** con configuraciones por defecto.

2. Anexar al componente de chat un **AI Agent** con un contexto en "System Message" a gusto para realizar pruebas.

3. A este agente le asociamos un atributo "Memory" de tipo **Simple Memory** para que tenga contexto de lo que estamos hablando, y seteamos una longitud de contexto de 10.

4. Al mismo agente le asignamos el modelo de chat **Ollama Chat Model**

5. Configurar Ollama para setear como Base URL el valor de `http://ollama:11434` y seleccionar el modelo que querramos. (En este caso `qwen3:8b`)

6. Añadir un componente de tipo **Http Request** al modelo y configurar para utilizar la API de YouTube.
_Para conseguir o generar la api key dirigirse a https://console.cloud.google.com_

7. Para este ejemplo configurar prompt del LLM para que busque información sobre un canal de YouTube en específico.

8. Para realizar una prueba deberíamos compartir el ID del canal de YouTube del cual necesitemos información y el LLM debería responder con los datos principales.

---

### Fuente:
https://www.youtube.com/watch?v=wd4voMPEOGg
