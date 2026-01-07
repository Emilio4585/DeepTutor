# Guía de Extensión para DeepTutor

Esta guía está diseñada para ayudarte a personalizar tu fork de DeepTutor con funcionalidades avanzadas como música de fondo, agentes persistentes, automatización con n8n y un flujo de trabajo de Git seguro para mantener tu proyecto actualizado.

## 1. Música Vikinga (Frontend)

Para añadir música de fondo que persista mientras navegas por la aplicación, debemos modificar el layout principal de la aplicación web.

### Paso 1.1: Crear el Componente de Música

Crea un nuevo archivo en `web/components/custom/MusicPlayer.tsx`. Si la carpeta `custom` no existe, créala. Esto ayuda a separar tu código del original.

```tsx
// web/components/custom/MusicPlayer.tsx
'use client';

import React, { useState, useRef } from 'react';

const TRACKS = [
  { title: "Viking War Chant", url: "/music/viking1.mp3" },
  { title: "Nordic Ambience", url: "/music/viking2.mp3" },
  // Añade tus archivos mp3 en la carpeta web/public/music/
];

export default function MusicPlayer() {
  const [isPlaying, setIsPlaying] = useState(false);
  const [currentTrack, setCurrentTrack] = useState(0);
  const audioRef = useRef<HTMLAudioElement>(null);

  const togglePlay = () => {
    if (audioRef.current) {
      if (isPlaying) {
        audioRef.current.pause();
      } else {
        audioRef.current.play();
      }
      setIsPlaying(!isPlaying);
    }
  };

  return (
    <div className="fixed bottom-4 right-4 bg-slate-800 text-white p-4 rounded-lg shadow-xl z-50 w-64 border border-slate-600">
      <div className="flex items-center justify-between mb-2">
        <h3 className="font-bold text-sm">Viking Radio 🪓</h3>
        <button
          onClick={togglePlay}
          className="bg-amber-600 hover:bg-amber-700 rounded-full p-2 transition-colors"
        >
          {isPlaying ? '⏸️' : '▶️'}
        </button>
      </div>
      <p className="text-xs text-gray-300 truncate">{TRACKS[currentTrack].title}</p>
      <audio
        ref={audioRef}
        src={TRACKS[currentTrack].url}
        onEnded={() => setCurrentTrack((prev) => (prev + 1) % TRACKS.length)}
      />
    </div>
  );
}
```

### Paso 1.2: Integrar en el Layout

Edita `web/app/layout.tsx` para incluir tu componente. Al estar en el layout raíz, la música no se cortará al cambiar de página.

```tsx
// web/app/layout.tsx
// ... imports existentes
import MusicPlayer from "@/components/custom/MusicPlayer"; // Importa tu componente

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en" suppressHydrationWarning>
      {/* ... */}
      <body className={font.className}>
        <GlobalProvider>
          <div className="flex h-screen ...">
            <Sidebar />
            <main className="flex-1 overflow-y-auto ...">
              <div className="w-full p-8">{children}</div>
            </main>
            {/* Añade el reproductor aquí */}
            <MusicPlayer />
          </div>
        </GlobalProvider>
      </body>
    </html>
  );
}
```

## 2. Agentes Persistentes (Backend)

Para tener agentes que "siempre estén vivos" y consulten APIs en segundo plano, usaremos tareas asíncronas de Python (`asyncio`) que se inician al arrancar el servidor backend.

### Paso 2.1: Crear el Servicio de Monitoreo

Crea un archivo `src/custom/services/monitor_agent.py`.

```python
# src/custom/services/monitor_agent.py
import asyncio
import httpx
from src.core.logging import get_logger

logger = get_logger("MonitorAgent")

async def monitor_external_apis():
    """Este bucle corre indefinidamente en segundo plano"""
    logger.info("🛡️ Agente Monitor Vikingo iniciado")

    while True:
        try:
            # Ejemplo: Consultar una API cada 60 segundos
            # async with httpx.AsyncClient() as client:
            #     response = await client.get("https://tu-api-externa.com/status")
            #     if response.json().get("alert"):
            #         logger.warning("¡Alerta detectada!")

            logger.info("Monitor check: Todo en orden")
            await asyncio.sleep(60) # Espera 1 minuto

        except asyncio.CancelledError:
            logger.info("Agente detenido")
            break
        except Exception as e:
            logger.error(f"Error en monitor: {e}")
            await asyncio.sleep(10) # Espera un poco si hay error
```

### Paso 2.2: Iniciar con el Servidor

Edita `src/api/main.py` para inyectar tu agente en el evento de inicio (`lifespan`).

```python
# src/api/main.py
# ... imports existentes
from src.custom.services.monitor_agent import monitor_external_apis # Importa tu servicio

@asynccontextmanager
async def lifespan(app: FastAPI):
    # Execute on startup
    logger.info("Application startup")

    # Inicia tu agente en segundo plano
    monitor_task = asyncio.create_task(monitor_external_apis())

    yield

    # Execute on shutdown
    monitor_task.cancel() # Limpieza al cerrar
    try:
        await monitor_task
    except asyncio.CancelledError:
        pass
    logger.info("Application shutdown")
```

## 3. Automatización con n8n (Webhooks)

Para enviar notificaciones a Telegram cuando termine una investigación, insertaremos un "hook" en el router de investigación.

### Paso 3.1: Utilidad de Webhook

Crea `src/custom/utils/webhook.py`.

```python
# src/custom/utils/webhook.py
import httpx
from src.core.logging import get_logger

logger = get_logger("Webhook")

async def send_to_n8n(data: dict, webhook_url: str):
    """Envía datos a n8n de forma asíncrona y segura"""
    try:
        async with httpx.AsyncClient() as client:
            await client.post(webhook_url, json=data, timeout=5.0)
            logger.info(f"Datos enviados a n8n: {webhook_url}")
    except Exception as e:
        logger.error(f"Fallo al enviar a n8n: {e}")
```

### Paso 3.2: Conectar al Router de Investigación

Edita `src/api/routers/research.py`. Busca la función `websocket_research_run` y ve al bloque `try/finally` donde se completa la investigación.

```python
# src/api/routers/research.py
# ...
from src.custom.utils.webhook import send_to_n8n # Importa tu utilidad

# ... dentro de websocket_research_run ...

            # Justo después de: result = await pipeline.run(topic)
            result = await pipeline.run(topic)

            # --- TU CÓDIGO PERSONALIZADO ---
            # Envía el reporte a tu webhook de n8n (que luego envía a Telegram)
            await send_to_n8n(
                {
                    "topic": topic,
                    "research_id": result["research_id"],
                    "summary": "Investigación completada con éxito.",
                    # "report_content": ... (puedes leer el archivo si quieres enviar todo el texto)
                },
                webhook_url="https://tu-n8n.com/webhook/research-completed"
            )
            # -------------------------------

            # ... resto del código original (with open(...) as f: ...)
```

## 4. Estrategia Git: Fork & Upstream

Para mantener tu proyecto actualizado sin perder tus cambios (música, agentes, n8n), sigue esta estructura.

### Estructura de Archivos Recomendada
Intenta no modificar archivos existentes si puedes evitarlo. Usa carpetas `custom/`:
- `src/custom/` (Backend)
- `web/components/custom/` (Frontend)

Cuando *tengas* que modificar archivos centrales (`main.py`, `layout.tsx`), mantén tus cambios bloques claramente comentados.

### Flujo de Trabajo en Terminal

1.  **Configurar Upstream (Solo una vez):**
    Añade el repositorio original como una fuente remota llamada `upstream`.
    ```bash
    git remote add upstream https://github.com/HKUDS/DeepTutor.git
    ```

2.  **Actualizar tu Código:**
    Cuando salgan actualizaciones oficiales, tráelas a tu rama.
    ```bash
    # 1. Trae los cambios del original
    git fetch upstream

    # 2. Asegúrate de estar en tu rama principal
    git checkout main

    # 3. Fusiona los cambios (pueden ocurrir conflictos aquí)
    git merge upstream/main
    ```

3.  **Resolver Conflictos:**
    Si modificaste `main.py` y el original también cambió, Git te avisará.
    - Abre el archivo en conflicto.
    - Busca `<<<<<<< HEAD` (tus cambios) y `>>>>>>> upstream/main` (cambios nuevos).
    - Edita manualmente para conservar AMBOS cambios (tu agente + las mejoras del sistema).
    - `git add src/api/main.py`
    - `git commit -m "Merge upstream updates and fix conflicts"`

Siguiendo esta guía, tendrás un DeepTutor personalizado con ambiente vikingo, agentes autónomos y conectado a tu ecosistema de automatización, todo mientras te mantienes al día con las últimas mejoras del proyecto.
