# NB04 - GESTOR DE RIESGO
## 🛡️ Workbook de Gestión Profesional de Riesgo

### 📋 **¿QUÉ HACE ESTE NOTEBOOK?**

Este workbook es tu **sistema de seguridad** del trading - es como el cinturón de seguridad en un auto o el casco en una moto. No previene accidentes, pero asegura que sobrevivas cuando las cosas van mal. En trading, no se trata de evitar pérdidas (imposible), sino de controlar su tamaño.

### 🎯 **OBJETIVOS DEL WORKBOOK:**

#### 1. **💰 POSITION SIZING (TAMAÑO DE POSICIÓN)**

- **Cálculo dinámico:** Tamaño según capital disponible
- **Risk per trade:** Nunca arriesgar más del X% por operación
- **Volatility adjustment:** Ajustar según volatilidad del mercado
- **Portfolio heat:** Control de exposición total

#### 2. **🚨 STOP LOSS SYSTEMS**

- **Fixed stops:** Stops fijos por porcentaje o pips
- **Volatility-based stops:** Stops basados en ATR
- **Trailing stops:** Stops que siguen la tendencia
- **Time-based stops:** Cerrar después de X tiempo

#### 3. **⚖️ RISK BUDGETING**

- **Daily risk limits:** Máximo riesgo por día
- **Weekly/Monthly caps:** Límites periódicos
- **Drawdown controls:** Reducir tamaño si hay pérdidas
- **Heat maps:** Visualización de exposición

---

### 🛠️ **COMPONENTES PRINCIPALES:**

#### **CELDA 1: Configuración de Riesgo**

```python
RISK_CONFIG = {
    'name': 'Professional_Risk_Manager',
    'version': '2.0',
    
    # Límites de riesgo por trade
    'max_risk_per_trade': 1.0,      # 1% máximo por trade
    'min_risk_per_trade': 0.25,     # 0.25% mínimo por trade
    'volatility_lookback': 20,       # Días para calcular volatilidad
    
    # Límites de portfolio
    'max_portfolio_heat': 5.0,      # 5% máximo expuesto simultáneamente
    'max_drawdown_limit': 15.0,     # 15% drawdown = stop trading
    'max_daily_loss': 3.0,          # 3% pérdida diaria = stop
    
    # Stop loss configuration
    'default_stop_loss': 2.0,       # 2% stop loss por defecto
    'atr_multiplier': 2.5,          # 2.5x ATR para stops dinámicos
    'trailing_stop_activation': 1.5, # Activar trailing al 1.5% ganancia
    
    # Position sizing method
    'sizing_method': 'fixed_fractional',  # 'fixed_fractional', 'volatility_adjusted', 'kelly'
    'kelly_lookback': 60             # Días para calcular Kelly criterion
}
```

#### **CELDA 2: Clase RiskManager**

```python
class RiskManager:
    """Gestor profesional de riesgo para trading algorítmico"""
    
    def __init__(self, config):
        self.config = config
        self.daily_pnl = 0.0
        self.portfolio_heat = 0.0
        self.current_drawdown = 0.0
        self.peak_capital = 0.0
        
        # Tracking de posiciones
        self.open_positions = {}
        self.daily_trades = []
        self.risk_log = []
        
    def calculate_position_size(self, entry_price, stop_loss, capital, volatility=None):
        """Calcular tamaño de posición basado en riesgo"""
        
        # Calcular riesgo por unidad
        risk_per_unit = abs(entry_price - stop_loss) / entry_price
        
        # Seleccionar método de sizing
        if self.config['sizing_method'] == 'fixed_fractional':
            risk_amount = capital * (self.config['max_risk_per_trade'] / 100)
            position_size = risk_amount / (risk_per_unit * entry_price)
            
        elif self.config['sizing_method'] == 'volatility_adjusted':
            base_size = capital * (self.config['max_risk_per_trade'] / 100)
            vol_adjustment = self.calculate_volatility_adjustment(volatility)
            position_size = (base_size * vol_adjustment) / (risk_per_unit * entry_price)
            
        elif self.config['sizing_method'] == 'kelly':
            kelly_fraction = self.calculate_kelly_criterion()
            position_size = (capital * kelly_fraction) / entry_price
            
        return self.apply_position_limits(position_size, capital)
    
    def calculate_stop_loss(self, entry_price, direction, market_data):
        """Calcular stop loss dinámico"""
        
        if self.config['stop_method'] == 'atr_based':
            atr = self.calculate_atr(market_data)
            if direction == 'long':
                stop_loss = entry_price - (atr * self.config['atr_multiplier'])
            else:
                stop_loss = entry_price + (atr * self.config['atr_multiplier'])
        else:
            # Stop loss fijo por porcentaje
            stop_pct = self.config['default_stop_loss'] / 100
            if direction == 'long':
                stop_loss = entry_price * (1 - stop_pct)
            else:
                stop_loss = entry_price * (1 + stop_pct)
                
        return stop_loss
```

#### **CELDA 3: Position Sizing Methods**

```python
def fixed_fractional_sizing(capital, risk_per_trade, entry_price, stop_loss):
    """Método de tamaño fijo por fracción de capital"""
    risk_amount = capital * (risk_per_trade / 100)
    risk_per_unit = abs(entry_price - stop_loss)
    position_size = risk_amount / risk_per_unit
    return position_size

def volatility_adjusted_sizing(capital, base_risk, current_vol, avg_vol):
    """Ajustar tamaño según volatilidad actual vs promedio"""
    vol_ratio = current_vol / avg_vol
    adjusted_risk = base_risk / vol_ratio  # Reducir riesgo si alta volatilidad
    return calculate_base_size(capital, adjusted_risk)

def kelly_criterion_sizing(win_rate, avg_win, avg_loss):
    """Tamaño óptimo según criterio de Kelly"""
    win_loss_ratio = avg_win / abs(avg_loss)
    kelly_fraction = win_rate - ((1 - win_rate) / win_loss_ratio)
    # Usar fracción de Kelly para ser conservador
    return max(0, kelly_fraction * 0.25)  # 25% del Kelly completo
```

#### **CELDA 4: Risk Monitoring Dashboard**

```python
def create_risk_dashboard(self):
    """Dashboard en tiempo real de exposición al riesgo"""
    
    fig, axes = plt.subplots(2, 3, figsize=(18, 10))
    
    # 1. Portfolio Heat Map
    self.plot_portfolio_heat(axes[0,0])
    
    # 2. Daily P&L Tracking
    self.plot_daily_pnl(axes[0,1])
    
    # 3. Drawdown Monitoring
    self.plot_drawdown_monitor(axes[0,2])
    
    # 4. Position Size Distribution
    self.plot_position_sizes(axes[1,0])
    
    # 5. Risk Utilization
    self.plot_risk_utilization(axes[1,1])
    
    # 6. Volatility Adjustment
    self.plot_volatility_adjustment(axes[1,2])
    
    plt.tight_layout()
    return fig
```

---

### 🎓 **CONCEPTOS PARA ESTUDIANTES:**

#### **🔍 ¿Por qué es vital la gestión de riesgo?**

**Analogía del Conductor Profesional:**

- Un conductor experto no es quien va más rápido
- Es quien llega a destino sin accidentes
- Usa cinturón, respeta límites, mantiene distancia
- Ajusta velocidad según condiciones (lluvia, nieve)

**En Trading Algorítmico:**

- Un trader exitoso no es quien gana más en un trade
- Es quien preserva capital a largo plazo
- Usa stops, limita riesgo, diversifica
- Ajusta tamaño según volatilidad del mercado

#### **🧠 Conceptos Técnicos Simplificados:**

**1. Position Sizing (Tamaño de Posición):**

```python
# Ejemplo simple
capital = 10000              # $10,000 capital
risk_per_trade = 1.0         # 1% de riesgo por trade
risk_amount = 100            # $100 máximo a perder
entry_price = 50             # Precio de entrada $50
stop_loss = 48               # Stop loss en $48
risk_per_share = 2           # $2 de riesgo por acción
position_size = 50           # 50 acciones ($100 / $2)
```

**2. Stop Loss Types:**

- **Fixed Stop:** Siempre X% o X pips del precio de entrada
- **ATR Stop:** Basado en volatilidad promedio (más inteligente)
- **Trailing Stop:** Se mueve a favor, nunca en contra
- **Time Stop:** Cerrar después de X tiempo sin importar P&L

**3. Portfolio Heat:**

```python
# Ejemplo de exposición total
position_1 = 1000   # $1000 en riesgo
position_2 = 800    # $800 en riesgo  
position_3 = 500    # $500 en riesgo
total_heat = 2300   # $2300 total en riesgo
capital = 10000     # $10000 capital
heat_pct = 23%      # 23% del capital en riesgo
```

**4. Kelly Criterion:**

- Fórmula matemática para tamaño óptimo de posición
- Usa win rate y win/loss ratio históricos
- Maximiza crecimiento a largo plazo
- ¡Usar con cuidado! Puede ser muy agresivo

---

### 📚 **SECUENCIA DE APRENDIZAJE:**

#### **PASO 1: Entender Position Sizing**

```markdown
🎯 Objetivo: Comprender cálculos de tamaño
📝 Actividad: Calcular manualmente algunos ejemplos
🔍 Observar: Cómo afecta el riesgo al tamaño
❓ Preguntar: ¿Por qué no siempre el mismo tamaño?
```

#### **PASO 2: Experimentar con Stops**

```markdown
🎯 Objetivo: Comparar diferentes tipos de stops
📝 Actividad: Probar stops fijos vs ATR
🔍 Observar: Cuándo funciona mejor cada uno
❓ Preguntar: ¿Cómo afecta la volatilidad?
```

#### **PASO 3: Monitoreo de Riesgo**

```markdown
🎯 Objetivo: Aprender a leer métricas de riesgo
📝 Actividad: Interpretar dashboard de riesgo
🔍 Observar: Patrones en exposición
❓ Preguntar: ¿Cuándo reducir o aumentar riesgo?
```

---

### 🔧 **TIPOS DE GESTIÓN DE RIESGO:**

#### **1. Pre-Trade Risk (Antes del Trade)**

```python
# Verificaciones antes de abrir posición
def pre_trade_checks(self, signal, market_data):
    checks = {
        'portfolio_heat_ok': self.portfolio_heat < self.config['max_portfolio_heat'],
        'daily_loss_limit': self.daily_pnl > -self.config['max_daily_loss'],
        'drawdown_limit': self.current_drawdown < self.config['max_drawdown_limit'],
        'position_size_valid': self.calculate_position_size() > 0,
        'correlation_check': self.check_correlation_limits()
    }
    
    return all(checks.values()), checks
```

#### **2. In-Trade Risk (Durante el Trade)**

```python
# Monitoreo continuo de posiciones abiertas
def monitor_open_positions(self, current_prices):
    for position_id, position in self.open_positions.items():
        
        # Verificar stop loss
        if self.check_stop_loss_hit(position, current_prices):
            self.close_position(position_id, 'stop_loss')
            
        # Verificar trailing stop
        if self.check_trailing_stop(position, current_prices):
            self.update_trailing_stop(position_id)
            
        # Verificar time stop
        if self.check_time_stop(position):
            self.close_position(position_id, 'time_stop')
```

#### **3. Post-Trade Risk (Después del Trade)**

```python
# Análisis y ajustes después de cerrar
def post_trade_analysis(self, closed_trade):
    
    # Actualizar métricas
    self.update_risk_metrics(closed_trade)
    
    # Verificar límites diarios
    if self.daily_pnl < -self.config['max_daily_loss']:
        self.halt_trading_for_day()
        
    # Ajustar sizing si es necesario
    if self.consecutive_losses >= 3:
        self.reduce_position_sizing(0.8)  # Reducir 20%
```

---

### 🚨 **REGLAS DE ORO DEL RISK MANAGEMENT:**

#### **✅ Las 10 Reglas Fundamentales:**

1. **Nunca arriesgar más del 1-2% del capital por trade**
2. **Siempre usar stop loss - SIN EXCEPCIÓN**
3. **Definir riesgo ANTES de entrar al trade**
4. **Nunca mover stop loss en contra (solo a favor)**
5. **Limitar exposición total del portfolio (max 5-10%)**
6. **Reducir tamaño después de pérdidas consecutivas**
7. **Aumentar tamaño solo gradualmente tras ganancias**
8. **Tener límites diarios/semanales/mensuales**
9. **Documentar TODAS las decisiones de riesgo**
10. **Revisar y ajustar parámetros periódicamente**

#### **❌ Errores Comunes a Evitar:**

```python
# ❌ NUNCA hacer esto
def bad_risk_management():
    # Error 1: No usar stops
    if losing_money:
        pass  # "Esperar que se recupere"
    
    # Error 2: Mover stops en contra
    if price_approaching_stop:
        stop_loss = price * 0.95  # Mover stop más lejos
    
    # Error 3: Doubling down
    if losing_trade:
        position_size *= 2  # "Promediar hacia abajo"
    
    # Error 4: Risk too much
    position_size = capital * 0.5  # 50% del capital en un trade!
```

---

### 🎯 **ENTREGABLES DEL WORKBOOK:**

Al completar este notebook tendrás:

✅ **Sistema de Position Sizing:**

- Métodos de cálculo automático
- Ajustes por volatilidad
- Límites máximos y mínimos

✅ **Sistema de Stop Loss:**

- Stops fijos y dinámicos
- Trailing stops automáticos
- Time-based exits

✅ **Monitoreo de Riesgo:**

- Dashboard en tiempo real
- Alertas automáticas
- Límites de exposición

✅ **Controls de Portfolio:**

- Heat mapping
- Correlation checks
- Drawdown monitoring

---

### 🚀 **PRÓXIMO PASO:**

Una vez completado NB04, estarás listo para:

- **NB05_Live_Monitor:** Monitoreo en tiempo real con gestión de riesgo
- **NB06_Live_Trading:** Trading real con riesgo controlado (futuro)
- Operar con confianza sabiendo que el riesgo está controlado

---

### 💡 **TIPS PARA ESTUDIANTES:**

#### **🎯 Antes de Empezar:**

- Define claramente tu tolerancia al riesgo personal
- Calcula cuánto puedes permitirte perder
- Establece límites conservadores al principio

#### **📝 Durante la Implementación:**

- Empieza con tamaños pequeños hasta dominar el sistema
- Prueba todos los tipos de stops con datos históricos
- Documenta por qué eliges cada parámetro

#### **🔍 Después de Implementar:**

- Simula diferentes escenarios (crisis, volatilidad)
- Verifica que los límites realmente se respetan
- Ajusta parámetros basado en tu experiencia

#### **❓ Preguntas para Reflexionar:**

- ¿Puedo dormir tranquilo con este nivel de riesgo?
- ¿Qué pasaría si tengo 10 pérdidas consecutivas?
- ¿Mis stops son realistas para este mercado?
- ¿Estoy siendo demasiado conservador o agresivo?

---

### 📊 **EJEMPLO DE CONFIGURACIÓN CONSERVADORA:**

```python
# Para principiantes o capital pequeño
CONSERVATIVE_CONFIG = {
    'max_risk_per_trade': 0.5,      # 0.5% por trade
    'max_portfolio_heat': 2.0,      # 2% total expuesto
    'max_daily_loss': 1.0,          # 1% pérdida diaria máxima
    'default_stop_loss': 1.5,       # 1.5% stop loss
    'max_drawdown_limit': 10.0      # 10% drawdown = parar
}
```

### 📊 **EJEMPLO DE CONFIGURACIÓN AGRESIVA:**

```python
# Para traders experimentados con capital grande
AGGRESSIVE_CONFIG = {
    'max_risk_per_trade': 2.0,      # 2% por trade
    'max_portfolio_heat': 8.0,      # 8% total expuesto  
    'max_daily_loss': 5.0,          # 5% pérdida diaria máxima
    'default_stop_loss': 3.0,       # 3% stop loss
    'max_drawdown_limit': 20.0      # 20% drawdown = parar
}
```

**🎓 RECUERDA:** En trading, el que sobrevive más tiempo tiene más oportunidades de ganar. ¡La gestión de riesgo no es opcional - es LO MÁS IMPORTANTE!