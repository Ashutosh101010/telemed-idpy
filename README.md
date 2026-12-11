# ID reader Python example: telehealth patient check

Confirms the patient before a video visit starts. I put this together in Python for ID reader Python.

Patient takes a selfie in the waiting room. The clinician sees pass or fail, not the image.

I used the FaceOnLive SDK for the biometric part. Its docs cover the engine settings.

## Quick start

1. Install the requirements with `pip install -r requirements.txt`.
2. Start the document service on port 8082.
3. Run `python app.py` and open http://127.0.0.1:8000. Test with documents you're allowed to use.

## Files

- `app.py`
- `requirements.txt`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Gotchas

The result is the raw engine JSON, so read `errorCode` and not the HTTP status.

Feel free to copy any of this into your own project.
