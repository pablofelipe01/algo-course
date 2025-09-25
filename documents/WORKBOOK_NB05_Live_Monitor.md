# NB05 - MONITOR EN TIEMPO REAL
## 📺 Workbook de Monitoreo y Alertas Live

### 📋 **¿QUÉ HACE ESTE NOTEBOOK?**

Este workbook es tu **centro de comando** para monitoreo en tiempo real - como la torre de control de un aeropuerto pero para tus estrategias de trading. Te permite supervisar todo lo que está pasando en tus operaciones sin tener que estar pegado a la pantalla 24/7. Es tus ojos y oídos en el mercado.

**🔄 Actualización:** Este notebook fue renumerado de NB06 → NB05 para mantener la secuencia lógica del framework después de eliminar el problemático NB05_Paper_Trading.

### 🎯 **OBJETIVOS DEL WORKBOOK:**

#### 1. **👀 MONITOREO CONTINUO**

- **Dashboard en tiempo real:** Visualización live de todas las posiciones
- **Auto-refresh:** Actualización automática sin intervención manual
- **Multi-timeframe view:** Diferentes perspectivas temporales
- **Cross-market monitoring:** Múltiples símbolos simultáneamente

#### 2. **🚨 SISTEMA DE ALERTAS**

- **Price alerts:** Notificaciones de movimientos importantes
- **Risk alerts:** Avisos cuando se alcanzan límites de riesgo
- **Performance alerts:** Notificaciones de hitos de performance
- **Technical alerts:** Señales de indicadores técnicos

#### 3. **📊 ANÁLISIS EN VIVO**

- **Performance tracking:** Seguimiento de métricas en tiempo real
- **Drawdown monitoring:** Vigilancia continua de pérdidas
- **Correlation analysis:** Análisis de correlaciones entre posiciones
- **Market regime detection:** Identificación de cambios de mercado

---

### 🛠️ **COMPONENTES PRINCIPALES:**

#### **CELDA 1: Configuración del Live Monitor**

```python
LIVE_MONITOR_CONFIG = {
    'name': 'Live_Monitor_System',
    'version': '1.0',
    
    # Configuración de actualización
    'update_frequency': 5,           # Actualizar cada 5 segundos
    'alert_frequency': 30,           # Revisar alertas cada 30 segundos
    'risk_check_frequency': 10,      # Verificar riesgo cada 10 segundos
    'data_retention_hours': 24,      # Mantener datos de 24 horas
    
    # Configuración de alertas
    'email_alerts': True,
    'push_notifications': False,
    'sound_alerts': True,
    'max_alerts_per_hour': 10,       # Máximo 10 alertas por hora
    
    # Configuración de dashboard
    'dashboard_columns': 4,          # 4 columnas en dashboard
    'chart_history_hours': 6,        # 6 horas de historia en gráficos
    'auto_screenshot': False,        # Screenshots automáticos
    'theme': 'dark',                 # Tema visual
    
    # Configuración de riesgo
    'circuit_breaker_enabled': True,
    'max_drawdown_alert': 10.0,      # Alerta al 10% drawdown
    'daily_loss_alert': 5.0,         # Alerta al 5% pérdida diaria
    'position_size_alert': 20.0      # Alerta si posición > 20% portfolio
}
```

#### **CELDA 2: Clase LiveMonitor**

```python
class LiveMonitor:
    """Sistema de monitoreo en tiempo real para trading algorítmico"""
    
    def __init__(self, config):
        self.config = config
        self.is_monitoring = False
        self.start_time = None
        
        # Data streams
        self.price_stream = None
        self.position_stream = None
        self.alert_system = AlertSystem(config)
        
        # Tracking
        self.positions = {}
        self.price_history = defaultdict(list)
        self.alerts_sent = defaultdict(int)
        self.performance_metrics = {}
        
        # Threading
        self.monitor_thread = None
        self.stop_monitoring = threading.Event()
        
        # Dashboard widgets
        self.setup_dashboard()
        
    def start_monitoring(self):
        """Iniciar monitoreo en tiempo real"""
        
        if self.is_monitoring:
            print("⚠️ Monitoreo ya está activo")
            return
            
        self.is_monitoring = True
        self.start_time = datetime.now()
        self.stop_monitoring.clear()
        
        # Iniciar threads de monitoreo
        self.start_monitoring_threads()
        
        print("🚀 Monitoreo en tiempo real iniciado")
        print(f"📡 Frecuencia de actualización: {self.config['update_frequency']}s")
        
    def start_monitoring_threads(self):
        """Iniciar threads de monitoreo en background"""
        
        # Thread principal de monitoreo
        self.monitor_thread = threading.Thread(target=self.monitoring_loop)
        self.monitor_thread.daemon = True
        self.monitor_thread.start()
        
        # Thread de alertas
        self.alert_thread = threading.Thread(target=self.alert_loop)
        self.alert_thread.daemon = True
        self.alert_thread.start()
        
        # Thread de dashboard
        self.dashboard_thread = threading.Thread(target=self.dashboard_loop)
        self.dashboard_thread.daemon = True
        self.dashboard_thread.start()
    
    def monitoring_loop(self):
        """Loop principal de monitoreo"""
        
        while not self.stop_monitoring.is_set():
            try:
                # Obtener datos actuales
                current_data = self.get_current_market_data()
                
                # Actualizar posiciones
                self.update_positions(current_data)
                
                # Calcular métricas
                self.calculate_live_metrics()
                
                # Verificar alertas
                self.check_alerts(current_data)
                
                # Verificar circuit breakers
                self.check_circuit_breakers()
                
                # Esperar hasta próxima actualización
                time.sleep(self.config['update_frequency'])
                
            except Exception as e:
                self.log_error(f"Error en monitoring loop: {e}")
                time.sleep(30)  # Esperar 30s antes de reintentar
```

#### **CELDA 3: Dashboard Interactivo**

```python
class LiveDashboard:
    """Dashboard interactivo para monitoreo en tiempo real"""
    
    def __init__(self, monitor):
        self.monitor = monitor
        self.setup_widgets()
        self.create_layout()
        
    def setup_widgets(self):
        """Configurar widgets del dashboard"""
        
        # Header con información general
        self.header = widgets.HTML("""
        <div style='background: #2c3e50; padding: 10px; border-radius: 5px;'>
            <h2 style='color: white; margin: 0;'>📺 Live Trading Monitor</h2>
            <p style='color: #ecf0f1; margin: 5px 0 0 0;'>Monitoreo en tiempo real - Actualización automática</p>
        </div>
        """)
        
        # Panel de métricas principales
        self.metrics_panel = widgets.VBox([
            widgets.HTML("<h3>📊 Métricas en Vivo</h3>"),
            widgets.HTML("<div id='live-metrics'>Cargando...</div>")
        ])
        
        # Panel de posiciones
        self.positions_panel = widgets.VBox([
            widgets.HTML("<h3>💼 Posiciones Abiertas</h3>"),
            widgets.HTML("<div id='live-positions'>Sin posiciones</div>")
        ])
        
        # Panel de alertas
        self.alerts_panel = widgets.VBox([
            widgets.HTML("<h3>🚨 Alertas Recientes</h3>"),
            widgets.HTML("<div id='live-alerts'>Sin alertas</div>")
        ])
        
        # Controles
        self.start_button = widgets.Button(
            description='▶️ Iniciar Monitor',
            button_style='success',
            layout=widgets.Layout(width='150px')
        )
        
        self.stop_button = widgets.Button(
            description='⏹️ Detener Monitor', 
            button_style='danger',
            layout=widgets.Layout(width='150px')
        )
        
        self.refresh_button = widgets.Button(
            description='🔄 Actualizar',
            button_style='info',
            layout=widgets.Layout(width='150px')
        )
        
        # Eventos
        self.start_button.on_click(self.start_monitoring)
        self.stop_button.on_click(self.stop_monitoring)
        self.refresh_button.on_click(self.manual_refresh)
        
    def create_layout(self):
        """Crear layout del dashboard"""
        
        # Panel de controles
        controls = widgets.HBox([
            self.start_button,
            self.stop_button, 
            self.refresh_button
        ])
        
        # Panel principal
        main_panels = widgets.HBox([
            self.metrics_panel,
            self.positions_panel,
            self.alerts_panel
        ])
        
        # Layout completo
        self.dashboard = widgets.VBox([
            self.header,
            controls,
            widgets.HTML("<hr>"),
            main_panels
        ])
    
    def update_dashboard(self):
        """Actualizar contenido del dashboard"""
        
        # Actualizar métricas
        metrics_html = self.generate_metrics_html()
        self.metrics_panel.children[1].value = metrics_html
        
        # Actualizar posiciones  
        positions_html = self.generate_positions_html()
        self.positions_panel.children[1].value = positions_html
        
        # Actualizar alertas
        alerts_html = self.generate_alerts_html()
        self.alerts_panel.children[1].value = alerts_html
```

#### **CELDA 4: Sistema de Alertas**

```python
class AlertSystem:
    """Sistema avanzado de alertas para trading en vivo"""
    
    def __init__(self, config):
        self.config = config
        self.alert_rules = []
        self.alert_history = []
        self.rate_limits = defaultdict(int)
        
        # Configurar alertas predeterminadas
        self.setup_default_alerts()
        
    def setup_default_alerts(self):
        """Configurar alertas predeterminadas"""
        
        # Alerta de drawdown
        self.add_alert_rule({
            'name': 'Drawdown Alert',
            'condition': lambda metrics: metrics.get('current_drawdown', 0) > self.config['max_drawdown_alert'],
            'message': lambda metrics: f"🚨 Drawdown alto: {metrics['current_drawdown']:.2f}%",
            'priority': 'HIGH',
            'cooldown': 3600  # 1 hora entre alertas
        })
        
        # Alerta de pérdida diaria
        self.add_alert_rule({
            'name': 'Daily Loss Alert',
            'condition': lambda metrics: metrics.get('daily_pnl_pct', 0) < -self.config['daily_loss_alert'],
            'message': lambda metrics: f"⚠️ Pérdida diaria: {metrics['daily_pnl_pct']:.2f}%",
            'priority': 'MEDIUM',
            'cooldown': 1800  # 30 minutos entre alertas
        })
        
        # Alerta de posición grande
        self.add_alert_rule({
            'name': 'Large Position Alert',
            'condition': lambda pos: any(p.get('portfolio_pct', 0) > self.config['position_size_alert'] for p in pos.values()),
            'message': lambda pos: f"📈 Posición grande detectada",
            'priority': 'LOW',
            'cooldown': 900   # 15 minutos entre alertas
        })
    
    def check_alerts(self, current_data):
        """Verificar todas las reglas de alerta"""
        
        current_time = time.time()
        
        for rule in self.alert_rules:
            rule_name = rule['name']
            
            # Verificar rate limit
            if current_time - self.rate_limits[rule_name] < rule['cooldown']:
                continue
                
            # Evaluar condición
            try:
                if rule['condition'](current_data):
                    # Generar alerta
                    alert = {
                        'timestamp': datetime.now(),
                        'rule': rule_name,
                        'message': rule['message'](current_data),
                        'priority': rule['priority'],
                        'data': current_data
                    }
                    
                    self.send_alert(alert)
                    self.rate_limits[rule_name] = current_time
                    
            except Exception as e:
                print(f"Error evaluando regla {rule_name}: {e}")
    
    def send_alert(self, alert):
        """Enviar alerta usando múltiples canales"""
        
        # Agregar a historial
        self.alert_history.append(alert)
        
        # Imprimir en consola
        print(f"🚨 {alert['timestamp'].strftime('%H:%M:%S')} - {alert['message']}")
        
        # Email (si está configurado)
        if self.config['email_alerts']:
            self.send_email_alert(alert)
            
        # Push notification (si está configurado)
        if self.config['push_notifications']:
            self.send_push_notification(alert)
            
        # Sound alert (si está configurado)
        if self.config['sound_alerts']:
            self.play_alert_sound(alert['priority'])
```

---

### 🎓 **CONCEPTOS PARA ESTUDIANTES:**

#### **🔍 ¿Por qué necesitas monitoreo en tiempo real?**

**Analogía del Piloto Automático:**

- Un avión puede volar en piloto automático
- Pero el piloto siempre supervisa los instrumentos
- Está listo para tomar control si algo va mal
- Los sistemas automáticos alertan sobre problemas

**En Trading Algorítmico:**

- Tu estrategia puede operar automáticamente
- Pero necesitas supervisar que todo funcione bien
- Debes estar listo para intervenir si hay problemas
- El sistema de monitoreo te alerta sobre situaciones importantes

#### **🧠 Conceptos Técnicos Simplificados:**

**1. Threading (Hilos de Ejecución):**

```python
# Concepto: Múltiples tareas ejecutándose simultáneamente
main_thread = "Jupyter notebook principal"
monitor_thread = "Actualizando datos cada 5 segundos"
alert_thread = "Verificando alertas cada 30 segundos"
dashboard_thread = "Refrescando pantalla cada 10 segundos"

# Todos funcionan al mismo tiempo sin bloquearse
```

**2. Auto-Refresh (Actualización Automática):**

- **Polling:** Preguntar por datos nuevos periódicamente
- **Push notifications:** Servidor envía datos cuando hay cambios
- **Websockets:** Conexión continua para datos en tiempo real
- **Rate limiting:** Controlar frecuencia para no sobrecargar

**3. Circuit Breakers (Fusibles de Seguridad):**

```python
# Ejemplo de circuit breaker
if daily_loss > 5%:
    stop_all_trading()
    send_urgent_alert()
    
if drawdown > 15%:
    reduce_position_sizes(0.5)  # Reducir a la mitad
    
if correlation > 0.8:
    close_correlated_positions()
```

**4. Rate Limiting (Límite de Frecuencia):**

- Evitar spam de alertas repetitivas
- Una alerta por tipo cada X minutos
- Priorizar alertas más importantes
- Agrupar alertas similares

---

### 📚 **SECUENCIA DE APRENDIZAJE:**

#### **PASO 1: Configurar Dashboard**

```markdown
🎯 Objetivo: Familiarizarse con la interfaz
📝 Actividad: Personalizar layout y widgets
🔍 Observar: Qué información es más útil
❓ Preguntar: ¿Qué métricas debo priorizar?
```

#### **PASO 2: Configurar Alertas**

```markdown
🎯 Objetivo: Establecer sistema de notificaciones
📝 Actividad: Definir reglas de alerta personalizadas
🔍 Observar: Frecuencia y relevancia de alertas
❓ Preguntar: ¿Qué eventos requieren intervención inmediata?
```

#### **PASO 3: Monitoreo Activo**

```markdown
🎯 Objetivo: Supervisar operaciones en vivo
📝 Actividad: Monitorear sesión completa de trading
🔍 Observar: Patrones en performance y mercado
❓ Preguntar: ¿Cuándo debo intervenir manualmente?
```

---

### 🔧 **TIPOS DE MONITOREO:**

#### **1. Performance Monitoring (Monitoreo de Performance)**

```python
# Métricas clave en tiempo real
performance_metrics = {
    'current_pnl': +150.00,
    'daily_pnl': +75.50,
    'daily_return_pct': +0.75,
    'current_drawdown': -2.5,
    'max_drawdown': -8.2,
    'sharpe_ratio_live': 1.85,
    'win_rate_today': 66.7,
    'trades_today': 12
}
```

#### **2. Risk Monitoring (Monitoreo de Riesgo)**

```python
# Métricas de riesgo en vivo
risk_metrics = {
    'portfolio_heat': 4.2,         # % capital en riesgo
    'largest_position': 15.3,      # % mayor posición
    'correlation_avg': 0.35,       # Correlación promedio
    'leverage_ratio': 1.0,         # Apalancamiento
    'margin_used': 25.8,           # % margen utilizado
    'var_95': 2.1                  # Value at Risk 95%
}
```

#### **3. Market Monitoring (Monitoreo de Mercado)**

```python
# Condiciones de mercado en tiempo real
market_conditions = {
    'volatility_regime': 'Normal',  # Normal/High/Low
    'trend_direction': 'Sideways',  # Up/Down/Sideways
    'market_session': 'London',     # Tokyo/London/NY/Sydney
    'economic_events': ['NFP'],     # Eventos del día
    'correlation_breakdown': False  # ¿Correlaciones normales?
}
```

#### **4. Technical Monitoring (Monitoreo Técnico)**

```python
# Estado de sistemas técnicos
technical_status = {
    'data_feed_status': 'Connected',
    'latency_ms': 45,
    'orders_pending': 0,
    'api_rate_limit': '85%',
    'memory_usage': '12%',
    'cpu_usage': '8%',
    'disk_space': '78% free'
}
```

---

### 🚨 **TIPOS DE ALERTAS:**

#### **🔴 Alertas CRÍTICAS (Intervención Inmediata)**

```python
critical_alerts = [
    "Drawdown > 15% - DETENER TRADING",
    "Pérdida diaria > 10% - INTERVENIR",
    "Conexión API perdida - VERIFICAR",
    "Orden no ejecutada - REVISAR",
    "Margin call - REDUCIR POSICIONES"
]
```

#### **🟡 Alertas IMPORTANTES (Atención Requerida)**

```python
important_alerts = [
    "Drawdown > 10% - Monitorear cercanamente",
    "Posición > 20% portfolio - Considerar reducir",
    "5 pérdidas consecutivas - Revisar estrategia",
    "Volatilidad anormal - Ajustar parámetros",
    "Correlación alta entre posiciones"
]
```

#### **🟢 Alertas INFORMATIVAS (Solo Registro)**

```python
info_alerts = [
    "Nueva posición abierta",
    "Objetivo de ganancia alcanzado",
    "Trade cerrado automáticamente",
    "Indicador técnico activado",
    "Sesión de mercado iniciada"
]
```

---

### 🎯 **ENTREGABLES DEL WORKBOOK:**

Al completar este notebook tendrás:

✅ **Dashboard Funcional:**

- Monitoreo en tiempo real activo
- Actualización automática cada pocos segundos
- Visualización clara de métricas clave

✅ **Sistema de Alertas:**

- Notificaciones automáticas configuradas
- Múltiples canales de alerta (email, sound, push)
- Rate limiting para evitar spam

✅ **Monitoreo de Riesgo:**

- Circuit breakers activados
- Límites de drawdown configurados
- Controles de posición automáticos

✅ **Logging Completo:**

- Registro de todos los eventos
- Historial de alertas
- Data para análisis posterior

---

### 🚀 **PRÓXIMO PASO:**

Una vez completado NB06, estarás listo para:

- **NB07_ML_Optimizer:** Optimización avanzada con machine learning
- **Live Trading:** Operación con dinero real (si todo está validado)
- **Scaling Up:** Expandir a múltiples estrategias

---

### 💡 **TIPS PARA ESTUDIANTES:**

#### **🎯 Antes de Empezar:**

- Define claramente qué eventos requieren tu atención
- Configura métodos de alerta que realmente uses
- Establece límites conservadores al principio

#### **📝 Durante el Monitoreo:**

- No hagas cambios impulsivos por alertas menores
- Documenta todas las intervenciones manuales
- Mantén log de alertas falsas para ajustar

#### **🔍 Después de Cada Sesión:**

- Revisa historial de alertas
- Identifica alertas más útiles vs ruido
- Ajusta parámetros basado en experiencia

#### **❓ Preguntas para Evaluar:**

- ¿Las alertas me ayudan o me distraen?
- ¿Puedo alejarme de la pantalla con confianza?
- ¿El sistema detecta problemas reales?
- ¿Qué información adicional necesito?

---

### 📊 **CONFIGURACIÓN RECOMENDADA:**

```python
# Para principiantes
beginner_config = {
    'update_frequency': 10,          # Cada 10 segundos
    'max_drawdown_alert': 5.0,       # Alerta al 5%
    'daily_loss_alert': 2.0,         # Alerta al 2%
    'max_alerts_per_hour': 5,        # Máximo 5 alertas/hora
    'email_alerts': True,            # Sí email
    'sound_alerts': True             # Sí sonido
}

# Para traders experimentados  
advanced_config = {
    'update_frequency': 3,           # Cada 3 segundos
    'max_drawdown_alert': 12.0,      # Alerta al 12%
    'daily_loss_alert': 5.0,         # Alerta al 5%
    'max_alerts_per_hour': 15,       # Máximo 15 alertas/hora
    'email_alerts': False,           # No email
    'push_notifications': True       # Sí push notifications
}
```

**🎓 RECUERDA:** Un buen sistema de monitoreo te da paz mental. Debes poder confiar en que te alertará sobre problemas importantes mientras te permite enfocarte en otras tareas. ¡No te conviertas en esclavo de la pantalla!