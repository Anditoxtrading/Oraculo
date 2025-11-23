# 🔮 Oráculo - Bot Detector de Shocks de Trading

Bot de análisis de libros de órdenes que detecta niveles clave de soporte y resistencia (shocks) en tiempo real para trading de futuros de criptomonedas en Binance.

## 📋 Índice

- [¿Qué es Oráculo?](#qué-es-oráculo)
- [Características](#características)
- [Requisitos Previos](#requisitos-previos)
- [Instalación](#instalación)
- [Configuración](#configuración)
- [Cómo Ejecutar](#cómo-ejecutar)
- [Cómo Usar la Interfaz](#cómo-usar-la-interfaz)
- [Conceptos Clave](#conceptos-clave)
- [Solución de Problemas](#solución-de-problemas)

## 🎯 ¿Qué es Oráculo?

Oráculo es un bot de trading que analiza en tiempo real los libros de órdenes de Binance Futures para detectar niveles de precio donde existe una gran acumulación de órdenes. Estos niveles, llamados "shocks", pueden actuar como zonas de soporte o resistencia importantes para tomar decisiones de trading.

### ¿Cómo funciona?

1. **Recolecta datos** del libro de órdenes de múltiples criptomonedas
2. **Analiza** la profundidad del mercado para encontrar acumulaciones de órdenes
3. **Identifica** niveles de entrada (shocks) y stop loss
4. **Monitorea** en tiempo real cuando el precio se acerca a estos niveles
5. **Alerta** cuando el precio toca un nivel de shock

## ✨ Características

- 📊 **Dashboard visual** con interfaz gráfica moderna
- 🔴 **Señales SHORT** - Niveles de resistencia (asks)
- 🟢 **Señales LONG** - Niveles de soporte (bids)
- ⚡ **Actualización en tiempo real** vía WebSocket
- 📈 **Cálculo de distancia** al precio actual
- 🎯 **Detección automática** de toques de shock
- 📋 **Copiar valores** con un clic
- 🔄 **Recalculación dinámica** cuando se tocan niveles

## 🛠 Requisitos Previos

### Sistema Operativo
- Windows 10/11
- Linux
- macOS

### Software
- **Python 3.8 o superior**
- **Servidor de libros de órdenes** corriendo en `http://localhost:8000`

> **Nota importante**: Este bot requiere un servidor separado que proporcione los datos de libros de órdenes. Debe estar corriendo antes de ejecutar el Oráculo.

## 📦 Instalación

### 1. Clonar o descargar el proyecto

```bash
git clone <tu-repositorio>
cd Oraculo
```

### 2. Instalar dependencias

Ejecuta el siguiente comando para instalar todas las librerías necesarias:

```bash
pip install websocket-client requests fastapi uvicorn python-binance
```

### Librerías instaladas:
- `websocket-client` - Para conexión WebSocket con Binance
- `requests` - Para hacer peticiones HTTP a la API local
- `fastapi` - Framework para el servidor de API
- `uvicorn` - Servidor ASGI para FastAPI
- `python-binance` - Cliente oficial de Binance
- `tkinter` - Interfaz gráfica (incluida con Python)

## ⚙️ Configuración

### 1. Configurar el servidor de libros de órdenes

Antes de ejecutar el Oráculo, necesitas tener corriendo un servidor que proporcione los datos de libros de órdenes en `http://localhost:8000`.

El servidor debe tener los siguientes endpoints:

- `GET /symbols` - Retorna lista de símbolos disponibles
  ```json
  {
    "symbols": ["BTCUSDT", "ETHUSDT", ...]
  }
  ```

- `GET /orderbooks/{symbol}` - Retorna el libro de órdenes
  ```json
  {
    "bids": {"precio": "cantidad", ...},
    "asks": {"precio": "cantidad", ...}
  }
  ```

### 2. Verificar la conexión

Puedes verificar que el servidor está funcionando visitando en tu navegador:
```
http://localhost:8000/symbols
```

## 🚀 Cómo Ejecutar

### 1. Asegúrate de que el servidor de libros está corriendo

```bash
# En una terminal separada, ejecuta tu servidor de libros de órdenes
# Ejemplo (esto depende de tu implementación):
python orderbook_server.py
```

### 2. Ejecuta el Oráculo

```bash
python Oraculo.py
```

### 3. Espera a que se cargue

Verás en la consola:

```
🚀 INICIANDO BOT ORÁCULO SIMPLE - DETECTOR DE SHOCKS
🔌 Conectando WebSocket de precios...
📖 Cargando libros de órdenes...
✅ Escaneo inicial completado
```

### 4. Usa la interfaz gráfica

Se abrirá una ventana con el dashboard mostrando:
- **Columna izquierda**: Señales LONG (verde)
- **Columna derecha**: Señales SHORT (rojo)

## 🖥 Cómo Usar la Interfaz

### Panel Superior (Estadísticas)

```
Total: 156 | Longs: 78 | Shorts: 78 | 🟢 Monitoreando
```

- **Total**: Número total de señales activas
- **Longs**: Cantidad de oportunidades de compra
- **Shorts**: Cantidad de oportunidades de venta
- **Estado**: Indica si el bot está monitoreando

### Tarjetas de Señales

Cada tarjeta muestra:

```
Moneda: BTCUSDT | Shock: $67,234.50 | Stop: $67,180.20 1.08% | Dist: 2.45%
```

#### Explicación de cada campo:

1. **Moneda**: El par de trading (ej: BTCUSDT)
   - **Click**: Copia el símbolo al portapapeles

2. **Shock**: Precio de entrada sugerido
   - **Click**: Copia el precio al portapapeles
   - Este es el nivel donde hay acumulación de órdenes

3. **Stop**: Precio de stop loss sugerido
   - **Click**: Copia el precio al portapapeles
   - **Porcentaje**: Distancia entre entrada y stop

4. **Dist**: Distancia al precio actual
   - **Rojo** (< 0.5%): Muy cerca, acción inminente
   - **Naranja** (0.5% - 1%): Cerca
   - **Amarillo** (1% - 2%): Cercano
   - **Azul** (> 2%): Lejano

### Ordenamiento Automático

Las tarjetas se ordenan automáticamente por distancia:
- **Arriba**: Señales más cercanas al precio actual
- **Abajo**: Señales más lejanas

### Interacción

1. **Copiar valores**: Haz click en cualquier texto azul/verde/naranja
2. **Scroll**: Usa la rueda del mouse para desplazarte
3. **Cerrar**: Click en la X de la ventana para salir

## 📚 Conceptos Clave

### ¿Qué es un Shock?

Un **shock** es un nivel de precio donde existe una gran acumulación de órdenes en el libro. Estos niveles pueden actuar como:

- **Soporte** (LONG): Precio donde hay muchas órdenes de compra esperando
- **Resistencia** (SHORT): Precio donde hay muchas órdenes de venta esperando

### Tipos de Señales

#### 🟢 LONG (Señales de Compra)
- Buscan niveles de **soporte** en los **bids**
- Sugieren comprar cuando el precio baja a ese nivel
- Stop loss está por **debajo** del precio de entrada

#### 🔴 SHORT (Señales de Venta)
- Buscan niveles de **resistencia** en los **asks**
- Sugieren vender cuando el precio sube a ese nivel
- Stop loss está por **encima** del precio de entrada

### Agrupación de Precios

El bot agrupa los precios cercanos para evitar ruido:
- **Precio alto** (>$100): Agrupa en $10
- **Precio medio** ($10-$100): Agrupa en $1
- **Precio bajo** (<$10): Agrupa proporcionalmente

### Detección de Toques

Cuando el precio toca un shock:
```
🎯 TOQUE LONG detectado en BTCUSDT - Precio: 67234.50, Entrada: 67234.50
```

El bot automáticamente:
1. Recalcula el libro de órdenes
2. Actualiza los niveles de shock
3. Reorganiza las tarjetas

## 🔧 Solución de Problemas

### El bot no inicia

**Problema**: No aparece la ventana gráfica

**Solución**:
1. Verifica que Python 3.8+ esté instalado: `python --version`
2. Asegúrate de que tkinter esté instalado:
   ```bash
   python -c "import tkinter"
   ```
3. En Linux, instala: `sudo apt-get install python3-tk`

### No se conecta al servidor

**Problema**:
```
❌ ERROR: No se puede conectar a http://localhost:8000
```

**Solución**:
1. Verifica que el servidor de libros esté corriendo
2. Prueba acceder a `http://localhost:8000/symbols` en el navegador
3. Verifica que el puerto 8000 no esté bloqueado

### No aparecen señales

**Problema**: El dashboard aparece vacío

**Solución**:
1. Espera 10-15 segundos mientras carga los datos
2. Verifica en la consola si hay errores
3. Asegúrate de que el servidor tenga datos de libros de órdenes

### Errores de WebSocket

**Problema**:
```
⚠️ Error WS precios: Connection refused
```

**Solución**:
1. Verifica tu conexión a internet
2. Binance WebSocket debe estar accesible
3. Intenta reiniciar el bot

### Precio no actualiza

**Problema**: La distancia no cambia en tiempo real

**Solución**:
1. Verifica que el WebSocket esté conectado (ver consola)
2. Espera unos segundos, la actualización es cada 1 segundo
3. Reinicia el bot si persiste

### Ventana se cierra inmediatamente

**Problema**: La ventana se cierra al abrirse

**Solución**:
1. Ejecuta desde la consola/terminal (no doble-click)
2. Revisa los mensajes de error en la consola
3. Verifica que todas las dependencias estén instaladas

## 📝 Notas Importantes

### Rendimiento

- El bot puede manejar **cientos de símbolos** simultáneamente
- Usa **WebSockets** para minimizar el uso de API
- Las actualizaciones son cada **1 segundo** por símbolo

### Limitaciones

- Requiere servidor externo de libros de órdenes
- Solo funciona con Binance Futures
- No ejecuta órdenes automáticamente (solo análisis)

### Recomendaciones

1. **No uses esto como única fuente** para decisiones de trading
2. **Verifica siempre** los niveles en el gráfico
3. **Usa stop loss** apropiados a tu gestión de riesgo
4. **Los shocks no garantizan** que el precio rebote

## 🎓 Para Aprender Más

### Conceptos de Trading

- **Order Book**: Libro de órdenes de compra y venta
- **Bid**: Órdenes de compra (compradores esperando)
- **Ask**: Órdenes de venta (vendedores esperando)
- **Support**: Nivel donde el precio tiende a rebotar hacia arriba
- **Resistance**: Nivel donde el precio tiende a rebotar hacia abajo
- **Tick Size**: Incremento mínimo de precio permitido

### Mejoras Futuras Posibles

- [ ] Alertas por sonido o notificaciones
- [ ] Histórico de toques de shock
- [ ] Filtros por volumen mínimo
- [ ] Exportar señales a CSV
- [ ] Configuración de parámetros en UI
- [ ] Multi-exchange support

## 🤝 Contribuciones

Este es un proyecto educativo. Las contribuciones son bienvenidas.

## ⚖️ Disclaimer

Este bot es solo para fines educativos y de análisis. El trading de criptomonedas conlleva riesgos. No somos responsables por pérdidas financieras derivadas del uso de este software.

**IMPORTANTE**: Siempre investiga y valida las señales antes de operar con dinero real.

---

**¿Preguntas?** Abre un issue en el repositorio.

**¿Encontraste un bug?** Por favor repórtalo con detalles de cómo reproducirlo.
