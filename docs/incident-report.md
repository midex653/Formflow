# Incident Report: CI/CD SSH Login Failure and Missing Version Tags (`unknown`)

## 1. Symptom
At first when I pushed my workflow, GitHub Actions crashed during deployment because it could not log in to my Oracle server. Once I got the Secure Shell (SSH) login working on commit `sha-869ccd9`, my site at `http://141.147.89.126` loaded fine, except that the footer section showed `Frontend version: unknown | Backend version: unknown` instead of the actual commit code (`sha-869ccd9`).

## 2. Investigation Trail
To check out what happened, I checked the GitHub Actions logs, compared the secret names in `.github/workflows/deploy.yml` against my GitHub Secrets page, and looked through `frontend/Dockerfile` and `backend/Dockerfile`.

## 3. Root Cause
There I spotted two mismatches:
1. The workflow was looking for `VM_SSH_KEY` instead of `VM_SSH_PRIVATE_KEY`, causing SSH authentication to fail.
2. It was not passing `APP_VERSION` in `build-args` during `docker build`, which caused both the frontend and backend version to fall back to `unknown`.

## 4. Fix and Verification
To fix it, I tweaked `.github/workflows/deploy.yml` to use native OpenSSH with `VM_SSH_PRIVATE_KEY` (`ubuntu@141.147.89.126`) and threw in `build-args: APP_VERSION=${{ steps.meta.outputs.tag }}` for both image builds.

- **Before:** Commit `sha-869ccd9` displayed `Frontend version: unknown | Backend version: unknown` in the footer.
- **After:** As soon as I pushed commit `sha-e5bfbc4`, GitHub Actions turned green, and refreshing `http://141.147.89.126` swapped the footer from `unknown` to `Frontend version: sha-e5bfbc4 | Backend version: sha-e5bfbc4` without wiping any of my saved messages.

## 5. Design Reflection
This taught me to always double-check that my secret names and Dockerfile build arguments match what is in my CI workflow, since one tiny mismatch can break things silently. Having the version code show up right in the website footer really saved me here. Even though the site was live and working fine, seeing `unknown` at the bottom immediately tipped me off that something under the hood was not wired up right.
