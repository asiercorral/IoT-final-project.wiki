# PlantPulse

Connected plant care for schools and community gardens: sensors measure the
plant, the system turns the readings into a simple state and message, and
people decide how to act. No automatic watering.

## What it does
- Reads soil moisture, light, temperature and air humidity every 5 minutes.
- Applies rules from a plant profile to get a state and a reason.
- Shows the state on a 16x2 LCD screen and on a local web page.
- Stores every reading and shows the history.
- Uses a weather forecast only when it is fresh (never older than 6 hours).
- Keeps working without Internet: only the forecast needs a connection.

## Pages of this wiki
- [[Architecture and code structure]]
- [[Hardware and wiring]]
- Setup, boot and demo guide: [run.md](https://github.com/asiercorral/IoT-final-project/blob/main/run.md)

## Run the web part
From the repository root:

    pip install -r requirements.txt
    python scripts/fill_demo_db.py --demo
    python web/web_server.py

Then open http://127.0.0.1:5000/. On the Pi, use `hostname -I` to find the
address and open `http://<pi-address>:5000/` from a laptop on the same network.

More: [web README](https://github.com/asiercorral/IoT-final-project/blob/main/web/README.md) and the REST API description in [docs/openapi.yaml](https://github.com/asiercorral/IoT-final-project/blob/main/docs/openapi.yaml).

## Project management
Developed with SCRUM on GitHub: issues for every task, one branch and one
reviewed pull request per issue, three sprints up to the MVP (v1.0, 11 December 2026).