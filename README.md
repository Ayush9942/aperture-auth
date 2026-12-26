# Aperture Auth

Free GitHub Pages HTTPS OAuth callback bounce pages for **Aperture** and **Aperture TV**.

## MDBList Redirect URI

Use this exact URL (serves `200 OK` with no redirect):

```
https://ayush9942.github.io/aperture-auth/mdblist/callback.html
```

It forwards `?code=...&state=...` straight into:

```
aperture://mdblist/callback
```
