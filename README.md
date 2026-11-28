# Leaf Health Check

A Streamlit app that checks a leaf photo for possible plant diseases using the
Pl@ntNet disease-identification API.

## Requirements

- Python 3.9 or newer
- A free Pl@ntNet account and API key. Create one at
  [my.plantnet.org/signup](https://my.plantnet.org/signup).

The API has a daily request quota, and disease identification supports a
limited set of plant species and conditions.

## Run locally

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
py -m pip install -r requirements.txt
streamlit run app.py
```

Set your API key in the `PLANTNET_API_KEY` constant near the top of `app.py`:

```python
PLANTNET_API_KEY = "your-api-key"
```

Then run the app with `streamlit run app.py`. Do not commit or share the file
while it contains your API key.
