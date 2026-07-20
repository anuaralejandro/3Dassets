# Reglas de Proyecto: Optimización de Contexto y Tokens

Este archivo contiene las directrices principales que los agentes deben seguir al interactuar con el repositorio para optimizar el uso de tokens y mantener el contexto centrado.

## 1. Reglas de Exploración de Directorios
- **Evitar listar la raíz completa o directorios pesados**: NO ejecutes comandos como `tree` desde la raíz. El directorio `ComfyUI_windows_portable` contiene miles de archivos, lo que inundará el contexto.
- **Usa `list_dir` de forma selectiva**: Limita la exploración a las subcarpetas relevantes.
- **Directorios a IGNORAR categóricamente**:
  - `ComfyUI_windows_portable/python_embeded/` (Entorno Python)
  - `ComfyUI_windows_portable/ComfyUI/models/` (Modelos muy pesados)
  - `ComfyUI_windows_portable/ComfyUI/output/` y `ComfyUI_windows_portable/ComfyUI/input/` (Assets de usuario)
  - `__pycache__`/ y otras cachés.
  - `.git/`

## 2. Enfoque de Desarrollo
- El desarrollo principal (tu Custom Node) reside en:
  `ComfyUI_windows_portable/ComfyUI/custom_nodes/ComfyUI-LocalAssetFactory/`
- **Lectura de Código**: Si necesitas ver un nodo custom, busca directamente en `nodes.py` o los submódulos dentro del `LocalAssetFactory`.
- **Modificación del Core**: Al modificar archivos core de ComfyUI (ej: `comfy_extras/nodes_hunyuan3d.py`), realiza cambios puntuales y documentados sin romper el diseño base de ComfyUI.

## 3. Uso de Herramientas (Grep & Búsqueda)
- **Búsqueda de archivos**: Usa `grep_search` apuntando directamente a `custom_nodes/ComfyUI-LocalAssetFactory` o archivos específicos, en lugar de buscar en todo `ComfyUI`.
- Nunca listes el directorio `models` o `python_embeded`.

## 4. Workflows JSON
- Los workflows están en `custom_nodes/ComfyUI-LocalAssetFactory/workflows/` (ej. `full_text_to_asset_v2.json`). Evita modificar estos JSONs manualmente; es preferible usar la interfaz web de ComfyUI y guardar/exportar. Si los lees, espera un gran consumo de tokens, hazlo solo cuando sea estrictamente necesario.
