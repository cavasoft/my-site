# My playground site

I build this site for fun and to learn, the same way I play guitar or swim.

- **Live site:** https://cavasoft.abrdns.com/
- **GitHub Pages copy:** https://cavasoft.github.io/my-site/
- **Source code:** https://github.com/cavasoft/my-site

## Site as code

The website is kept in Git. I change it here, then pull it to my own server:

```
GitHub (source)  →  git pull on the server  →  Nginx  →  HTTPS
```

- Every change is versioned and can be rolled back
- Hosted on Rocky Linux with Nginx
- HTTPS with Let's Encrypt
- Access to GitHub through a deploy key limited to this repository

## Deploy

```bash
cd ~/site && git pull --ff-only &&
sudo install -m 644 index.html lab.html style.css /usr/share/nginx/html/ &&
sudo restorecon -Rv /usr/share/nginx/html
```
