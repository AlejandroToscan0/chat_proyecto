# Proyecto Chat (Backend + Cliente)

Este repositorio contiene la parte backend (Flask + SocketIO) y el cliente (React).

## Estructura principal

- `backend/` — Servidor en Flask con Socket.IO
  - `app.py` — Servidor principal
  - `uploads/` — Archivos subidos por usuarios
  - `tests/` — Pruebas unitarias (pytest)
  - `requirements.txt` — Dependencias para el backend

- `cliente/` — Aplicación React
  - `src/` — Código fuente React
  - `src/__tests__/` — Pruebas unitarias (Jest + React Testing Library)
  - `package.json` — scripts y dependencias

## Requisitos

- Python 3.8+
- Node.js 16+ y npm

## Instalación y ejecución
### Backend (Flask)

1. Crear y activar un entorno virtual (recomendado):

```bash
python3 -m venv .venv
source .venv/bin/activate
```

2. Instalar dependencias:

```bash
pip install -r backend/requirements.txt
```

3. Ejecutar el servidor:

```bash
python backend/app.py
```

El servidor arranca por defecto en `http://localhost:5001` según la configuración del archivo.

### Cliente (React)

1. Instalar dependencias:

```bash
cd cliente
npm install
```

2. Ejecutar la app en modo desarrollo:

```bash
npm start
```

La app de React arranca normalmente en `http://localhost:3000`.

## Ejecutar pruebas

### Backend

```bash

pytest -q
```

### Cliente

Desde `cliente/` ejecutar:

```bash
cd cliente
npm test
```

Se ejecutarán las pruebas de Jest/React Testing Library agregadas en `src/__tests__`.

---
