# Despliegue en Streamlit Cloud (ultra-rápido)
- `requirements.txt` mínimo (sin gspread/google-auth).
- `runtime.txt` = 3.11 (evita compilar wheels).
- Repo liviano (sin CSVs grandes ni binarios).

Pasos:
1. Sube `app.py`, `requirements.txt`, `runtime.txt`, `.gitignore` (y la carpeta `assets`).
2. En Streamlit Cloud → New app → `app.py`.
3. Como Moderador, sube tu CSV o usa el de ejemplo y publica precios de la ronda.
