# Proyecto Chat (Backend + Cliente)

Este repositorio contiene la parte backend (Flask + SocketIO) y el cliente (React). He consolidado el repositorio eliminando un `.git` interno dentro de `cliente` para mantener un único repo en la raíz.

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

## Cambios realizados

1. Eliminé la carpeta interna `.git` dentro de `cliente/` para consolidar un solo repositorio en la raíz.
2. Añadí pruebas unitarias al backend (`backend/tests/test_app.py`).
3. Añadí pruebas unitarias al cliente (`cliente/src/__tests__/HomePage.test.js` y `cliente/src/__tests__/ChatRoom.test.js`).
4. Añadí `backend/requirements.txt` con dependencias básicas.
5. Añadí este `README.md` con instrucciones de instalación y uso.

## Requisitos

- Python 3.8+
- Node.js 16+ y npm

## Instalación y ejecución

A continuación se indican los pasos para poner en marcha el backend y el cliente localmente.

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

Notas:
- El `app.py` intenta conectarse a MongoDB Atlas (URI definido en el archivo). Si no hay conexión a la base de datos, muchas rutas devolverán 500. Para pruebas locales offline, el servidor se seguirá ejecutando pero con `client = None`.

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

Desde la raíz del proyecto (o dentro de `backend/`) ejecutar:

```bash
# desde la raíz
pytest -q backend/tests

# o desde backend/
# pytest -q
```

Las pruebas usan la app Flask en modo test client y no requieren una base de datos activa para los tests incluidos.

### Cliente

Desde `cliente/` ejecutar:

```bash
cd cliente
npm test
```

Se ejecutarán las pruebas de Jest/React Testing Library agregadas en `src/__tests__`.

## Notas y siguientes pasos sugeridos

- Las pruebas añadidas son básicas y pensadas para cubrir comportamiento mínimo sin depender de la base de datos ni de servicios externos.
- Si quieres tests más completos para el backend (endpoints con DB), recomiendo usar `mongomock` o fixtures que simulen `salas_collection` y `admin_collection` para evitar tocar la base de datos real.
- En el cliente, se pueden añadir más tests que simulen eventos de socket (mockear `socket.on`/`socket.emit`) y tests de integración con MSW si necesitas simular peticiones HTTP.
- Si prefieres que yo cree una configuración de `tox`, `Makefile`, o workflows de GitHub Actions para ejecutar pruebas automáticamente en CI, puedo añadirlo.

## Estado de la tarea (resumen)

- Eliminar git en `cliente`: Hecho
- Pruebas backend: Hecho (archivo: `backend/tests/test_app.py`)
- Pruebas cliente: Hecho (archivos: `cliente/src/__tests__/HomePage.test.js`, `cliente/src/__tests__/ChatRoom.test.js`)
- `requirements.txt` backend: Hecho (`backend/requirements.txt`)
- `README.md`: Hecho (este archivo)

---

Si quieres, puedo:
- Ejecutar las pruebas aquí y reportar la salida.
- Añadir más tests o simular la base de datos con `mongomock` para pruebas de endpoints.
- Añadir un script en la raíz para arrancar backend y cliente simultáneamente (ej. `concurrently`) o un `Makefile`.

Dime qué prefieres que haga a continuación. ¡Sigo con lo que indiques! 
