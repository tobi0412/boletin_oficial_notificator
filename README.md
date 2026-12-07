# Avisos judiciales del Boletín Oficial bonaerense

Consulta la última edición del Boletín Oficial de la Provincia de Buenos Aires y envía por correo las renuncias y designaciones que detecta en los decretos del Poder Judicial. El destinatario también recibe un aviso cuando la edición sigue siendo la misma o cuando la nueva edición no contiene coincidencias.

```mermaid
flowchart TD
    Web["Última sección oficial"] --> ID{"¿Cambió el ID guardado?"}
    ID -->|Sí| PDF["Descargar PDF y extraer decretos"]
    ID -->|No| Aviso["Correo de edición sin cambios"]
    PDF --> Resumen["Correo con el resultado"]
```

La consulta, la extracción con pdfplumber y el envío por SMTP están en [script.py](script.py). El archivo [last_processed_id.txt](last_processed_id.txt) conserva el identificador entre ejecuciones.
