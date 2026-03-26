# Agente Analítico Diario — Benchmark de Precios

Agente de automatización que conecta **Qlik Cloud** + **Claude AI** + **Gmail** para generar y enviar un reporte analítico descriptivo diario a las 9:00 AM.

## Deploy en Vercel

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/TU_USUARIO/agente-benchmark-precios)

## Uso

1. Abre la URL de Vercel en tu navegador
2. Ingresa tu API key de Anthropic (`sk-ant-api03-...`)
3. El agente ejecuta automáticamente a las **9:00 AM** cada día (con la pestaña abierta)
4. O usa el botón **▶ Ejecutar ahora** en cualquier momento

## Configuración

Cada usuario configura su propia API key de Anthropic en su primera visita. La key se guarda en el `localStorage` del navegador — nunca sale de tu equipo.

## Tecnologías

- [Anthropic Claude](https://anthropic.com) — Motor de IA y orquestación
- [Qlik Connect MCP](https://qlik.com) — Datos del dashboard
- [Gmail MCP](https://gmail.mcp.claude.com) — Envío de reportes
