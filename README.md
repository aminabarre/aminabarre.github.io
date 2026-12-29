# Portfolio — Amina Barre

Site portfolio en HTML, CSS et JavaScript, sans installation. Il suffit d'ouvrir `index.html` dans le navigateur.

## Structure

```
amina-portfolio/
├── index.html            → les sections du site (textes About, Journey, etc.)
├── assets/
│   ├── css/style.css     → couleurs, design, animations
│   ├── js/main.js        → tes infos, projets, certificats, technologies, 3D
│   └── images/           → ta photo, captures des projets, certificat
└── README.md
```

## Ce qu'il faut modifier (tout est en haut de `assets/js/main.js`)

1. **Ta photo** : mets-la dans `assets/images/` (par exemple `amina.jpg`), puis écris
   `const PHOTO='assets/images/amina.jpg';`
   Si tu laisses vide, le cercle affiche « AB ».
2. **Tes contacts** : dans `const CONTACT={...}`, remplace l'email, les liens GitHub et LinkedIn, et le numéro WhatsApp (format `221XXXXXXXXX`, sans le +).
3. **Tes projets** : la liste `const projects=[...]`. Chaque projet a un nom, un statut (`live`, `soon`, `client`, `wip`, `team`), une description, des fonctionnalités, des technologies et un lien `live` facultatif.
4. **Certificats** : la liste `const certs=[...]`.
5. **Technologies** : la liste `const techs=[...]`.

Les couleurs se changent au début de `assets/css/style.css`, dans `:root`.

## Mettre en ligne

Glisse le dossier sur Netlify (app.netlify.com/drop), ou pousse-le sur GitHub et active GitHub Pages.
