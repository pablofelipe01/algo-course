# NB02 - TEMPLATE DE ESTRATEGIAS
## 🎯 Workbook de Desarrollo de Estrategias de Trading

### 📋 **¿QUÉ HACE ESTE NOTEBOOK?**

Este es el **corazón creativo** del framework - donde diseñas y desarrollas tus estrategias de trading. Es como ser un arquitecto que diseña los planos de un edificio, pero en lugar de edificios, diseñas sistemas para ganar dinero en los mercados.

### 🎯 **OBJETIVOS DEL WORKBOOK:**

#### 1. **🏗️ DISEÑO DE ESTRATEGIAS**

- **Definir reglas de entrada:** ¿Cuándo comprar o vender?
- **Definir reglas de salida:** ¿Cuándo cerrar posiciones?
- **Configurar indicadores:** RSI, MACD, Bollinger Bands, etc.
- **Establecer filtros:** Condiciones adicionales para mejorar precisión

#### 2. **⚙️ IMPLEMENTACIÓN TÉCNICA**

- **Cálculo de indicadores:** Usar librerías profesionales (TA-Lib)
- **Generación de señales:** Convertir reglas en código
- **Backtesting básico:** Prueba rápida de la estrategia
- **Optimización de parámetros:** Encontrar los mejores valores

#### 3. **📊 ANÁLISIS Y VALIDACIÓN**

- **Métricas de performance:** Return, Sharpe ratio, drawdown
- **Visualización de resultados:** Gráficos de equity curve
- **Análisis de señales:** Distribución de trades ganadores/perdedores
- **Robustez:** Pruebas en diferentes períodos

---

### 🛠️ **COMPONENTES PRINCIPALES:**

#### **CELDA 1: Configuración de la Estrategia**

```python
# Configuración de la estrategia RSI Mean Reversion
STRATEGY_CONFIG = {
    'name': 'RSI_Mean_Reversion',
    'version': '1.0',
    'timeframe': '1H',
    'symbol': 'EUR_USD',
    
    # Parámetros de indicadores
    'rsi_period': 14,
    'rsi_oversold': 30,
    'rsi_overbought': 70,
    
    # Gestión de riesgo
    'stop_loss_pct': 2.0,
    'take_profit_pct': 4.0,
    'position_size': 0.02  # 2% del capital por trade
}
```

#### **CELDA 2: Clase de Estrategia**

```python
class RSIMeanReversionStrategy:
    """Estrategia de reversión a la media usando RSI"""
    
    def __init__(self, config):
        self.config = config
        self.name = config['name']
        
    def calculate_indicators(self, data):
        """Calcular indicadores técnicos"""
        data['rsi'] = ta.momentum.RSIIndicator(
            close=data['close'], 
            window=self.config['rsi_period']
        ).rsi()
        
        return data
    
    def generate_signals(self, data):
        """Generar señales de entrada y salida"""
        signals = pd.DataFrame(index=data.index)
        
        # Señales de compra (oversold)
        signals['long_entry'] = (data['rsi'] < self.config['rsi_oversold'])
        
        # Señales de venta (overbought)  
        signals['short_entry'] = (data['rsi'] > self.config['rsi_overbought'])
        
        return signals
```

#### **CELDA 3: Backtesting Rápido**

```python
def quick_backtest(strategy, data, signals):
    """Backtesting rápido para validación inicial"""
    
    results = {
        'total_trades': 0,
        'winning_trades': 0,
        'total_return': 0.0,
        'max_drawdown': 0.0
    }
    
    # Simular trades
    capital = 10000
    positions = []
    
    for i, row in signals.iterrows():
        if row['long_entry']:
            # Abrir posición larga
            entry_price = data.loc[i, 'close']
            # ... lógica de trading
            
    return results
```

#### **CELDA 4: Optimización de Parámetros**

```python
def optimize_parameters(strategy_class, data):
    """Optimizar parámetros de la estrategia"""
    
    # Rangos de parámetros a probar
    rsi_periods = [10, 14, 20]
    oversold_levels = [20, 25, 30]
    overbought_levels = [70, 75, 80]
    
    best_config = None
    best_return = -float('inf')
    
    for rsi_period in rsi_periods:
        for oversold in oversold_levels:
            for overbought in overbought_levels:
                # Probar configuración
                config = create_config(rsi_period, oversold, overbought)
                strategy = strategy_class(config)
                results = quick_backtest(strategy, data)
                
                if results['total_return'] > best_return:
                    best_return = results['total_return']
                    best_config = config
    
    return best_config, best_return
```

---

### 🎓 **CONCEPTOS PARA ESTUDIANTES:**

#### **🔍 ¿Qué es una estrategia de trading?**

**Analogía del Receta de Cocina:**

- Una receta te dice exactamente qué ingredientes usar
- Te indica paso a paso cómo preparar el plato
- Define tiempos y temperaturas específicas
- El resultado es reproducible si sigues las reglas

**En Trading Algorítmico:**

- Una estrategia define exactamente cuándo comprar/vender
- Usa "ingredientes" (indicadores técnicos) específicos
- Tiene reglas claras y sin ambigüedad
- Los resultados son reproducibles y medibles

#### **🧠 Conceptos Técnicos Simplificados:**

**1. Indicadores Técnicos:**

- **RSI (Relative Strength Index):** Mide si un precio está "caro" o "barato"
  - 0-30: Oversold (muy barato, posible rebote)
  - 70-100: Overbought (muy caro, posible caída)
  - 30-70: Zona neutral

- **MACD:** Mide la tendencia y momentum
  - Línea arriba de cero: Tendencia alcista
  - Línea abajo de cero: Tendencia bajista
  - Cruces: Cambios de tendencia

- **Bollinger Bands:** Miden volatilidad
  - Precio cerca banda superior: Posible venta
  - Precio cerca banda inferior: Posible compra

**2. Señales de Trading:**

- **Entrada:** Momento exacto para abrir una posición
- **Salida:** Momento exacto para cerrar una posición
- **Filtros:** Condiciones adicionales para mejorar precisión
- **Confirmación:** Múltiples indicadores coinciden

**3. Gestión de Riesgo:**

- **Stop Loss:** Límite de pérdida máxima por trade
- **Take Profit:** Objetivo de ganancia por trade
- **Position Size:** Cantidad de dinero en cada trade
- **Risk/Reward:** Relación entre riesgo y recompensa

---

### 📚 **SECUENCIA DE APRENDIZAJE:**

#### **PASO 1: Entender la Estrategia**

```markdown
🎯 Objetivo: Comprender la lógica de la estrategia
📝 Actividad: Leer y analizar el código
🔍 Observar: Cómo se calculan los indicadores
❓ Preguntar: ¿Por qué se usan estos niveles?
```

#### **PASO 2: Modificar Parámetros**

```markdown
🎯 Objetivo: Experimentar con diferentes configuraciones
📝 Actividad: Cambiar períodos y niveles
🔍 Observar: Cómo afectan los resultados
❓ Preguntar: ¿Qué parámetros son más sensibles?
```

#### **PASO 3: Crear Tu Propia Estrategia**

```markdown
🎯 Objetivo: Desarrollar una estrategia original
📝 Actividad: Combinar diferentes indicadores
🔍 Observar: Performance vs estrategia base
❓ Preguntar: ¿Cómo mejorar los resultados?
```

---

### 🔧 **ESTRATEGIAS INCLUIDAS EN EL TEMPLATE:**

#### **1. RSI Mean Reversion (Reversión a la Media)**

```python
# Lógica: Comprar cuando RSI está oversold, vender cuando overbought
entry_conditions = {
    'long': data['rsi'] < 30,
    'short': data['rsi'] > 70
}
```

**¿Cuándo funciona bien?**
- Mercados laterales (sin tendencia fuerte)
- Alta volatilidad intraday
- Pares de divisas principales

#### **2. MACD Trend Following (Seguimiento de Tendencia)**

```python
# Lógica: Seguir la dirección de la tendencia
entry_conditions = {
    'long': (data['macd'] > data['macd_signal']) & (data['macd'] > 0),
    'short': (data['macd'] < data['macd_signal']) & (data['macd'] < 0)
}
```

**¿Cuándo funciona bien?**
- Mercados con tendencias fuertes
- Breakouts de rangos
- Movimientos direccionales

#### **3. Bollinger Bands Squeeze**

```python
# Lógica: Detectar breakouts después de baja volatilidad
squeeze = (data['bb_upper'] - data['bb_lower']) < historical_avg * 0.8
breakout_up = data['close'] > data['bb_upper']
```

**¿Cuándo funciona bien?**
- Antes de noticias importantes
- Después de períodos de baja volatilidad
- Mercados que respetan niveles técnicos

---

### 🎯 **ENTREGABLES DEL WORKBOOK:**

Al completar este notebook tendrás:

✅ **Estrategia Implementada:**

- Código completo y funcional
- Parámetros optimizados
- Lógica de entrada y salida clara

✅ **Datos Preparados:**

- `final_strategy_data`: DataFrame con precios + indicadores
- `entry_signals_data`: DataFrame con señales de trading
- Archivos CSV exportados automáticamente

✅ **Análisis Preliminar:**

- Backtesting básico ejecutado
- Métricas de performance calculadas
- Gráficos de resultados generados

✅ **Configuración Documentada:**

- Parámetros utilizados
- Lógica de la estrategia explicada
- Supuestos y limitaciones identificadas

---

### 🚀 **PRÓXIMO PASO:**

Una vez completado NB02, estarás listo para:

- **NB03_Backtester:** Análisis profundo de tu estrategia
- **NB04_Risk_Manager:** Aplicar gestión de riesgo profesional
- **NB05_Live_Monitor:** Monitoreo en tiempo real con IG Markets

---

### 💡 **TIPS PARA ESTUDIANTES:**

#### **🎯 Antes de Empezar:**

- Asegúrate de tener datos descargados (NB01)
- Define claramente qué estrategia quieres implementar
- Investiga los indicadores que vas a usar

#### **📝 Durante el Desarrollo:**

- Empieza simple (1-2 indicadores máximo)
- Prueba cada componente por separado
- Documenta todas las decisiones que tomes

#### **🔍 Después de Implementar:**

- Verifica que las señales se ven lógicas
- Comprueba que los archivos CSV se generan
- Revisa los gráficos de indicadores

#### **❓ Si Tienes Problemas:**

- Verifica que los datos tienen todas las columnas necesarias
- Asegúrate de que no hay valores NaN en los indicadores
- Prueba con períodos más pequeños primero
- Consulta la documentación de TA-Lib

---

### 📊 **ESTRUCTURA DE OUTPUTS:**

```python
# final_strategy_data: Datos completos con indicadores
columns = ['open', 'high', 'low', 'close', 'volume', 
          'rsi', 'macd', 'macd_signal', 'bb_upper', 'bb_lower']

# entry_signals_data: Señales de trading
columns = ['long_entry', 'short_entry', 'long_exit', 'short_exit',
          'stop_loss', 'take_profit', 'position_size']
```

**🎓 RECUERDA:** Una buena estrategia es como un buen plan de negocios - debe ser específica, medible, alcanzable y estar basada en lógica sólida. ¡La creatividad es importante, pero la disciplina en la implementación es crucial!