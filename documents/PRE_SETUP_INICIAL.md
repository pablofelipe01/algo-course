# 🚀 PRE-SETUP INICIAL - CURSO TRADING ALGORÍTMICO
## Preparación del Entorno de Desarrollo

---

## ⚠️ **IMPORTANTE: LEE ESTO PRIMERO**

**ANTES de abrir cualquier notebook**, debes ejecutar estos comandos para preparar tu entorno de desarrollo. Este proceso solo se hace **UNA VEZ** al inicio del curso.

---

## 🔧 **PASO 1: VERIFICAR PYTHON**

Primero, verifica que tienes Python instalado en tu sistema:

```bash
python3 --version
```

**✅ Resultado esperado:**
```
Python 3.9.6
```
*(o cualquier versión 3.9+ o superior)*

**❌ Si no tienes Python instalado:**
- **macOS:** Instala desde [python.org](https://www.python.org/downloads/) o usa `brew install python3`
- **Windows:** Descarga desde [python.org](https://www.python.org/downloads/)
- **Linux:** `sudo apt install python3` (Ubuntu/Debian) o `sudo yum install python3` (CentOS/RHEL)

---

## 🏠 **PASO 2: CREAR ENTORNO VIRTUAL**

Los entornos virtuales mantienen las librerías de nuestro proyecto separadas del sistema global:

```bash
python3 -m venv trading_env
```

**📝 Explicación:**
- `python3 -m venv`: Comando para crear entorno virtual
- `trading_env`: Nombre de nuestro entorno (puedes cambiarlo si quieres)

**✅ Esto creará una carpeta llamada `trading_env` en tu directorio actual**

---

## ⚡ **PASO 3: ACTIVAR ENTORNO VIRTUAL**

**🍎 En macOS/Linux:**
```bash
source trading_env/bin/activate
```

**🪟 En Windows (Command Prompt):**
```cmd
trading_env\Scripts\activate
```

**🪟 En Windows (PowerShell):**
```powershell
trading_env\Scripts\Activate.ps1
```

**✅ Sabrás que está activo cuando veas:**
```bash
(trading_env) tu_usuario@tu_computadora:~/ruta/del/proyecto$
```

**💡 Nota:** El `(trading_env)` al inicio indica que el entorno está activo.

---

## ✔️ **PASO 4: VERIFICAR ENTORNO**

Confirma que estás usando el Python del entorno virtual:

```bash
which python && python --version
```

**✅ Resultado esperado:**
```
/ruta/a/tu/proyecto/trading_env/bin/python
Python 3.9.6
```

**❌ Si ves algo como `/usr/bin/python`:** El entorno no está activado correctamente. Repite el Paso 3.

---

## 📁 **PASO 5: CREAR ESTRUCTURA DE CARPETAS**

Crea la estructura organizada del proyecto:

```bash
mkdir -p config data/raw data/processed data/signals results/backtests results/paper results/live logs
```

**📝 Explicación de carpetas:**

```
📦 Tu Proyecto/
├── 📂 config/              # Archivos de configuración
├── 📂 data/                # Todos los datos
│   ├── 📂 raw/            # Datos originales descargados
│   ├── 📂 processed/      # Datos procesados/limpios
│   └── 📂 signals/        # Señales de trading generadas
├── 📂 results/             # Resultados de análisis
│   ├── 📂 backtests/      # Resultados de backtesting
│   ├── 📂 monitoring/     # Resultados de monitoreo
│   └── 📂 live/           # Resultados de trading en vivo
├── 📂 logs/                # Archivos de registro del sistema
├── 📂 notebooks/           # Nuestros Jupyter notebooks
└── 📂 trading_env/         # Entorno virtual (no tocar)
```

---

## 🎯 **VERIFICACIÓN FINAL**

Ejecuta este comando para ver la estructura creada:

```bash
ls -la
```

**✅ Deberías ver algo así:**
```
total 0
drwxr-xr-x  8 usuario  staff   256 Sep 23 10:30 .
drwxr-xr-x  3 usuario  staff    96 Sep 23 10:25 ..
drwxr-xr-x  3 usuario  staff    96 Sep 23 10:30 config
drwxr-xr-x  5 usuario  staff   160 Sep 23 10:30 data
drwxr-xr-x  3 usuario  staff    96 Sep 23 10:30 logs
drwxr-xr-x  8 usuario  staff   256 Sep 23 10:28 notebooks
drwxr-xr-x  5 usuario  staff   160 Sep 23 10:30 results
drwxr-xr-x  6 usuario  staff   192 Sep 23 10:29 trading_env
```

---

## 🚨 **COMANDOS IMPORTANTES PARA RECORDAR**

### **Activar entorno (cada vez que abras una nueva terminal):**
```bash
# macOS/Linux
source trading_env/bin/activate

# Windows
trading_env\Scripts\activate
```

### **Desactivar entorno (cuando termines de trabajar):**
```bash
deactivate
```

### **Verificar que el entorno está activo:**
```bash
which python
```

---

## 🎓 **¿QUÉ SIGUE?**

✅ **Una vez completados estos pasos, puedes proceder a:**

1. **📖 Leer:** `WORKBOOK_NB00_Setup.md` para entender la configuración detallada
2. **📓 Abrir:** `notebooks/NB00_Setup.ipynb` en Jupyter
3. **📚 Continuar:** Con el resto del curso

---

## 🆘 **PROBLEMAS COMUNES**

### **❌ "python3: command not found"**
**Solución:** Instala Python desde [python.org](https://www.python.org/downloads/)

### **❌ "No module named venv"**
**Solución:** 
```bash
# Ubuntu/Debian
sudo apt install python3-venv

# macOS con Homebrew
brew install python3
```

### **❌ El entorno no se activa**
**Verificaciones:**
1. ¿Estás en el directorio correcto?
2. ¿Existe la carpeta `trading_env`?
3. ¿Usaste el comando correcto para tu sistema operativo?

### **❌ "Permission denied" en Windows PowerShell**
**Solución:**
```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

---

## 💡 **CONSEJOS PRO**

1. **📌 Siempre activa el entorno** antes de trabajar con los notebooks
2. **🔄 Usa `deactivate`** cuando termines para mantener tu sistema limpio
3. **📂 Mantén organizadas las carpetas** según la estructura creada
4. **💾 Haz backup** de tu trabajo regularmente

---

## 🎉 **¡LISTO PARA EMPEZAR!**

Si completaste todos estos pasos exitosamente, **¡felicitaciones!** 

Tu entorno de desarrollo está preparado para el **Curso de Trading Algorítmico Cuantitativo**.

**Próximo paso:** Abre `WORKBOOK_NB00_Setup.md` y continúa con la configuración detallada.

---

**🚨 RECUERDA:** Este pre-setup se hace **UNA SOLA VEZ** al inicio. Los notebooks asumen que ya tienes este entorno configurado.

---

*Happy Trading! 📈🤖*