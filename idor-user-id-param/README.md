# IDOR — User ID controlled by request parameter

The application trusts the `id` request parameter to decide whose account data to return, without checking whether the authenticated user owns that account. Any logged-in user can swap in another user's ID and read their data.

## Detection

The script confirms the vulnerability by checking that the response contains the literal string `Your username is: <target_id>`, positive evidence that the server returned the target user's actual data, not just an absence-based guess.

## Usage

```
python3 exploit.py --url <lab-url> --session <your-session-cookie> --id carlos
```
