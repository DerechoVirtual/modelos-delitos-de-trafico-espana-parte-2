# Alcoholemia, conducción sin carné y juicio rápido (parte 2 de 2) · España

> Plugin `modelos-delitos-de-trafico-espana-parte-2` · **20 formularios** · parte 2 de 2 · requiere Jurisprudenciator

## Para qué sirve

Seguridad vial: 20 formularios revisados el 17-11-2026, cada uno convertido en una skill que lo rellena paso a paso (alcoholemia, negativa a las pruebas, conducción sin permiso, temeraria, velocidad, abandono del lugar del accidente, juicio rápido). Parte 2 de 2: querellas y denuncias, escritos de acusación, escritos de defensa, solicitudes y escritos de trámite. Requiere Jurisprudenciator conectado: sin él las skills no redactan ni verifican nada.

Cada formulario es una skill: Claude lo rellena contigo paso a paso y te entrega el escrito en Word, con las normas comprobadas en el BOE a través de Jurisprudenciator.

Esta parte trae:

- **Querellas y denuncias** (5)
- **Escritos de acusación** (7)
- **Escritos de defensa** (6)
- **Solicitudes y escritos de trámite** (2)

## Las 2 partes de este plugin

«Alcoholemia, conducción sin carné y juicio rápido · España» se ha dividido en 2 plugins para que cada uno cumpla el tamaño máximo del directorio de Claude. Instala la parte que necesites o todas:

- Parte 1: [`modelos-delitos-de-trafico-espana`](https://github.com/DerechoVirtual/modelos-juridicos-penal-espana/tree/main/plugins/modelos-delitos-de-trafico-espana) · Conformidad, Recursos e impugnaciones
- **Parte 2: [`modelos-delitos-de-trafico-espana-parte-2`](https://github.com/DerechoVirtual/modelos-delitos-de-trafico-espana-parte-2)** · Querellas y denuncias, Escritos de acusación, Escritos de defensa, Solicitudes y escritos de trámite

## Jurisprudenciator es imprescindible

El plugin trae el conector Jurisprudenciator y cada skill trabaja siempre con él. Antes de redactar, Claude comprueba que responde; si no está conectado, se para y no redacta nada. Todos los datos jurídicos del escrito (artículos vigentes, sentencias con su ECLI, datos registrales) salen de Jurisprudenciator, nunca de memoria. Para conectarlo: https://jurisprudenciator.lexiaipro.org/instalacion (en Claude Code, con `/mcp`).

## Cómo se usa

1. Pide el escrito con tus palabras; Claude elige el formulario.
2. Si no lo encuentra, usa el índice: `/modelos-delitos-de-trafico-espana-parte-2:indice`.
3. Dale los datos del caso y resuelve las opciones que te plantee. Recibirás el borrador en Word y, en el chat, lo pendiente, las normas comprobadas y el plazo.

El resultado es un borrador para que lo revise un profesional antes de presentarlo.

## Instalación

En Claude Code:

```
/plugin marketplace add DerechoVirtual/modelos-delitos-de-trafico-espana-parte-2
/plugin install modelos-delitos-de-trafico-espana-parte-2@modelos-delitos-de-trafico-espana-parte-2
```

En Claude (web, escritorio o Cowork): **Personalizar → Plugins → Añadir marketplace** con `https://github.com/DerechoVirtual/modelos-delitos-de-trafico-espana-parte-2`.

## Formularios

La lista completa de esta parte, con el número y el nombre de cada skill, está en el índice (`skills/indice/SKILL.md`), que también puedes invocar con `/modelos-delitos-de-trafico-espana-parte-2:indice`.

## Privacidad y licencia

Ver `PRIVACY.md` y `LICENSE`.
