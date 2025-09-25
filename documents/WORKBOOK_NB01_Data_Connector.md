# NB01 - CONECTOR DE DATOS
## 📡 Workbook de Conexión y Descarga de Datos

### 📋 **¿QUÉ HACE ESTE NOTEBOOK?**

Este workbook es tu **puente hacia los mercados financieros**. Es como tener una línea directa con las bolsas de valores para obtener información actualizada de precios, volúmenes y movimientos del mercado.

### 🎯 **OBJETIVOS DEL WORKBOOK:**

#### 1. **🔗 CONEXIÓN A FUENTES DE DATOS**

- **IG Markets API:** Datos en tiempo real y históricos profesionales
- **Yahoo Finance:** Backup gratuito para datos históricos
- **Validación de conexiones:** Verificar que todo funciona correctamente
- **Manejo de errores:** Qué hacer cuando hay problemas de conexión

#### 2. **📊 DESCARGA Y PROCESAMIENTO**

- **Datos históricos:** Precios pasados para backtesting
- **Datos en tiempo real:** Precios actuales para trading live
- **Múltiples timeframes:** 1min, 5min, 1h, 1d según necesidad
- **Formato estándar:** Preparar datos para el resto del framework

#### 3. **💾 ALMACENAMIENTO Y GESTIÓN**

- **Cache inteligente:** Evitar descargas repetidas
- **Actualización automática:** Solo descargar datos nuevos
- **Respaldo de datos:** Guardar copias locales
- **Optimización:** Gestión eficiente de memoria y almacenamiento

---

### 🛠️ **COMPONENTES PRINCIPALES:**

#### **CELDA 1: Configuración de APIs**

```python
# Configuración de conexiones
IG_CONFIG = {
    'username': os.getenv('IG_USERNAME'),
    'password': os.getenv('IG_PASSWORD'),
    'api_key': os.getenv('IG_API_KEY'),
    'demo': True  # Empezar en modo demo
}

YAHOO_CONFIG = {
    'timeout': 30,
    'retry_attempts': 3,
    'rate_limit': 1  # Segundo entre requests
}
```

#### **CELDA 2: Clase DataConnector**

```python
class DataConnector:
    """Conector universal para múltiples fuentes de datos"""
    
    def __init__(self):
        self.ig_session = None
        self.yahoo_session = None
        self.cache = {}
    
    def connect_ig_markets(self):
        """Conexión a IG Markets API"""
        
    def download_historical_data(self, symbol, timeframe, period):
        """Descarga datos históricos"""
        
    def get_realtime_prices(self, symbols):
        """Obtiene precios en tiempo real"""
```

#### **CELDA 3: Descarga de Datos**

```python
# Descargar datos para estrategias
symbols = ['EUR_USD', 'GBP_USD', 'USD_JPY']
timeframe = '1H'
period = '1Y'

for symbol in symbols:
    data = connector.download_historical_data(
        symbol=symbol,
        timeframe=timeframe,
        period=period
    )
    print(f"✅ {symbol}: {len(data)} barras descargadas")
```

#### **CELDA 4: Validación y Calidad**

```python
# Verificación de calidad de datos
def validate_data_quality(data):
    """Verificar integridad de datos descargados"""
    
    checks = {
        'completeness': check_missing_data(data),
        'consistency': check_price_consistency(data),
        'accuracy': check_price_ranges(data),
        'timeliness': check_timestamps(data)
    }
    
    return checks
```

---

### 🎓 **CONCEPTOS PARA ESTUDIANTES:**

#### **🔍 ¿Por qué necesitamos datos del mercado?**

**Analogía del Meteorólogo:**

- Un meteorólogo necesita datos del clima (temperatura, presión, humedad)
- Usa estos datos para predecir el tiempo futuro
- Sin datos actuales y precisos, las predicciones fallan

**En Trading Algorítmico:**

- Un trader algoritmos necesita datos del mercado (precios, volúmenes)
- Usa estos datos para identificar patrones y oportunidades  
- Sin datos de calidad, las estrategias no funcionan

#### **🧠 Conceptos Técnicos Simplificados:**

**1. API (Application Programming Interface):**

- Es como un "traductor" entre tu programa y el servidor de datos
- Tu programa "pregunta" por datos en un formato específico
- El servidor "responde" con los datos que necesitas
- IG Markets API es profesional (más confiable, más rápido)

**2. Timeframes (Marcos de Tiempo):**

- **1m:** Cada barra representa 1 minuto (scalping, muy rápido)
- **5m:** Cada barra representa 5 minutos (day trading)
- **1h:** Cada barra representa 1 hora (swing trading)
- **1d:** Cada barra representa 1 día (position trading)

**3. OHLCV (Datos de Barras):**

- **Open:** Precio al abrir el período
- **High:** Precio máximo del período  
- **Low:** Precio mínimo del período
- **Close:** Precio al cerrar el período
- **Volume:** Cantidad negociada en el período

**4. Cache (Memoria Temporal):**

- Como guardar fotocopias de documentos importantes
- Evita pedir los mismos datos una y otra vez
- Hace que el programa sea más rápido y eficiente

---

### 📚 **SECUENCIA DE APRENDIZAJE:**

#### **PASO 1: Entender las Conexiones**

```markdown
🎯 Objetivo: Comprender cómo funcionan las APIs
📝 Actividad: Revisar configuraciones de conexión
🔍 Observar: Proceso de autenticación
❓ Preguntar: ¿Por qué necesitamos API keys?
```

#### **PASO 2: Experimentar con Descargas**

```markdown
🎯 Objetivo: Practicar descarga de datos
📝 Actividad: Cambiar símbolos y timeframes
🔍 Observar: Diferentes formatos de datos
❓ Preguntar: ¿Qué pasa si cambio el período?
```

#### **PASO 3: Analizar Calidad de Datos**

```markdown
🎯 Objetivo: Entender importancia de datos limpios
📝 Actividad: Ejecutar validaciones
🔍 Observar: Problemas comunes en datos
❓ Preguntar: ¿Cómo afectan los datos malos?
```

---

### 🔧 **TROUBLESHOOTING COMÚN:**

#### **❌ Error: "Authentication Failed"**

```python
# Problema: Credenciales incorrectas
# Solución: Verificar variables de entorno
print("Username:", os.getenv('IG_USERNAME'))
print("API Key:", os.getenv('IG_API_KEY')[:10] + "...")
```

#### **❌ Error: "Rate Limit Exceeded"**

```python
# Problema: Demasiadas requests muy rápido
# Solución: Agregar delays entre requests
import time
time.sleep(1)  # Esperar 1 segundo entre calls
```

#### **❌ Error: "No Data Available"**

```python
# Problema: Símbolo o período incorrecto
# Solución: Verificar símbolos disponibles
available_symbols = connector.get_available_symbols()
print("Símbolos disponibles:", available_symbols)
```

#### **❌ Error: "Connection Timeout"**

```python
# Problema: Conexión lenta o inestable
# Solución: Aumentar timeout y reintentos
config['timeout'] = 60  # 60 segundos
config['retry_attempts'] = 5  # 5 intentos
```

---

### 🎯 **ENTREGABLES DEL WORKBOOK:**

Al completar este notebook tendrás:

✅ **Conexiones Establecidas:**

- IG Markets API funcionando
- Yahoo Finance como backup
- Validación de conectividad

✅ **Datos Descargados:**

- Datos históricos para backtesting
- Múltiples símbolos y timeframes
- Datos guardados localmente

✅ **Sistema de Cache:**

- Evita descargas duplicadas
- Gestión eficiente de datos
- Actualización automática

✅ **Control de Calidad:**

- Validación de integridad
- Detección de problemas
- Limpieza automática

---

### 🚀 **PRÓXIMO PASO:**

Una vez completado NB01, estarás listo para:

- **NB02_Strategy_Template:** Desarrollar estrategias con datos reales
- Tendrás datos de calidad para backtesting
- Sistema robusto de alimentación de datos

---

### 💡 **TIPS PARA ESTUDIANTES:**

#### **🎯 Antes de Empezar:**

- Asegúrate de que NB00_Setup esté completado
- Ten tus credenciales de IG Markets listas
- Verifica tu conexión a internet

#### **📝 Durante la Ejecución:**

- Empieza con períodos pequeños (1 semana) para probar
- Verifica que los datos se ven correctos
- Anota cualquier símbolo que no funcione

#### **🔍 Después de Completar:**

- Verifica que tienes datos guardados localmente
- Prueba cargar los datos desde el cache
- Documenta qué símbolos y timeframes funcionan mejor

#### **❓ Si Tienes Problemas:**

- Lee los mensajes de error completos
- Verifica tus credenciales primero
- Prueba con Yahoo Finance si IG falla
- Busca en la sección de troubleshooting

---

### 📊 **ESTRUCTURA DE DATOS RESULTANTE:**

```python
# Formato estándar de datos
data = pd.DataFrame({
    'open': [1.2345, 1.2350, ...],
    'high': [1.2360, 1.2365, ...], 
    'low': [1.2340, 1.2345, ...],
    'close': [1.2355, 1.2360, ...],
    'volume': [1000, 1200, ...]
}, index=pd.DatetimeIndex([...]))  # Timestamps
```

**🎓 RECUERDA:** Los datos son el **combustible** de tu sistema de trading. Sin datos de calidad, incluso la mejor estrategia fallará. ¡Dedica tiempo a entender y validar tus fuentes de datos!