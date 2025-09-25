# NB00 - CONFIGURACIÓN Y SETUP DEL FRAMEWORK
## 🚀 Workbook de Configuración Inicial

### 📋 **¿QUÉ HACE ESTE NOTEBOOK?**

Este es el **punto de partida** de todo el framework de trading algorítmico. Es como preparar la cocina antes de cocinar - necesitas tener todos los ingredientes, utensilios y el espacio de trabajo listo.

### 🎯 **OBJETIVOS DEL WORKBOOK:**

#### 1. **⚙️ CONFIGURACIÓN DEL ENTORNO**
- **Instalar librerías:** Todas las herramientas de Python necesarias
- **Verificar versiones:** Asegurar compatibilidad entre componentes
- **Configurar rutas:** Establecer dónde se guardarán los datos y resultados
- **Variables de entorno:** Configurar API keys y credenciales de forma segura

#### 2. **🔧 PREPARACIÓN DEL WORKSPACE**
- **Crear directorios:** Estructura de carpetas organizada
- **Configurar logs:** Sistema de registro de actividades
- **Validar conexiones:** Probar que todo está conectado correctamente
- **Setup de seguridad:** Configuración de credenciales y permisos

#### 3. **✅ VERIFICACIÓN DEL SISTEMA**
- **Health check:** Verificar que todos los componentes funcionan
- **Diagnóstico:** Identificar problemas antes de empezar
- **Reporte de estado:** Dashboard de estado del sistema
- **Troubleshooting:** Guías para resolver problemas comunes

---

### 🛠️ **COMPONENTES PRINCIPALES:**

#### **CELDA 1: Instalación y Verificación**
```python
# Instalación automática de dependencias
pip install pandas numpy matplotlib seaborn
pip install yfinance ta-lib plotly jupyter
pip install scikit-learn lightgbm optuna
```

#### **CELDA 2: Configuración de Rutas**
```python
# Estructura de directorios del proyecto
project_root/
├── notebooks/          # Todos los workbooks
├── data/              # Datos descargados
├── results/           # Resultados de backtesting
├── logs/              # Registros del sistema
└── config/            # Archivos de configuración
```

#### **CELDA 3: Variables de Entorno**
```python
# Configuración segura de API keys
IG_USERNAME = "tu_usuario"
IG_PASSWORD = "tu_contraseña" 
IG_API_KEY = "tu_api_key"
DEMO_MODE = True  # Empezar en modo demo
```

#### **CELDA 4: Verificación del Sistema**
```python
# Health check automático
✅ Python 3.9+ instalado
✅ Todas las librerías disponibles
✅ Conexión a internet funcionando
✅ APIs accesibles
✅ Permisos de escritura OK
```

---

### 🎓 **CONCEPTOS PARA ESTUDIANTES:**

#### **🔍 ¿Por qué es importante el Setup?**

**Analogía del Chef:**
- Un chef profesional antes de cocinar prepara su "mise en place" (todo en su lugar)
- Verifica que tiene todos los ingredientes
- Asegura que sus herramientas funcionen
- Organiza su espacio de trabajo

**En Trading Algorítmico:**
- Verificamos que Python tiene todas las "herramientas" (librerías)
- Configuramos dónde se guardarán los "ingredientes" (datos)
- Probamos la "conexión con el mercado" (APIs)
- Organizamos el "espacio de trabajo" (directorios)

#### **🧠 Conceptos Técnicos Simplificados:**

**1. Librerías de Python:**
- **pandas:** Para manejar datos como Excel pero más poderoso
- **numpy:** Para cálculos matemáticos rápidos
- **matplotlib/seaborn:** Para crear gráficos y visualizaciones
- **ta-lib:** Calculadora de indicadores técnicos (RSI, MACD, etc.)

**2. API Keys:**
- Son como "llaves digitales" para acceder a datos del mercado
- IG Markets nos da datos en tiempo real
- Las guardamos de forma segura (nunca en el código)

**3. Directorios:**
- **data/:** Como un archivo donde guardas documentos importantes
- **results/:** Como una carpeta de "trabajos terminados"
- **logs/:** Como un diario de todo lo que pasa

---

### 📚 **SECUENCIA DE APRENDIZAJE:**

#### **PASO 1: Ejecutar y Observar**
```markdown
🎯 Objetivo: Entender qué hace cada celda
📝 Actividad: Ejecutar una celda a la vez
🔍 Observar: Los mensajes y resultados
❓ Preguntar: ¿Qué significa cada mensaje?
```

#### **PASO 2: Experimentar**
```markdown
🎯 Objetivo: Cambiar configuraciones básicas
📝 Actividad: Modificar rutas o nombres
🔍 Observar: Cómo afecta al sistema
❓ Preguntar: ¿Qué pasa si cambio esto?
```

#### **PASO 3: Solucionar Problemas**
```markdown
🎯 Objetivo: Aprender troubleshooting
📝 Actividad: Simular problemas comunes
🔍 Observar: Mensajes de error
❓ Preguntar: ¿Cómo se soluciona?
```

---

### 🔧 **TROUBLESHOOTING COMÚN:**

#### **❌ Error: "ModuleNotFoundError"**
```bash
# Solución: Instalar la librería faltante
pip install nombre_de_libreria
```

#### **❌ Error: "Permission Denied"**
```bash
# Solución: Verificar permisos de carpeta
chmod 755 /ruta/del/proyecto
```

#### **❌ Error: "API Connection Failed"**
```python
# Solución: Verificar credenciales
print("Verificando conexión...")
test_connection()
```

---

### 🎯 **ENTREGABLES DEL WORKBOOK:**

Al completar este notebook tendrás:

✅ **Sistema Configurado:**
- Todas las librerías instaladas
- Directorios creados y organizados
- Variables de entorno configuradas

✅ **Verificación Completa:**
- Health check exitoso
- Conexiones probadas
- Sistema listo para usar

✅ **Documentación:**
- Log de instalación
- Reporte de configuración
- Guía de troubleshooting

---

### 🚀 **PRÓXIMO PASO:**

Una vez completado NB00, estarás listo para:
- **NB01_Data_Connector:** Conectar y descargar datos del mercado
- El sistema estará preparado para recibir datos
- Todas las herramientas estarán disponibles

---

### 💡 **TIPS PARA ESTUDIANTES:**

#### **🎯 Antes de Empezar:**
- Lee toda la documentación primero
- Prepara tus credenciales de IG Markets
- Asegúrate de tener conexión estable a internet

#### **📝 Durante la Ejecución:**
- Ejecuta una celda a la vez
- Lee todos los mensajes
- Anota cualquier error o duda

#### **🔍 Después de Completar:**
- Verifica que todo funciona
- Guarda una copia de tu configuración
- Toma nota de tu setup para futuras referencias

#### **❓ Si Tienes Problemas:**
- Lee los mensajes de error completos
- Busca en la sección de troubleshooting
- Pregunta específicamente qué error tienes

---

**🎓 RECUERDA:** Este notebook es la **base** de todo el framework. Si no funciona correctamente aquí, los demás notebooks tendrán problemas. ¡Tómate el tiempo necesario para que quede perfecto!