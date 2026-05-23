# Authenticating requests

To authenticate requests, include an **`Authorization`** header with the value **`"Bearer {your-token}"`**.

All authenticated endpoints are marked with a `requires authentication` badge in the documentation below.

You can retrieve your token by sending a <code>POST</code> request to <code>/api/auth-token</code> with your username and password.
