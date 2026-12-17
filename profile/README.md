<p align="center">
  <img src="./banner.jpg" alt="Dakinis Systems — software conectado para negocios y comunidades" width="100%">
</p>

<div align="center">

# Dakinis Systems

### Software conectado para negocios y comunidades.

Gestiona operaciones, organiza comunidades y automatiza tareas desde productos que comparten una plataforma común.

[![Organization](https://img.shields.io/badge/GitHub-dakinissystems-181717?logo=github)](https://github.com/dakinissystems)
![Status](https://img.shields.io/badge/Estado-Piloto-yellow)
![Site](https://img.shields.io/badge/Web-dakinissystems.com-0A7A5A)

**Sitio:** [dakinissystems.com](https://dakinissystems.com) · **Estado real:** [docs/STATUS](https://github.com/dakinissystems/dakinis-systems/blob/main/docs/STATUS.md)

</div>

---

## Qué resolvemos

Dakinis Systems conecta herramientas para gestionar negocios, organizar comunidades y automatizar tareas desde un ecosistema común.

| Capa | Para quién | Qué incluye |
|------|------------|-------------|
| **Negocios** | Operaciones y finanzas | [Dakinis One](https://core.dakinissystems.com) · [LifeFlow](https://finance.dakinissystems.com) |
| **Creadores** | Streamers y publicación | [StreamAutomator](https://streamautomator.com) |
| **Comunidades** | Grupos y organizaciones | [AkoeNet](https://akoenet.dakinissystems.com) |
| **Plataforma** | Capacidades compartidas | Auth · Billing · AI · Search · Notifications · Knowledge · DES |

**Hub** no es un producto de negocio más: es la experiencia común (identidad, acceso y navegación) hacia el ecosistema — [hub.dakinissystems.com](https://hub.dakinissystems.com).

---

## Productos

| Producto | Qué es | Madurez | Abrir |
|----------|--------|---------|-------|
| **Dakinis One** (código: `dakinis-core`) | Gestión del negocio y operaciones | 🟡 Piloto | [core.dakinissystems.com](https://core.dakinissystems.com) |
| **LifeFlow** | Finanzas y proyección de flujo de caja | 🟡 Beta / MVP | [finance.dakinissystems.com](https://finance.dakinissystems.com) |
| **Hub** | Entrada al ecosistema — «mi día», identidad, navegación | 🟡 En uso / capacidades diferidas | [hub.dakinissystems.com](https://hub.dakinissystems.com) |
| **StreamAutomator** | Automatización y programación de contenido | 🟡 Beta | [streamautomator.com](https://streamautomator.com) |
| **AkoeNet** | Comunidades: chat, voz, DMs | 🟡 Beta | [akoenet.dakinissystems.com](https://akoenet.dakinissystems.com) |

Madurez canónica: [STATUS.md](https://github.com/dakinissystems/dakinis-systems/blob/main/docs/STATUS.md) (producción · beta · MVP · roadmap · diferido).  
Hoy: piloto gratuito en curso; **Billing Live comercial diferido** — no interpretar URLs públicas como disponibilidad comercial completa.

---

## Qué hace diferente a Dakinis

1. **Identidad común** cuando corresponde (Auth / Hub).
2. **Experiencia conectada** entre productos, no apps aisladas con la misma marca.
3. **Capacidades compartidas** (búsqueda, notificaciones, knowledge, DES) sin duplicar sistemas.
4. **Productos modulares** que pueden evolucionar por separado.

Facturación: varios productos pueden usar Billing de plataforma; StreamAutomator mantiene también un circuito Stripe propio. No afirmar un único cobro centralizado para todo el ecosistema.

---

## Arquitectura (vista corta)

```text
Foundation · Infrastructure · Platform · Products
```

Detalle técnico (Gateway, JWT, Redis, Supabase, DES):  
[SYSTEMS.md](https://github.com/dakinissystems/dakinis-systems/blob/main/docs/SYSTEMS.md) · [ARCHITECTURE.md](https://github.com/dakinissystems/dakinis-systems/blob/main/docs/ARCHITECTURE.md)

---

## Repositorios clave

| Repo | Rol | Visibilidad |
|------|-----|-------------|
| [`dakinis-systems`](https://github.com/dakinissystems/dakinis-systems) | Orquestación: gateway, contratos, Docker, docs | Público |
| [`dakinis-core`](https://github.com/dakinissystems/dakinis-core) | Dakinis One (web + API) | Público |
| [`dakinis-streamautomator`](https://github.com/dakinissystems/dakinis-streamautomator) | StreamAutomator | Público |
| [`akoenet-client`](https://github.com/dakinissystems/akoenet-client) / [`akoenet-backend`](https://github.com/dakinissystems/akoenet-backend) | AkoeNet | Mixto |
| [`dakinis-hub`](https://github.com/dakinissystems/dakinis-hub) | Hub | Privado / org |
| [`dakinis-auth`](https://github.com/dakinissystems/dakinis-auth) | Identidad | Privado / org |
| Platform APIs | Billing, Search, Notifications, Internal, Knowledge, AI | Privado / org |

Cómo colaborar con la infra: README de [`dakinis-systems`](https://github.com/dakinissystems/dakinis-systems) (clon público vs workspace completo).

---

## Explorar

- Web: [dakinissystems.com](https://dakinissystems.com)
- Organización: [github.com/dakinissystems](https://github.com/dakinissystems)
- Arquitectura: [SYSTEMS.md](https://github.com/dakinissystems/dakinis-systems/blob/main/docs/SYSTEMS.md)
- Estado: [STATUS.md](https://github.com/dakinissystems/dakinis-systems/blob/main/docs/STATUS.md)

<div align="center">

**Hecho por Dakinis Systems**

</div>
