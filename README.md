# 🌫️ ProjectPM2.5

A Python and Streamlit application from a lower secondary school project on PM2.5 monitoring. This repository contains the Python app and its dependencies.

## Repository contents

- [app.py](./app.py) — dashboard application
- [requirements.txt](./requirements.txt) — Python dependencies, including Streamlit and clients for data ingestion

## Run locally

```bash
python -m pip install -r requirements.txt
python -m streamlit run app.py
```

Live readings depend on the configured data source.

## Usage example

Run the Streamlit app with the command above. With a data source configured, use the dashboard to review the readings collected for the school monitoring project.

## License

[MIT](./LICENSE)
