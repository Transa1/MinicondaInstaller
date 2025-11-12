# Instalación de Miniconda  

## 1. Windows – Instalación gráfica  
Sigue estos pasos para instalar Miniconda en Windows usando el instalador gráfico.  
1. Visita el sitio oficial de descarga de Miniconda y elige el instalador para Windows. ([anaconda.com](https://www.anaconda.com/docs/getting-started/miniconda/install))  
2. (Opcional pero recomendado) Verifica la integridad del instalador mediante SHA‑256:  
   ```powershell
   Get‑FileHash <RUTA_DEL_ARCHIVO> ‑Algorithm SHA256
   ```  
   Luego compara con el valor oficial que aparece en el repositorio.  
3. Abre la carpeta “Descargas” (o la carpeta donde hayas guardado el instalador) y haz doble‑clic en el archivo descargado para ejecutarlo.  
   > Evita ejecutarlo desde la carpeta “Favoritos” (Favorites) para reducir problemas de permisos.  
4. Lee y acepta el Acuerdo de Licencia.  
5. Selecciona el tipo de instalación:  
   - “Just Me (Recomendado)” – sólo el usuario actual.  
   - “All Users” – todos los usuarios del equipo (requiere privilegios de administrador).  
6. Elige la carpeta de destino para la instalación. Es recomendable que la ruta **no** contenga espacios ni caracteres especiales.  
7. En las opciones de personalización:  
   - “Create shortcuts” – por defecto activado.  
   - “Add Miniconda3 to my PATH environment variable” – **recomendado** para facilitar el uso de `conda` desde cualquier terminal de Windows.  
   - “Register Miniconda3 as my default Python 3.x” – por defecto activado.  
8. Haz clic en **Install** y espera a que finalice la instalación.  
9. Haz clic en **Finish**. Luego abre la aplicación **Anaconda Prompt** o PowerShell y prueba los siguientes comandos:  
    ```bash
    conda list
    conda --version
    ```  

---

## 2. macOS (Apple Silicon) – Instalación vía CLI  
Para macOS con chip Apple Silicon (M1/M2…), puedes usar el instalador en línea de comandos:  

1. Abre la **Terminal** y descarga el instalador más reciente con el siguiente comando:  
   ```bash
   curl -O https://repo.anaconda.com/miniconda/Miniconda3-latest-MacOSX-arm64.sh
   ```  
2. (Opcional) Verifica la integridad del instalador con SHA‑256:  
   ```bash
   shasum -a 256 Miniconda3-latest-MacOSX-arm64.sh
   ```  
   Luego compara con el valor oficial publicado en el sitio de Anaconda.  
3. Ejecuta el instalador:  
   ```bash
   bash Miniconda3-latest-MacOSX-arm64.sh
   ```  
4. Durante la instalación se te pedirá:  
   - Aceptar la licencia (escribe `yes` cuando lo solicite).  
   - Confirmar la ubicación de instalación (por defecto en `~/miniconda3`).  
   - Permitir que el instalador inicialice Miniconda (responde `yes` cuando pregunte “Do you wish the installer to initialize Miniconda3?”).  
5. Cuando la instalación finalice, **reinicia la terminal** o ejecuta manualmente:  
   ```bash
   source ~/.bashrc
   ```  
   o si usas Zsh (la shell predeterminada en macOS):  
   ```bash
   source ~/.zshrc
   ```  
6. Verifica la instalación ejecutando:  
   ```bash
   conda list
   conda --version
   ```  
7. Si no ves `(base)` al inicio de tu prompt, puedes inicializar conda manualmente y configurarla para que se active automáticamente al abrir la terminal:  
   ```bash
   conda init zsh
   conda config --set auto_activate_base true
   source ~/.zshrc
   ```  
   A partir de ahora, cada vez que abras la terminal, aparecerá `(base)` indicando que el entorno base de Miniconda está activo.  

---

## Notas adicionales  
- En Windows, agregar Miniconda al PATH facilita su uso desde PowerShell o CMD.  
- En macOS, si no deseas que `(base)` se active automáticamente al abrir la terminal, puedes desactivarlo con:  
  ```bash
  conda config --set auto_activate_base false
  ```  
- Es recomendable mantener Miniconda actualizado:  
  ```bash
  conda update conda
  ```  

---

## Conclusión  
Siguiendo estos pasos podrás instalar Miniconda tanto en Windows (modo gráfico) como en macOS para Apple Silicon (vía CLI).  
Una vez instalado, podrás administrar entornos y paquetes de Python de forma aislada usando `conda`.  
