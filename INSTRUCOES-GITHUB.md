# Instruções para publicar no GitHub

1. Extrai o ZIP `site-dcs.zip` para uma pasta no teu PC.
2. Abre essa pasta no VS Code.
3. Entra em github.com e clica em **New repository**.
4. Nome do repositório: `site-dcs`
5. Escolhe **Public**.
6. **Não** marques “Add a README file” — o repositório tem de estar vazio.
7. Clica em **Create repository** e copia o URL, por exemplo `https://github.com/oteuuser/site-dcs.git`
8. No VS Code, abre **Terminal > New Terminal** e corre, trocando o URL pelo teu:

```bash
git remote add origin https://github.com/oteuuser/site-dcs.git
git push -u origin main
```

9. Se pedir login, entra com a tua conta GitHub.
10. Abre o repositório no GitHub e confirma que lá estão `index.html`, `page1.html`, `page2.html`, `css/styles.css`, `README.md` e os commits em **Commits**.

Se der erro a dizer que o `origin` já existe, corre primeiro:

```bash
git remote remove origin
```

e depois repete o passo 8.
