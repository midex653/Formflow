# FormFlow — Architecture & Design Worksheet

## 1. Tier Boundaries, Persistence & Network Isolation

When someone opens my site `http://141.147.89.126`, the request hits Nginx on port 80, and that is the only main entrance through which entry is allowed. When they load the page, Nginx hands them the visual page, buttons, and form so they can see and use my site. So when they fill the form and submit, the page sends that information to Nginx with an `/api` tag on it, and because Nginx serves like a middleman or a messenger between the users and the backend, it quietly passes the form to Flask on port 5000.

Flask is like a behind-the-scenes manager who takes the form from Nginx, checks it to verify nothing is missing, and gets it ready to file. Next on, after Flask has passed all verification tests, it takes it to PostgreSQL on port 5432, which acts like a secure digital cabinet. Flask tells PostgreSQL to write the form details down and put them in a folder called the `pgdata` Docker Volume, which acts like a separate notebook kept safely in a drawer outside, where all saved messages are written down.

It is very important because of safe restarts, meaning if the site crashes or you turn it off, those saved messages will still be there. It is also important for safe updates, so when I remove an older version of the app containers and deploy a new version, the storage volume stays untouched and I never lose history. Once the data is safely written to disk, PostgreSQL confirms the save back to Flask, which passes the success response through Nginx so the user sees "Saved." on the screen.

To keep my system safe, ports 5000 and 5432 are locked internally instead of exposing them to the outside and blocked by two layers of security (Oracle Cloud gatekeeper and Ubuntu server lock) which acts as an outer gate as well as front lock, so random people can't sneak to the Flask or PostgreSQL. It forces everyone to use Nginx on port 80. Finally, I put the whole setup on a free Oracle Cloud server (`141.147.89.126`) instead of paying for Azure. And since 1 GB of memory gets crowded fast with three things running at once, I added 2 GB of extra overflow space on the hard drive so nothing slows down or crashes.

## 2. Versioning, Tagging & Rollback Strategy

I avoid using `:latest` because it overwrites the previous version and makes it impossible to tell what code is actually live. Instead, I label each build with its Git commit code like `sha-c9fd5c7`, which also prints in my website footer so I can easily verify what's running. That way, if a new update breaks the site, I can undo it and switch right back to the working version without having to rebuild anything.

To actually roll back a bad update, I just ran these three steps:

1. **Edit the `.env` file:** I opened `/opt/formflow/.env` on the server and changed `IMAGE_TAG` back to `sha-c9fd5c7`.
2. **Pull the old image:** I downloaded that exact working version (`docker compose -f docker-compose.prod.yml pull`) so it was ready to go.
3. **Restart the app:** I ran `docker compose -f docker-compose.prod.yml up -d` to swap back to the old version, while the `pgdata` volume stayed completely untouched so none of the saved form entries were lost.

## 3. Secrets & Configuration Handling

To keep sensitive info out of my public GitHub repo, I added `.env` to `.gitignore` so Git completely ignores it whenever I push my code. On my Oracle server, I ran `chmod 600` on `/opt/formflow/.env` to lock the file down so only my `ubuntu` user can read `DB_PASSWORD`, blocking anyone else on the system from snooping. Finally, I put my Docker Hub token and SSH private key inside GitHub Actions Secrets so my auto-deploy pipeline can log in and update the server safely without exposing any passwords in my code.
