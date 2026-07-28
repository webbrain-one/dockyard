# Dockyard ⚓

![CI](https://github.com/905timur/dockyard/actions/workflows/ci.yml/badge.svg?branch=main)
![Release](https://img.shields.io/github/v/release/905timur/dockyard)
![License](https://img.shields.io/github/license/905timur/dockyard)
![Rust](https://img.shields.io/badge/rust-1.75%2B-blue)

Dockyard es una **herramienta de gestión de Docker basada en terminal** creada específicamente para **servidores VPS con recursos limitados**.
Escrita en **Rust** con el rendimiento como prioridad absoluta, proporciona una gestión completa del ciclo de vida de contenedores e imágenes con monitoreo en tiempo real, todo con un consumo mínimo de recursos y una TUI agradable a la vista.

![Dockyard TUI](https://github.com/905timur/dockyard/blob/main/tui-screen.png)

---

## Ideal Para

- **Servidores de bajas especificaciones** (1–4 vCPU, 512 MB–8 GB RAM)
- **Entornos de producción** donde cada MB cuenta
- **Servidores de desarrollo** que ejecutan múltiples contenedores
- **Raspberry Pi** y otros sistemas basados en ARM

---

## Características

- Escrito en **Rust** con `async/await` — sin GIL, sin recolector de basura (garbage collection)
- **Gestión completa de imágenes** — descargar (pull), eliminar, inspeccionar y filtrar imágenes
- **Controles del ciclo de vida del contenedor** — iniciar, detener, reiniciar, pausar, despausar, eliminar
- **Acceso a shell interactiva** — ejecutar comandos (`exec`) en contenedores activos con soporte completo de TTY
- Obtención de estadísticas consciente del viewport — solo consulta los contenedores visibles en pantalla
- Solicitudes a la API de Docker escalonadas — evita picos de CPU en sistemas pequeños
- Renderizado de interfaz síncrono — cero sobrecarga asíncrona, actualizaciones de frame instantáneas
- Arquitectura orientada a eventos con una **interfaz sin bloqueos (lock-free)**
- **Wiki integrada** — accede a la documentación y resolución de problemas mediante `?`
- **Intervalos de sondeo configurables** — ajusta el rendimiento según tu entorno

---

## Instalación

### Requisitos Previos

- Rust **1.75+** ([Instalar Rust](https://rustup.rs/))
- Demonio de Docker ejecutándose
- Acceso al socket de Docker

---

### Opción 1: Instalar desde Release (Recomendado)

```bash
# Descargar la última versión (v0.3.1)
wget https://github.com/905timur/dockyard/releases/download/v0.3.1/dockyard-v0.3.1-x86_64.tar.gz

# Extraer e instalar
tar -xzf dockyard-v0.3.1-x86_64.tar.gz
sudo mv dockyard /usr/local/bin/

# Ejecutar
dockyard
```

### Opción 2: Instalar desde el Repositorio
```bash
# Clonar el repositorio
git clone https://github.com/905timur/dockyard.git
cd dockyard

# Compilar y ejecutar (modo release para mejor rendimiento)
cargo run --release
```
### Opción 3: Instalar con Cargo
```bash
cargo install --git https://github.com/905timur/dockyard.git --tag v0.3.1
dockyard
```

## Permisos de Docker

Asegúrate de que tu usuario pueda acceder al socket de Docker:
```bash
sudo usermod -aG docker $USER
# Cierra sesión y vuelve a entrar para que los cambios surtan efecto
```

## Inicio Rápido
```bash
# Ejecutar con configuración predeterminada (intervalo de estadísticas de 3 segundos)
dockyard

# Ajustar el intervalo de sondeo de estadísticas (1–10 segundos)
dockyard --stats-interval 5
```
## Uso

Consulta la página de la wiki del repositorio o el menú de ayuda dentro de la aplicación.
