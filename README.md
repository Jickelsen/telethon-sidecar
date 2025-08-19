Run a one‑time session authorization (enter your phone + code) and persist it into ./data/session:

docker run --rm -it -v $(pwd)/data/session:/data/session \
  -e API_ID=123456 -e API_HASH=yourhash -e SESSION_DIR=/data/session \
  python:3.11-slim bash -lc "pip install telethon && python - <<'PY'
from telethon import TelegramClient
import os
api_id=int(os.getenv('API_ID')); api_hash=os.getenv('API_HASH')
session_dir=os.getenv('SESSION_DIR','/data/session')
client=TelegramClient(os.path.join(session_dir,'f_session'), api_id, api_hash)
async def main():
    await client.start()
    print('Session authorized.')
with client: client.loop.run_until_complete(main())

Then start the service:

docker compose up -d
curl -H "Authorization: Bearer change-me" http://localhost:8000/health