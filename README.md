# Email Sender (backend core)

## Run on Windows (Docker Desktop, VS Code terminal)
1. `copy .env.example .env`
2. `docker compose build`
3. `docker compose run --rm --no-deps api python -c "from cryptography.fernet import Fernet;print(Fernet.generate_key().decode())"`
   Paste the output into FERNET_KEY, and change ADMIN_PASSWORD and SECRET_KEY.
4. `docker compose up`
5. Open http://localhost:8000/docs, click Authorize, user `admin`.

## Use
1. POST /senders, then POST /senders/{id}/test with your own address in send_to.
2. POST /templates.
3. POST /recipients/preview, then POST /campaigns.
4. POST /campaigns/{id}/start, then watch GET /stats and GET /emails.

Starting a campaign needs POSTAL_ADDRESS and a public https PUBLIC_URL, so that
unsubscribe links work. Restart with `docker compose up -d` after editing .env.
Keep FERNET_KEY safe: without it saved passwords cannot be read.
`uncertain` means the message may have been sent; check before resending.

## Dashboard
Needs Node.js 20 or newer. Keep `docker compose up` running, then in a second terminal:

    cd frontend
    npm install
    npm run dev

Open http://localhost:5173 and log in with ADMIN_PASSWORD.
