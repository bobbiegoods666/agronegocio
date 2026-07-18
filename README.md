# ECL Mariani Agroenergia — Landing Page

Site estático (HTML puro, sem build) para validação de domínio no Meta Business Manager.

## Subir no GitHub

```bash
cd site
git init
git add .
git commit -m "Landing page ECL Mariani Agroenergia"
git branch -M main
git remote add origin https://github.com/SEU-USUARIO/eclmariani-agroenergia.git
git push -u origin main
```

(Crie antes o repositório vazio em github.com/new — sem README/gitignore, para não dar conflito no primeiro push.)

## Publicar na Vercel

1. Acesse vercel.com → **Add New → Project**.
2. Selecione o repositório que você acabou de subir.
3. Framework preset: **Other** (site estático). Não precisa de build command nem install command.
4. Clique em **Deploy**.

Em ~30 segundos a Vercel gera uma URL do tipo `eclmariani-agroenergia.vercel.app`. Depois, em **Project → Settings → Domains**, dá pra apontar um domínio próprio (ex: eclmariani.com.br) se você tiver um.

## Usar a URL no Meta Business Manager

- Em **Configurações do negócio → Contas → Domínios**, adicione o domínio da Vercel (ou o domínio próprio, se configurado).
- Verifique via **meta tag** (mais simples: cole a tag no `<head>` do `index.html`) ou via **registro DNS**, se estiver usando domínio próprio.

## Arquivos

- `index.html` — página completa (HTML + CSS + JS inline, sem dependências externas além das fontes do Google Fonts)
- `vercel.json` — configuração mínima de deploy
