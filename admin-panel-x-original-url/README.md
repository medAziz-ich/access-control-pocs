# Unprotected admin functionality via X-Original-URL header

A front-end component blocks direct requests to `/admin` based on the request path. The back-end application, however, routes requests based on the `X-Original-URL` header instead of the real request path, and performs no authentication check of its own on the admin routes.

Sending a request to an allowed path (`/`) with the header `X-Original-URL: /admin` reaches the real admin panel — confirmed with **zero session cookie present**, meaning no authentication of any kind is required to reach it.

## Why it works

Two components disagree about what the request is for: the front-end filters on the literal path in the request line, while the back-end trusts the `X-Original-URL` header for routing instead of re-checking the actual path or requiring a session. Neither layer independently enforces authentication on the admin routes.

## Detection

The script checks for the string `/admin/delete?username=carlos` in the response body — this is the literal delete link that only appears in the real, rendered admin panel, so its presence is direct evidence the admin page loaded, not an inference from an absent value.

## Usage

```
python3 exploit.py <lab-base-url>
```

Example:
```
python3 exploit.py https://0a1b2c3d4e.web-security-academy.net
```
