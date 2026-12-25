# Economia nas Contas — Calculadora de conta de luz

Site estático em pt-BR, mobile-first e sem dependências externas, pronto para publicar no GitHub Pages.

## Objetivo

Ajudar pessoas e pequenos comércios com conta de luz alta a visualizar uma **estimativa ilustrativa** de redução mensal e anual e pedir uma simulação iGreen.

A página não promete percentual fechado nem economia garantida. O texto deixa claro que o resultado real depende da fatura, perfil de consumo, distribuidora, região e condições confirmadas na simulação.

## Arquivos

- `index.html` — estrutura e textos da página
- `style.css` — visual responsivo
- `script.js` — calculadora
- `README.md` — este guia

## Como publicar no GitHub Pages

1. Crie um repositório público no GitHub, por exemplo `calculadora-conta-luz`.
2. Envie estes quatro arquivos para a raiz do repositório.
3. No repositório, abra **Settings → Pages**.
4. Em **Build and deployment**, escolha **Deploy from a branch**.
5. Selecione a branch `main` e a pasta `/ (root)`.
6. Salve e aguarde o GitHub mostrar a URL pública.

## CTA provisório e troca pelo WhatsApp

Como o WhatsApp oficial ainda não foi confirmado, os botões de simulação apontam provisoriamente para:

- Site: https://economianascontas.blogspot.com/
- Canal: https://www.youtube.com/@GledsonSantanaEconomia

No `index.html`, procure pelos comentários `TROCAR AQUI`. Quando houver número oficial confirmado, troque o `href` dos botões de simulação por um link no formato:

```text
https://wa.me/55DDDNUMERO?text=Quero%20uma%20simula%C3%A7%C3%A3o%20da%20minha%20conta%20de%20luz
```

Não publique número inventado ou não confirmado.

## Calculadora

A calculadora pede:

- valor atual aproximado da fatura;
- tipo: casa ou comércio.

Ela mostra uma faixa mensal e anual apenas ilustrativa. As faixas ficam em `script.js` e devem ser revisadas se as condições comerciais reais mudarem. Nunca transforme a estimativa em promessa.

## Teste local

Abra `index.html` no navegador ou rode um servidor simples na pasta:

```bash
python3 -m http.server 8000
```

Depois acesse `http://localhost:8000`.
