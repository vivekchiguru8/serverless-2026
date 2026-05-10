from flask import Flask, request
from google.cloud import storage
from datetime import datetime
import os, json

app = Flask(__name__)
storage_client = storage.Client()
BUCKET_NAME = f"{os.environ.get('GOOGLE_CLOUD_PROJECT')}.appspot.com"

def log_visit_to_bucket(ip, user_agent):
    """Write visit data to Cloud Storage on each request"""
    bucket = storage_client.bucket(BUCKET_NAME)
    
    # Create filename: visits/2026-05-10/14-32-15-123456.json
    timestamp = datetime.utcnow()
    filename = f"visits/{timestamp.strftime('%Y-%m-%d')}/{timestamp.strftime('%H-%M-%S-%f')}.json"
    
    data = {
        "timestamp": timestamp.isoformat(),
        "ip": ip,
        "user_agent": user_agent,
        "path": request.path
    }
    
    blob = bucket.blob(filename)
    blob.upload_from_string(json.dumps(data), content_type='application/json')
    return filename

@app.route('/')
def home():
    ip = request.headers.get('X-Forwarded-For', request.remote_addr)
    saved_file = log_visit_to_bucket(ip, request.headers.get('User-Agent'))
    
    return f'''
    <h1>Visit logged to Cloud Storage</h1>
    <p>Your visit was saved to: {saved_file}</p>
    <p>Bucket: {BUCKET_NAME}</p>
    '''

@app.route('/health')
def health():
    log_visit_to_bucket(request.remote_addr, "healthcheck")
    return {"status": "ok"}

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=int(os.environ.get("PORT", 8080)))