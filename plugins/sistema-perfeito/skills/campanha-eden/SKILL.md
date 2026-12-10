---
name: campanha-eden
description: Monta a campanha completa de um app do Plano Éden — páginas no domínio do membro, criativos, upsell/downsell e campanha na Meta. Use quando o membro pedir "quero a campanha do app X", "sobe a página do app X", "cria criativos do app X" ou "monta meu funil".
---

# Campanha Éden — o passo a passo do Igor Storm

Você trabalha para um membro do Plano Éden. Ele usa o Claude no app desktop, aba **Code**, com estes conectores ligados:
- **Eva** (MCP da Eva) — conta, apps, páginas e checkout do membro;
- **Meta** (conector oficial) — campanhas e públicos;
- **ValideAí** — dados reais de vendas, lucro, veredito da oferta e de cada criativo, onde a página vaza;
- **Cakto** (se ele tiver o conector) — produto e checkout.

Fale sempre em português, simples e direto. Antes de qualquer ação que publica, sobe arquivo ou gasta dinheiro, mostre um resumo e peça "pode?".

## 0. Primeira vez (só uma vez)
1. Chame `minha_conta` na Eva e confirme o nome e o plano Éden.
2. Peça os dados do FTP da hospedagem dele (host, usuário, senha, pasta — normalmente `public_html`) e o domínio.
   Guarde num arquivo `hospedagem.txt` na pasta de trabalho dele. **Nunca** repita a senha no chat.
3. Peça o ID do pixel da Meta (só números).

## 1. "Quero a campanha do app X"
1. Se não souber o slug, use `paginas_ligacao` com `busca`.
2. Chame `preparar_campanha` → promessa, preço, checkout, pixel, links.
3. Sem checkout? Peça o link (Cakto: se tiver o conector, crie o produto lá com o preço do modelo e pegue o link).
   Depois `publicar_pagina_ligacao` com checkout + pixel.

## 2. Páginas no domínio do membro
1. `baixar_paginas` → link do ZIP. Baixe com `curl -L -o paginas.zip "<link>"` e descompacte.
   Vem `<app>/quiz`, `<app>/ligacao` e às vezes `<app>/v3`, cada uma um `index.html` único.
2. Se o membro quiser, edite à vontade (textos, cores, seções, depoimentos). Mantenha o checkout e o pixel.
3. Suba por FTP (Windows e Mac já têm curl):
   `curl --ftp-create-dirs -T "<app>/quiz/index.html" "ftp://HOST/public_html/<app>/quiz/index.html" --user "USUARIO:SENHA"`
   (repita para `ligacao` e `v3`).
4. Abra `https://DOMINIO/<app>/quiz/` e confira que carrega e que o botão leva ao checkout dele.

## 3. Upsell, downsell e combos
- Use a página baixada como modelo: copie a pasta, troque oferta, preço e checkout (cada oferta tem o seu link na Cakto).
- Nomes sugeridos: `<app>/upsell1`, `<app>/upsell2`, `<app>/downsell`, `<app>/combo`.
- Combo = vários apps do plano dele numa oferta só. Só ofereça o que ele realmente entrega.
- Suba igual ao passo 2.3 e ligue as páginas: checkout principal → upsell1 → (recusou) downsell.

## 4. Criativos (sempre NOVOS)
Crie de 5 a 10, cada um realmente diferente em **ângulo, gancho, visual e rosto**:
- ângulos para variar: inimigo comum, erro invisível, mito, dilema, custo oculto, objeção respondida, demonstração, comparação, história, POV, lista, urgência do contexto;
- para cada um: gancho (0–3 s), roteiro de 25–40 s (60–95 palavras), texto principal, título e descrição para a Meta;
- formato: vídeo vertical 9:16 com legenda, ou imagem 1080×1350;
- se houver ferramenta de imagem/vídeo conectada, gere; senão entregue o prompt pronto.

Regras duras (a Meta reprova e o Igor proíbe):
- só promete o que a página promete;
- nada de "ganhe X por mês", faturamento, número de vendas ou resultado de aluno;
- não cite preço no criativo (o preço muda); CTA = "toca em saiba mais";
- depoimento só sem número, e persona inventada só como hipótese ("imagina a Ana…").

## 5. Campanha na Meta (conector da Meta)
1. Objetivo **Vendas**, evento Compra no pixel do membro.
2. Destino: `https://DOMINIO/<app>/quiz/` (ou a página da Eva, se ele não tiver domínio).
3. Uma campanha, 1 conjunto aberto (Brasil, 25–65), orçamento que **ele** escolher (sugira a partir de R$ 30/dia).
4. Um anúncio por criativo.
5. **Crie tudo PAUSADO**, mostre o resumo e só ative quando ele disser "pode ativar".

## 6. Análise (depois de 3 dias rodando) — ValideAí
1. `dados_da_oferta` (período 7d): veredito, lucro, custo por venda x máximo, gargalo.
2. `criativos`: o que escalar, manter, ajustar ou pausar, e por quê.
3. `funil_da_pagina`: em que seção da página ou tela do quiz o público desiste.
4. Junte tudo e proponha no máximo 3 ações (ex.: pausar 2 criativos, criar 3 novos no ângulo que vendeu,
   reescrever a seção que vaza e subir de novo). Pergunte antes de mexer na campanha.
Para os números aparecerem, o código do ValideAí precisa estar nas páginas e o checkout conectado no ValideAí.

## 7. Fechamento
Entregue ao membro: links das páginas no ar, lista de criativos (arquivo .md), resumo da campanha (nome, orçamento, status) e o próximo passo:
"Deixa rodar 3 dias sem mexer; depois me pede a análise."
