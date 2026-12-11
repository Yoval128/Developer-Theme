# Developer Theme – Oh My Posh

Tema personalizado de Oh My Posh diseñado para un entorno de desarrollo de software.

### Características

- Prompt minimalista enfocado en el desarrollo.
- Visualización del directorio actual con icono de carpeta.
- Integración con Git: rama actual y estado de los cambios.
- Detección automática de proyectos.
- Información del entorno de ejecución y del proyecto.
- Interfaz limpia, compacta y organizada por colores.
- Configuración personalizada mediante JSON.
- Control de versiones con Git.

### Tecnologías

- PowerShell
- Oh My Posh
- Git
- Nerd Fonts

### Configuración

`oh-my-posh/developer.omp.json`

### Fuente

Ubuntu Nerd Font Mono

### Instalación

1. Instala [Oh My Posh](https://ohmyposh.dev/).

2. Instala Ubuntu Nerd Font Mono.

3. Instala el módulo Terminal-Icons:

   ```powershell
   Install-Module -Name Terminal-Icons -Repository PSGallery -Scope CurrentUser
   ```

4. Clona este repositorio:

   ```powershell
   https://github.com/Yoval128/Developer-Theme.git
   ```

5. Copia la configuración al directorio de temas de Oh My Posh:

   ```powershell
   New-Item -ItemType Directory -Force "$HOME\.poshthemes"

   Copy-Item ".\oh-my-posh\developer.omp.json" "$HOME\.poshthemes\developer.omp.json"
   ```

6. Agrega las siguientes líneas al perfil de PowerShell (`$PROFILE`):

   ```powershell
   Import-Module -Name Terminal-Icons

   oh-my-posh init pwsh --config "$HOME\.poshthemes\developer.omp.json" | Invoke-Expression
   ```

7. Reinicia PowerShell o recarga el perfil para aplicar los cambios:

   ```powershell
   . $PROFILE
   ```

### Filosofía

Mantener una terminal limpia, informativa y enfocada en el desarrollo, mostrando únicamente la información relevante del proyecto.

### Mantener actualizado el tema

La versión del repositorio es la configuración principal. El directorio `.poshthemes` contiene una copia utilizada por Oh My Posh.

Cada vez que modifiques el tema desde el repositorio, sincroniza la configuración:

```powershell
Copy-Item ".\oh-my-posh\developer.omp.json" "$HOME\.poshthemes\developer.omp.json" -Force
```

Recarga el perfil de PowerShell para aplicar los cambios:

```powershell
. $PROFILE
```

### Respaldar cambios en GitHub

Cada vez que actualices el tema y quieras respaldar los cambios en GitHub, ejecuta:

```powershell
git add .
git commit -m "Update Oh My Posh theme"
git push
```