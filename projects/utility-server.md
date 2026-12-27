# Utility Server

![Private](https://img.shields.io/badge/Private-&nbsp;-lightgrey)
![Stable](https://img.shields.io/badge/Stable-&nbsp;-green)

I built Utility Server because I kept writing the same code for different sites. One site might need a one-time code for an admin login. Another might need to limit how often someone can submit a form. I wanted to manage those rules per domain from one console.

## Admin console

![Utility Server admin console showing registered domains, one-time password policies and rate-limit controls](../assets/utility-server/admin-console.webp)

## Example workflow

To set up an admin login, I register the domain, create a time-based one-time password (TOTP) policy for that purpose and choose how many attempts to allow. For a single administrator, I can display a QR code, scan it with an authenticator app and confirm the setup with the first code.

I can change that domain’s rules later without changing the settings on my other sites.

## Architecture

The PHP console talks to a Python service built with FastAPI. MySQL stores domain settings, authentication policies, token records and rate-limit events.

- Websites can verify one-time codes and issue, validate or revoke tokens.
- A site can check an action against its rate limit, then report whether the action succeeded.
- Web and mobile clients can check connectivity, request a unique ID or read the server’s clock.

A cleanup script removes expired tokens and old login and rate-limit records. The console shows whether the service and database are available.
