# Deploying Wanderly fresh on AWS

**Setup:** one EC2 server (Nginx + Gunicorn) and one RDS PostgreSQL database.

**Total time:** about 3.5 to 5 hours for a first-time setup, plus any waiting for DNS. The estimates are rough and assume you're comfortable in a terminal.

**Running cost:** roughly $35/month for AWS (approximate, check the pricing pages), plus a domain, OpenAI usage and Google Maps usage.

| # | Step | Time |
|---|------|------|
| 1 | Fix the code for a new host | 20-30 min |
| 2 | AWS account and budget alert | 15 min |
| 3 | EC2 server and static IP | 15 min |
| 4 | Domain and DNS | 15 min, plus up to a few hours of waiting |
| 5 | PostgreSQL on RDS | 20 min (about 10 waiting) |
| 6 | Google Cloud project and APIs | 15 min |
| 7 | Four Google API keys | 20 min |
| 8 | Google Sign-In | 15 min |
| 9 | OpenAI | 10 min |
| 10 | Gmail for password resets | 10 min |
| 11 | Install the app | 30 min |
| 12 | Run it as a service | 10 min |
| 13 | Nginx and HTTPS | 15 min |
| 14 | Test everything | 20-30 min |
| 15 | Backups, limits and updates | 20 min |

Replace `yourdomain.com`, `YOUR_ELASTIC_IP` and other capitalised placeholders with your own values.

---

## 1. Fix the code for a new host (20-30 min)

The code is tied to the old Render deployment. Make these changes on your own computer and merge them into `main` before step 11.

**a. `Wanderly/Wanderly/settings.py`: allow your domain.** In the `ENVIRONMENT == 'production'` hosts block, add to the end of the `ALLOWED_HOSTS` list:

```python
    ] + [h for h in os.environ.get('EXTRA_HOSTS', '').split(',') if h]
```

At the end of the production `CSRF_TRUSTED_ORIGINS` list, add:

```python
    ] + [f"https://{h}" for h in os.environ.get('EXTRA_HOSTS', '').split(',') if h]
```

In each case the new `] + [...]` replaces the list's closing `]`.

**b. Same file: prevent a redirect loop behind Nginx.** Under `SECURE_SSL_REDIRECT = True`, add:

```python
    SECURE_PROXY_SSL_HEADER = ('HTTP_X_FORWARDED_PROTO', 'https')
```

**c. Sign-in templates.** `login.html` and `register.html` in `Wanderly/user_auth/templates/registration/` have a hardcoded Google client ID (`data-client_id`) and callback (`data-login_uri`). Change the callback to `https://yourdomain.com/auth/auth-receiver/`. Change the client ID after step 8.

**d. OpenAI models.**
- `Wanderly/mood/views.py` uses `gpt-5-mini`. OpenAI lists its snapshot for shutdown on December 11, 2026, so expect the mood feature to fail. The listed replacement is `gpt-6.1-terra`.
- `Wanderly/itinerary/views.py` uses `gpt-5.1`, listed for shutdown on April 1, 2027. The listed replacement is `gpt-6.2-sol`.

Check the [OpenAI deprecations page](https://developers.openai.com/api/docs/deprecations) before picking, because replacement names have changed between versions of that page. Check the price of the new model too.

**e. Old Render deploy.** Delete `.github/workflows/cd.yml`. It calls a Render deploy hook.

**f. Email sender.** `settings.py` hardcodes `EMAIL_HOST_USER = "wanderlyhelper@gmail.com"`. If you don't control that mailbox, change it to your own Gmail address.

## 2. AWS account and budget alert (15 min)

1. Sign up at [aws.amazon.com](https://aws.amazon.com) and turn on MFA for the root user.
2. New accounts get credits rather than 12 months of free usage. The Free plan ends after six months or when the credits run out, so choose the Paid plan if the site must stay up.
3. Go to **Billing → Budgets** and create a monthly budget (for example $50) with an email alert.
4. Pick one region, such as `us-west-2`, and use it for everything.

## 3. EC2 server and static IP (15 min)

1. **EC2 → Launch instance**:
   - Name: `wanderly`
   - Image: **Ubuntu Server 24.04 LTS** (it has Python 3.12, which Django 6 needs)
   - Type: `t3.small`
   - Key pair: create one and save the `.pem` file
   - Storage: 20 GB gp3
2. Security group inbound rules:
   - SSH (22) from **My IP** only
   - HTTP (80) from anywhere
   - HTTPS (443) from anywhere
3. **EC2 → Elastic IPs → Allocate**, then **Associate** it with the instance.
4. Connect:

```bash
chmod 400 wanderly.pem
```

```bash
ssh -i wanderly.pem ubuntu@YOUR_ELASTIC_IP
```

## 4. Domain and DNS (15 min, plus waiting)

You need a domain. Google Sign-In and the HTTPS certificate won't work with a bare IP address.

1. Register one in **Route 53**, or use one you own.
2. Add an `A` record for `yourdomain.com` pointing to your Elastic IP.
3. Add a second `A` record for `www.yourdomain.com` pointing to the same IP.
4. Check it:

```bash
dig +short yourdomain.com
```

The app turns on HSTS for all subdomains. If other subdomains of this domain only serve plain HTTP, they will stop loading in browsers that have visited the site.

## 5. PostgreSQL on RDS (20 min)

1. **RDS → Create database → Standard create → PostgreSQL**.
2. Template: Free tier or Dev/Test. Class: `db.t4g.micro`. Storage: 20 GB.
3. Identifier `wanderly-db`, master user `wanderly`.
4. Choose **self-managed** password. Use a long one with only letters and numbers, so it needs no escaping in a URL.
5. Under Connectivity, choose **Connect to an EC2 compute resource** and select `wanderly`. This sets up the security groups. Keep **Public access: No**.
6. Under **Additional configuration**, set **Initial database name** to `wanderly`, and keep automated backups on.
7. When it's available, copy the **endpoint**.

## 6. Google Cloud project and APIs (15 min)

1. At [console.cloud.google.com](https://console.cloud.google.com), create a project called `wanderly` and link a billing account.
2. In **APIs & Services → Library**, enable:
   - Maps JavaScript API
   - Places API (New)
   - Maps Static API
   - Routes API
   - Geocoding API

## 7. Four Google API keys (20 min)

In **APIs & Services → Credentials → Create credentials → API key**, make four keys. Under "API restrictions", choose **Restrict key** for each.

The key list in `README.md` has the browser and server API selections mixed up and leaves out two keys. Use this table.

| Key name | Variable | APIs allowed | Application restriction |
|---|---|---|---|
| `browser-maps-key` | `GOOGLE_MAPS_BROWSER_KEY` | Maps JavaScript, Places (New), Maps Static | Websites: `https://yourdomain.com/*`, `https://www.yourdomain.com/*` |
| `server-routes-key` | `GOOGLE_ROUTES_SERVER_KEY` | Routes, Geocoding | IP addresses: your Elastic IP |
| `server-places-key` | `GOOGLE_PLACES_API_KEY` | Places (New) | IP addresses: your Elastic IP |
| `server-ratings-key` | `GOOGLE_PLACES_RATINGS_API_KEY` | Places (New) | IP addresses: your Elastic IP |

The browser key is visible to anyone who views the page, so its website restriction matters.

## 8. Google Sign-In (15 min)

1. Open **Google Auth Platform** in the same project and complete **Branding** (app name, support email).
2. Under **Audience**, choose **External** and publish the app. While it's in testing, only listed test users can sign in.
3. **Clients → Create client → Web application**.
4. Authorized JavaScript origins: `https://yourdomain.com` and `https://www.yourdomain.com`.
5. Authorized redirect URIs: `https://yourdomain.com/auth/auth-receiver/`.
6. Copy the **client ID**. Put it in both templates from step 1c, then commit and merge. The same value goes in `GOOGLE_OAUTH_CLIENT_ID`. You don't need the client secret.

The callback is fixed to the non-`www` address, so step 13 redirects `www` to it.

Changes can take from 5 minutes to a few hours to apply.

## 9. OpenAI (10 min)

1. At [platform.openai.com](https://platform.openai.com), add billing credit and set a spending limit or alert.
2. Create a project API key for `OPENAI_API_KEY`.
3. Check that the models you chose in step 1d are listed for your key:

```bash
read -rs OPENAI_API_KEY && curl -s https://api.openai.com/v1/models -H "Authorization: Bearer $OPENAI_API_KEY" | grep '"id"'
```

The command waits for you to paste the key and keeps it out of your shell history.

## 10. Gmail for password resets (10 min)

1. On the sending Gmail account (step 1f), turn on **2-Step Verification**.
2. Create an [app password](https://myaccount.google.com/apppasswords).
3. Use the 16 characters, without spaces, as `EMAIL_HOST_PASSWORD`.

## 11. Install the app (30 min)

On the server:

```bash
sudo apt update && sudo apt upgrade -y && sudo apt install -y python3-venv python3-pip git nginx certbot python3-certbot-nginx
```

```bash
git clone https://github.com/Riley0131/Wanderly.git
```

If the repository is private, add a read-only [deploy key](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/managing-deploy-keys) and clone over SSH.

```bash
cd ~/Wanderly/Wanderly && python3 -m venv .venv && .venv/bin/pip install -r requirements.txt
```

Generate a Django secret key:

```bash
python3 -c "import secrets; print(secrets.token_urlsafe(50))"
```

Create the settings file:

```bash
nano ~/Wanderly/Wanderly/.env
```

```
ENVIRONMENT=production
DEBUG=False
SECRET_KEY=PASTE_GENERATED_VALUE
EXTRA_HOSTS=yourdomain.com,www.yourdomain.com
DATABASE_URL=postgresql://wanderly:DB_PASSWORD@RDS_ENDPOINT:5432/wanderly?sslmode=require

GOOGLE_OAUTH_CLIENT_ID=
GOOGLE_MAPS_BROWSER_KEY=
GOOGLE_ROUTES_SERVER_KEY=
GOOGLE_PLACES_API_KEY=
GOOGLE_PLACES_RATINGS_API_KEY=
OPENAI_API_KEY=
EMAIL_HOST_PASSWORD=
```

```bash
chmod 600 ~/Wanderly/Wanderly/.env
```

Set up static files, the database and an admin user:

```bash
cd ~/Wanderly/Wanderly && .venv/bin/python manage.py collectstatic --no-input && .venv/bin/python manage.py migrate && .venv/bin/python manage.py createsuperuser
```

## 12. Run it as a service (10 min)

```bash
sudo nano /etc/systemd/system/wanderly.service
```

```ini
[Unit]
Description=Wanderly
After=network.target

[Service]
User=ubuntu
WorkingDirectory=/home/ubuntu/Wanderly/Wanderly
ExecStart=/home/ubuntu/Wanderly/Wanderly/.venv/bin/gunicorn Wanderly.wsgi:application --bind 127.0.0.1:8000 --workers 2 --threads 4 --timeout 120
Restart=always

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload && sudo systemctl enable --now wanderly && systemctl status wanderly
```

The longer timeout is there because AI requests can take more than Gunicorn's default 30 seconds.

## 13. Nginx and HTTPS (15 min)

```bash
sudo nano /etc/nginx/sites-available/wanderly
```

```nginx
server {
    listen 80;
    server_name yourdomain.com;

    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 120s;
    }
}

server {
    listen 80;
    server_name www.yourdomain.com;
    return 301 https://yourdomain.com$request_uri;
}
```

```bash
sudo ln -s /etc/nginx/sites-available/wanderly /etc/nginx/sites-enabled/ && sudo rm /etc/nginx/sites-enabled/default && sudo nginx -t && sudo systemctl reload nginx
```

```bash
sudo certbot --nginx -d yourdomain.com -d www.yourdomain.com
```

```bash
sudo certbot renew --dry-run
```

## 14. Test everything (20-30 min)

| Test | Exercises |
|---|---|
| Home page loads with styling | Django, static files |
| Register, sign out, sign in | RDS |
| Sign in with Google | OAuth client |
| Search for a place on the home page, with photos | Places key |
| Autocomplete in the location fields | Browser key |
| Plan a route with 3 stops | Routes key, Static Maps |
| Submit the mood questionnaire | OpenAI |
| Create an itinerary and wait for it to fill in | OpenAI |
| Open ratings and reviews on an itinerary | Ratings key |
| Request a password reset | Gmail |

Logs:

```bash
sudo journalctl -u wanderly -n 100 --no-pager
```

```bash
sudo tail -n 50 /var/log/nginx/error.log
```

| Symptom | Likely cause |
|---|---|
| 502 Bad Gateway | The service isn't running. Usually a missing `.env` value |
| 400 Bad Request | Domain missing from `EXTRA_HOSTS` |
| Too many redirects | Step 1b is missing |
| 403 from Google | Wrong key restriction, or API not enabled |
| `origin_mismatch` | Domain missing from the OAuth origins |

## 15. Backups, limits and updates (20 min)

- **Limit API spend.** Several endpoints that call paid APIs don't require sign-in. Set daily quotas on each Google API (**APIs & Services → Quotas**), plus a Google Cloud budget alert.
- **Backups.** Confirm RDS automated backups are on (7 days is reasonable).
- **Alarms.** Add a CloudWatch alarm on the EC2 `StatusCheckFailed` metric with an email alert.
- **Updates.** To deploy new code:

```bash
cd ~/Wanderly && git pull && cd Wanderly && .venv/bin/pip install -r requirements.txt && .venv/bin/python manage.py collectstatic --no-input && .venv/bin/python manage.py migrate && sudo systemctl restart wanderly
```

Restarting the service cancels any itinerary that is still generating.
