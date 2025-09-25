# NB006 - OPTIMIZADOR ML
## 🤖 Workbook de Optimización con Machine Learning

### 📋 **¿QUÉ HACE ESTE NOTEBOOK?**

Este workbook es tu **laboratorio de inteligencia artificial** para trading - donde usas las técnicas más avanzadas de machine learning para encontrar los mejores parámetros y mejorar tu estrategia automáticamente. Es como tener un científico de datos trabajando 24/7 para optimizar tu sistema de trading.

### 🎯 **OBJETIVOS DEL WORKBOOK:**

#### 1. **🔬 OPTIMIZACIÓN AVANZADA**

- **Hyperparameter tuning:** Encontrar los mejores parámetros automáticamente
- **Feature engineering:** Crear nuevas variables predictivas
- **Model selection:** Elegir el mejor algoritmo para tu estrategia
- **Cross-validation:** Validación robusta para evitar overfitting

#### 2. **🧠 MACHINE LEARNING APLICADO**

- **Ensemble methods:** Combinar múltiples algoritmos
- **Optimization algorithms:** Optuna, Bayesian Optimization, Genetic Algorithms
- **Performance prediction:** Predecir performance futura de parámetros
- **Adaptive strategies:** Estrategias que se adaptan a condiciones cambiantes

#### 3. **📊 ANÁLISIS INTELIGENTE**

- **Pattern recognition:** Identificar patrones complejos en datos
- **Regime detection:** Detectar cambios en condiciones de mercado
- **Feature importance:** Identificar qué variables son más importantes
- **Robustness testing:** Probar robustez en diferentes escenarios

---

### 🛠️ **COMPONENTES PRINCIPALES:**

#### **CELDA 1: Configuración del ML Optimizer**

```python
ML_OPTIMIZER_CONFIG = {
    'name': 'ML_Strategy_Optimizer',
    'version': '3.0',    # NB006 Version
    
    # Configuración de optimización
    'optimization_method': 'optuna',        # 'optuna', 'bayesian', 'genetic'
    'n_trials': 1000,                       # Número de pruebas
    'optimization_timeout': 3600,           # 1 hora límite
    'n_jobs': -1,                          # Usar todos los cores
    
    # Configuración de validación
    'cv_method': 'time_series_split',       # Validación temporal
    'n_splits': 5,                         # 5 splits de validación
    'test_size': 0.2,                      # 20% para testing
    'gap_size': 30,                        # 30 días entre train/test
    
    # Métricas de optimización
    'primary_metric': 'sharpe_ratio',       # Métrica principal
    'secondary_metrics': [                  # Métricas secundarias
        'total_return',
        'max_drawdown', 
        'calmar_ratio',
        'win_rate'
    ],
    
    # Configuración ML
    'feature_engineering': True,            # Crear features automáticamente
    'feature_selection': True,              # Seleccionar mejores features
    'ensemble_methods': True,               # Usar ensemble de modelos
    'early_stopping': True,                 # Parar si no mejora
    
    # Configuración de resultados
    'save_all_trials': True,               # Guardar todos los intentos
    'plot_optimization': True,             # Crear gráficos automáticamente
    'export_best_params': True,            # Exportar mejores parámetros
    'generate_report': True                # Generar reporte completo
}
```

#### **CELDA 2: Clase MLOptimizer**

```python
class MLOptimizer:
    """Optimizador avanzado usando Machine Learning para estrategias de trading"""
    
    def __init__(self, config):
        self.config = config
        self.study = None
        self.best_params = None
        self.optimization_results = {}
        
        # Feature engineering
        self.feature_generator = FeatureGenerator()
        self.feature_selector = None
        
        # Modelos ML
        self.ensemble_models = []
        self.best_model = None
        
        # Validation
        self.cv_splitter = self.setup_cv_splitter()
        
        # Results tracking
        self.all_trials = []
        self.performance_history = []
        
    def optimize_strategy(self, strategy_class, data, param_space):
        """Optimizar estrategia usando ML"""
        
        print("🤖 Iniciando optimización con Machine Learning...")
        print(f"📊 Método: {self.config['optimization_method']}")
        print(f"🎯 Trials: {self.config['n_trials']}")
        print(f"⏱️ Timeout: {self.config['optimization_timeout']}s")
        
        # Preparar datos
        processed_data = self.prepare_data(data)
        
        # Feature engineering
        if self.config['feature_engineering']:
            processed_data = self.feature_generator.create_features(processed_data)
        
        # Feature selection
        if self.config['feature_selection']:
            processed_data = self.select_features(processed_data)
        
        # Configurar estudio de optimización
        self.setup_optimization_study()
        
        # Ejecutar optimización
        self.run_optimization(strategy_class, processed_data, param_space)
        
        # Analizar resultados
        self.analyze_results()
        
        # Generar reporte
        if self.config['generate_report']:
            self.generate_optimization_report()
        
        return self.best_params, self.optimization_results
    
    def objective_function(self, trial, strategy_class, data, param_space):
        """Función objetivo para optimización"""
        
        # Sugerir parámetros usando Optuna
        params = {}
        for param_name, param_range in param_space.items():
            if isinstance(param_range, tuple) and len(param_range) == 2:
                if isinstance(param_range[0], int):
                    params[param_name] = trial.suggest_int(param_name, param_range[0], param_range[1])
                else:
                    params[param_name] = trial.suggest_float(param_name, param_range[0], param_range[1])
            elif isinstance(param_range, list):
                params[param_name] = trial.suggest_categorical(param_name, param_range)
        
        # Validación cruzada temporal
        cv_scores = []
        
        for train_idx, test_idx in self.cv_splitter.split(data):
            train_data = data.iloc[train_idx]
            test_data = data.iloc[test_idx]
            
            # Crear y configurar estrategia
            strategy = strategy_class(params)
            
            # Ejecutar backtesting
            backtest_results = self.run_cv_backtest(strategy, train_data, test_data)
            
            # Calcular métrica objetivo
            score = self.calculate_objective_score(backtest_results)
            cv_scores.append(score)
        
        # Retornar score promedio de CV
        return np.mean(cv_scores)
```

#### **CELDA 3: Feature Engineering Automático**

```python
class FeatureGenerator:
    """Generador automático de features para estrategias de trading"""
    
    def __init__(self):
        self.generated_features = []
        
    def create_features(self, data):
        """Crear features automáticamente"""
        
        print("🔧 Generando features automáticamente...")
        
        enhanced_data = data.copy()
        
        # Technical indicators
        enhanced_data = self.add_technical_indicators(enhanced_data)
        
        # Time-based features
        enhanced_data = self.add_time_features(enhanced_data)
        
        # Statistical features
        enhanced_data = self.add_statistical_features(enhanced_data)
        
        # Interaction features
        enhanced_data = self.add_interaction_features(enhanced_data)
        
        # Lag features
        enhanced_data = self.add_lag_features(enhanced_data)
        
        print(f"✅ {len(self.generated_features)} features generados")
        
        return enhanced_data
    
    def add_technical_indicators(self, data):
        """Agregar indicadores técnicos avanzados"""
        
        # RSI en múltiples períodos
        for period in [7, 14, 21, 28]:
            col_name = f'rsi_{period}'
            data[col_name] = ta.momentum.RSIIndicator(data['close'], window=period).rsi()
            self.generated_features.append(col_name)
        
        # MACD con diferentes configuraciones
        for fast, slow, signal in [(12, 26, 9), (8, 21, 5), (19, 39, 9)]:
            macd = ta.trend.MACD(data['close'], window_fast=fast, window_slow=slow, window_sign=signal)
            col_name = f'macd_{fast}_{slow}_{signal}'
            data[col_name] = macd.macd()
            self.generated_features.append(col_name)
        
        # Bollinger Bands
        for period, std in [(20, 2), (10, 1.5), (30, 2.5)]:
            bb = ta.volatility.BollingerBands(data['close'], window=period, window_dev=std)
            data[f'bb_upper_{period}_{std}'] = bb.bollinger_hband()
            data[f'bb_lower_{period}_{std}'] = bb.bollinger_lband()
            data[f'bb_width_{period}_{std}'] = bb.bollinger_wband()
            
        return data
    
    def add_statistical_features(self, data):
        """Agregar features estadísticos"""
        
        # Rolling statistics
        for window in [5, 10, 20, 50]:
            data[f'returns_mean_{window}'] = data['close'].pct_change().rolling(window).mean()
            data[f'returns_std_{window}'] = data['close'].pct_change().rolling(window).std()
            data[f'volume_mean_{window}'] = data['volume'].rolling(window).mean()
            
        # Z-scores
        for window in [20, 50]:
            returns = data['close'].pct_change()
            rolling_mean = returns.rolling(window).mean()
            rolling_std = returns.rolling(window).std()
            data[f'zscore_{window}'] = (returns - rolling_mean) / rolling_std
            
        return data
```

#### **CELDA 4: Ensemble Methods**

```python
class EnsembleOptimizer:
    """Optimizador que combina múltiples algoritmos ML"""
    
    def __init__(self, config):
        self.config = config
        self.models = {
            'random_forest': RandomForestRegressor(n_estimators=100, random_state=42),
            'gradient_boosting': GradientBoostingRegressor(n_estimators=100, random_state=42),
            'xgboost': XGBRegressor(n_estimators=100, random_state=42),
            'lightgbm': LGBMRegressor(n_estimators=100, random_state=42)
        }
        self.ensemble_weights = {}
        
    def optimize_ensemble(self, X, y, param_spaces):
        """Optimizar ensemble de modelos"""
        
        print("🤖 Optimizando ensemble de modelos ML...")
        
        # Optimizar cada modelo individualmente
        optimized_models = {}
        for model_name, model in self.models.items():
            print(f"📊 Optimizando {model_name}...")
            
            study = optuna.create_study(direction='maximize')
            study.optimize(
                lambda trial: self.optimize_single_model(trial, model, X, y, param_spaces[model_name]),
                n_trials=200
            )
            
            optimized_models[model_name] = {
                'model': model,
                'best_params': study.best_params,
                'best_score': study.best_value
            }
        
        # Encontrar pesos óptimos para ensemble
        self.optimize_ensemble_weights(optimized_models, X, y)
        
        return optimized_models
    
    def predict_ensemble(self, X):
        """Hacer predicción usando ensemble"""
        
        predictions = {}
        for model_name, model_info in self.optimized_models.items():
            model = model_info['model']
            predictions[model_name] = model.predict(X)
        
        # Combinar predicciones usando pesos optimizados
        ensemble_prediction = np.zeros(len(X))
        for model_name, weight in self.ensemble_weights.items():
            ensemble_prediction += weight * predictions[model_name]
        
        return ensemble_prediction
```

---

### 🎓 **CONCEPTOS PARA ESTUDIANTES:**

#### **🔍 ¿Por qué usar Machine Learning en trading?**

**Analogía del Experto en Reconocimiento de Patrones:**

- Un detective experto puede ver patrones que otros no ven
- Analiza miles de casos para identificar tendencias
- Mejora con experiencia y nueva información
- Puede predecir comportamientos basado en patrones históricos

**En Trading Algorítmico:**

- ML puede encontrar patrones complejos en datos de mercado
- Analiza miles de combinaciones de parámetros automáticamente
- Se adapta a nuevas condiciones de mercado
- Puede predecir qué configuraciones funcionarán mejor

#### **🧠 Conceptos Técnicos Simplificados:**

**1. Hyperparameter Optimization:**

```python
# En lugar de probar manualmente:
rsi_period = 14      # ¿Será el mejor?
rsi_oversold = 30    # ¿Y este?
rsi_overbought = 70  # ¿Y este?

# ML prueba automáticamente:
rsi_period = [10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20]
rsi_oversold = [20, 25, 30, 35, 40]
rsi_overbought = [60, 65, 70, 75, 80]
# = 11 × 5 × 5 = 275 combinaciones automáticamente
```

**2. Cross-Validation Temporal:**

```python
# Validación tradicional (INCORRECTO para series temporales)
train = data[:800]    # Primeros 800 días
test = data[800:]     # Últimos 200 días

# Validación temporal (CORRECTO)
split_1: train[0:200], test[200:400]
split_2: train[0:400], test[400:600]  
split_3: train[0:600], test[600:800]
split_4: train[0:800], test[800:1000]
# Siempre entrenar con pasado, probar con futuro
```

**3. Feature Engineering:**

- **Raw features:** Datos originales (OHLCV)
- **Derived features:** Indicadores técnicos (RSI, MACD)
- **Interaction features:** Combinaciones (RSI × Volume)
- **Lag features:** Valores pasados (RSI de ayer)

**4. Ensemble Methods:**

```python
# En lugar de un modelo:
best_model = RandomForest()

# Usar múltiples modelos:
ensemble = {
    'random_forest': 0.3,    # 30% peso
    'xgboost': 0.4,          # 40% peso  
    'lightgbm': 0.3          # 30% peso
}
# Predicción final = promedio ponderado
```

---

### 📚 **SECUENCIA DE APRENDIZAJE:**

#### **PASO 1: Optimización Básica**

```markdown
🎯 Objetivo: Entender hyperparameter tuning
📝 Actividad: Optimizar 2-3 parámetros simples
🔍 Observar: Cómo mejora la performance
❓ Preguntar: ¿Qué parámetros son más sensibles?
```

#### **PASO 2: Feature Engineering**

```markdown
🎯 Objetivo: Crear nuevas variables predictivas
📝 Actividad: Generar features automáticamente
🔍 Observar: Cuáles features son más importantes
❓ Preguntar: ¿Por qué estas features ayudan?
```

#### **PASO 3: Ensemble Optimization**

```markdown
🎯 Objetivo: Combinar múltiples algoritmos
📝 Actividad: Optimizar ensemble de modelos
🔍 Observar: Performance vs modelos individuales
❓ Preguntar: ¿Cuándo el ensemble es mejor?
```

---

### 🔧 **ALGORITMOS DE OPTIMIZACIÓN:**

#### **1. Optuna (Recomendado para principiantes)**

```python
# Tree-structured Parzen Estimator (TPE)
def optimize_with_optuna(objective, param_space, n_trials=1000):
    study = optuna.create_study(direction='maximize')
    study.optimize(objective, n_trials=n_trials)
    return study.best_params, study.best_value
```

**Ventajas:**
- Fácil de usar
- Muy eficiente
- Buena documentación
- Visualizaciones automáticas

#### **2. Bayesian Optimization (Para usuarios avanzados)**

```python
# Gaussian Process optimization
def optimize_with_bayes(objective, param_space, n_calls=200):
    result = gp_minimize(
        func=objective,
        dimensions=param_space,
        n_calls=n_calls,
        acq_func='EI'  # Expected Improvement
    )
    return result.x, result.fun
```

**Ventajas:**
- Muy eficiente con pocos trials
- Buen balance exploration/exploitation
- Incertidumbre cuantificada

#### **3. Genetic Algorithms (Para espacios complejos)**

```python
# Evolutionary optimization
def optimize_with_genetic(objective, param_space, generations=50):
    ga = GeneticAlgorithm(
        population_size=100,
        mutation_rate=0.1,
        crossover_rate=0.8
    )
    return ga.evolve(objective, param_space, generations)
```

**Ventajas:**
- Bueno para espacios no convexos
- Puede escapar mínimos locales
- Robusto a ruido

---

### 🚨 **PELIGROS DEL OVERFITTING:**

#### **⚠️ Señales de Overfitting:**

```python
# RED FLAGS
overfitting_signals = {
    'perfect_backtest': "Win rate 95%+ (imposible en realidad)",
    'too_many_params': "Optimizando >10 parámetros",
    'no_validation': "Solo probando en un período",
    'curve_fitting': "Performance perfecta en train, terrible en test",
    'too_specific': "Reglas muy específicas para eventos únicos"
}
```

#### **✅ Cómo Evitar Overfitting:**

```python
# MEJORES PRÁCTICAS
anti_overfitting = {
    'walk_forward': "Validación walk-forward",
    'out_of_sample': "Siempre guardar datos out-of-sample",
    'simple_models': "Preferir modelos simples",
    'regularization': "Usar regularización en ML",
    'early_stopping': "Parar cuando no mejora",
    'multiple_periods': "Probar en múltiples períodos",
    'robustness_tests': "Probar con diferentes mercados"
}
```

---

### 🎯 **ENTREGABLES DEL WORKBOOK:**

Al completar este notebook tendrás:

✅ **Parámetros Optimizados:**

- Configuración óptima encontrada automáticamente
- Múltiples métricas evaluadas y balanceadas
- Validación robusta temporal

✅ **Features Engineered:**

- Nuevas variables predictivas creadas
- Feature importance analysis
- Selección automática de mejores features

✅ **Modelo Ensemble:**

- Combinación de múltiples algoritmos ML
- Pesos optimizados automáticamente
- Performance superior a modelos individuales

✅ **Reporte Completo:**

- Análisis detallado de optimización
- Gráficos de convergencia y performance
- Recomendaciones para implementación

---

### 🚀 **PRÓXIMO PASO:**

Una vez completado NB006, habrás completado todo el framework:

- **Implementación en producción:** Deploy de la estrategia optimizada
- **Monitoreo continuo:** Seguimiento de performance
- **Re-optimización periódica:** Actualizar parámetros regularmente

---

### 💡 **TIPS PARA ESTUDIANTES:**

#### **🎯 Antes de Empezar:**

- Asegúrate de que tu estrategia base funciona bien
- Define claramente qué métricas quieres optimizar
- Ten paciencia - la optimización puede tomar horas

#### **📝 Durante la Optimización:**

- No optimices más de 5-7 parámetros simultáneamente
- Usa validación temporal estricta
- Guarda todos los resultados para análisis posterior

#### **🔍 Después de Optimizar:**

- Valida resultados en datos completamente nuevos
- Compara con estrategia original
- Implementa gradualmente, no todo de una vez

#### **❓ Preguntas Críticas:**

- ¿Los resultados son realistas?
- ¿La mejora es estadísticamente significativa?
- ¿Los parámetros optimizados tienen sentido lógico?
- ¿La estrategia sigue siendo simple y entendible?

---

### 📊 **MÉTRICAS DE OPTIMIZACIÓN:**

```python
# Métricas balanceadas para optimización
optimization_metrics = {
    'primary': 'sharpe_ratio',           # Metric principal
    'constraints': {
        'min_trades': 50,                # Mínimo 50 trades
        'max_drawdown': 20.0,            # Máximo 20% drawdown
        'min_win_rate': 45.0             # Mínimo 45% win rate
    },
    'penalties': {
        'too_few_trades': -10.0,         # Penalizar pocas operaciones
        'excessive_drawdown': -5.0,      # Penalizar drawdown alto
        'parameter_instability': -2.0    # Penalizar parámetros inestables
    }
}
```

### 📊 **CONFIGURACIÓN RECOMENDADA:**

```python
# Para principiantes
beginner_optimization = {
    'n_trials': 500,                     # 500 pruebas
    'max_params': 3,                     # Máximo 3 parámetros
    'cv_splits': 3,                      # 3 splits de validación
    'feature_engineering': False,       # Sin feature engineering
    'ensemble_methods': False           # Sin ensemble
}

# Para usuarios avanzados
advanced_optimization = {
    'n_trials': 2000,                    # 2000 pruebas
    'max_params': 7,                     # Máximo 7 parámetros
    'cv_splits': 5,                      # 5 splits de validación
    'feature_engineering': True,        # Con feature engineering
    'ensemble_methods': True            # Con ensemble
}
```

**🎓 RECUERDA:** Machine Learning es una herramienta poderosa, pero no es magia. Los mejores resultados vienen de combinar buena intuición de trading con técnicas ML robustas. ¡No dejes que la complejidad te haga perder de vista los fundamentos!