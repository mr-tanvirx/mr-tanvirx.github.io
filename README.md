# Tanvir Ahamed Tonmoy — Personal Portfolio

A single-file personal website (like rahatibnnabi.github.io) hosted free on GitHub Pages.
The folder name `mr-tanvirx.github.io` is the magic name GitHub uses for a **user site**:
pushing it publishes the site at **https://mr-tanvirx.github.io/**

## 1) Preview locally
Just double-click `index.html` (opens in your browser), or serve it:
```bash
python -m http.server 8018
# then open http://127.0.0.1:8018/
```

## 2) Edit your content
Open `index.html` in any text editor and search for `TODO`:
- Hero intro paragraph + skill tags
- Profile cards (education/experience/skills)
- Projects, Publications, News entries
- Email address in the Contact section
- Your photo is `assets/photo.jpg` (used in hero, favicon and social preview) — to change it, just replace that file
- `cv.pdf` is your real CV; the "Download CV" button serves it

## 3) Publish on GitHub Pages (first time)
```bash
cd "D:/Tahmeed_Sir/Others/website improvement by tanvir/Change here/mr-tanvirx.github.io"
git init -b main
git add .
git commit -m "Initial portfolio site"
git branch -M main
git remote add origin https://github.com/mr-tanvirx/mr-tanvirx.github.io.git
git push -u origin main
```
If the remote repo does not exist yet, create it first on github.com:
New repository → name exactly `mr-tanvirx.github.io` → Public → Create repository (do NOT add a README).

After pushing, GitHub Pages is usually live within a minute at https://mr-tanvirx.github.io/
(If 404: repo → Settings → Pages → confirm "Deploy from a branch / main / (root)".)

## 4) Update later
Edit files, then:
```bash
git add . && git commit -m "update content" && git push
```

## Optional extras
- Custom domain (e.g. tonmoy.dev): Settings → Pages → Custom domain, plus a DNS record.
- Keep the BLCSN site and this repo separate; this folder is standalone.