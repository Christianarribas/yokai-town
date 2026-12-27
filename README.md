# 🏮 Yokai Town

Un pueblo donde viven mis agentes personales. Proyecto en HTML, CSS y JavaScript vainilla, sin frameworks.

**Verlo en vivo:** https://christianarribas.github.io/yokai-town/

## Qué es

Cada vecino cuida un tema de mi vida diaria y hace su rutina según la **hora real** del dispositivo: trabaja por la mañana, se pasa por la izakaya al acabar y duerme de noche. El pueblo también usa el **clima real de Bizkaia** (Open-Meteo), cambia con las estaciones y celebra festivales yokai y el mercadillo del sábado.

Soy el alcalde: toco un vecino para ver su ficha, y Tanuki, mi segundo al mando, me trae los avisos al buzón 📬.

## Los vecinos

| Vecino | Papel | Edificio |
|---|---|---|
| 👹 Oni | Agente de Ejercicio | Gimnasio |
| 🦊 Kitsune | Agente de Gastos | Banco |
| 🐱 Yuki | Agente de Recordatorios | Mensajería |
| 👺 Tengu | Agente de Trabajo | Agencia de empleo |
| 🐢 Kappa | Agente de Comidas | Restaurante |
| 🍃 Tanuki | Segundo al mando, reparte los avisos | Ayuntamiento |

## Cómo funciona

- `index.html` — la estructura: cabecera, mapa, ficha y buzón.
- `style.css` — los estilos del pueblo.
- `app.js` — toda la lógica: rutinas, reloj, clima, charlas, mercadillo, festivales, estaciones y misiones. Los nombres y comentarios están en castellano.
- `dibujos/` — los dibujos del pueblo en WebP.
- La memoria (buzón leído, misiones) se guarda en el navegador del dispositivo, no se comparte entre dispositivos.

Solo hay que abrir `index.html` o servir la carpeta con cualquier servidor estático. El botón ⏩ hace correr el reloj para ver el día entero rápido.

## Avisos y gastos reales

Dos archivos JSON alimentan el pueblo con datos de verdad. Si faltan o están rotos, el pueblo sigue funcionando sin que se note.

### `avisos.json`

Tanuki entrega cada aviso en el buzón. El `id` debe ser único y no repetirse nunca; los ya recibidos se ignoran.

```json
{
  "avisos": [
    {
      "id": "cita-osakidetza-2026-11-20",
      "agente": "yuki",
      "texto": "Mañana tienes cita en Osakidetza a las 10:30.",
      "fecha": "2026-11-19T18:00:00+01:00",
      "tipo": "mision"
    }
  ]
}
```

- `agente`: `oni`, `kitsune`, `yuki`, `tengu` o `kappa`.
- `fecha` es opcional; si falta, se usa la de llegada.
- `tipo: "mision"` es opcional: llega como reto y se marca cumplida desde el buzón.

### `gastos.json`

Kitsune confirma por el buzón los gastos de hoy y de ayer, y cada lunes entrega el resumen de la semana pasada.

```json
{
  "gastos": [
    { "id": "cafe-2026-11-20-1", "concepto": "café", "cantidad": 1.80, "fecha": "2026-11-20" }
  ]
}
```

Cada vecino es además un agente real con tareas de mi vida diaria: el reparto y las reglas están en [AGENTES.md](AGENTES.md).
