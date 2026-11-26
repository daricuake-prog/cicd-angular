# cicd-angular

Proyecto Angular 19 para la Práctica 4 (CI/CD con GitHub Actions + GitHub Pages).

## Primeros pasos (una sola vez, en local)

```bash
npm install          # genera package-lock.json (imprescindible para npm ci)
npx ng build         # comprobar que compila
git init
git add .
git commit -m "Proyecto inicial"
git branch -M main
git remote add origin https://github.com/<tu-usuario>/cicd-angular.git
git push -u origin main
```

Después: Settings → Pages → Source → GitHub Actions, y protege la rama main
(Settings → Branches → exigir PR y el status check "build").
