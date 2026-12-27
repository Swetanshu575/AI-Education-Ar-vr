# Clinical Triage Demo

A single web page that shows how a structured symptom interview can work. It asks one question at a time, watches for red flags, ranks possible causes with simple rules and produces a summary for a clinician.

> For education only. It is not a diagnosis tool and has not been clinically validated. In an emergency, contact your local emergency number.

## What it does

- Covers three complaints: irregular bleeding, chest pain, and fever with cough.
- Stops and advises urgent care as soon as one red flag is recorded.
- Builds a structured JSON summary while you answer.
- Runs in the browser. There is no AI model and no answer leaves the page.

## Run it

Open `index.html` in a browser, or serve the folder:

```bash
git clone https://github.com/Swetanshu575/AI-Education-Ar-vr.git
cd AI-Education-Ar-vr
python -m http.server 8000
```

To put it online, turn on **Settings > Pages** and deploy from the `main` branch.

The percentages come from fixed scoring rules and are not real probabilities.

> The repository name comes from an earlier idea about AR and VR in education. This project does not include AR or VR.

## Licence

[MIT](LICENSE)
