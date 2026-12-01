# caroline.med.br

Landing page da **Dra. Caroline Silva** — medicina da dor ([@dra.silvacarol](https://www.instagram.com/dra.silvacarol/)).

Página estática única (`index.html`), hospedada no GitHub Pages e apontada para `caroline.med.br` (arquivo `CNAME`).

## Versão nova em `/v2` (prévia)

A pasta `v2/` é uma versão nova da página, publicada em `https://caroline.med.br/v2/` só para revisão: não tem link a partir da página principal e tem `noindex` (fica fora do Google). A página principal (`index.html` na raiz) continua igual.

O que muda na v2: foto da médica no topo, seção "Onde atende" (presencial e online), "Sobre" com formação e registro, respostas diretas no FAQ, imagem de preview para WhatsApp/Instagram, foto 14× mais leve, contraste dos textos dourados corrigido e cada botão de WhatsApp identificado no Analytics.

## Antes de promover a v2 (obrigatório)

Todo dado ainda não confirmado está marcado em `v2/index.html`: no corpo da página como `<mark class="todo">` (aparece destacado em amarelo) e no `<head>`/JSON-LD como `[PREENCHER: ...]`. Para listar tudo:

```sh
grep -n 'class="todo"\|PREENCHER' v2/index.html
```

Esse comando vazio é necessário, mas não basta: os itens 6 e 7 abaixo não estão destacados.

1. **CRM com UF** — o CFM exige CRM com UF na publicidade médica (`CRM-UF 39.634`). Aparece no header, na foto do hero, em "Sobre" e no rodapé.
2. **RQE** — se ela tiver RQE em Medicina da dor, preencher o número (hero, "Sobre", rodapé). Se não tiver, remover o RQE e rever com ela como a página apresenta "Medicina da dor".
3. **Local** — cidade/UF, nome da clínica, endereço, dias e horários. Aparece no `<title>`, na meta description, no JSON-LD, no hero, em "Onde atende", no CTA final e no rodapé. Trocar também o link "Ver no mapa" (`query=PREENCHER-endereco-da-clinica`).
4. **Formação** — em "Sobre", cada linha do quadro (Formação, Residência, Área de atuação, Registro) afirma um fato: preencher o valor ou **apagar a linha inteira** se não se aplicar.
5. **Frase da médica** — uma ou duas frases, na voz dela, para a citação em "Sobre".
6. **Textos novos, sem destaque, para ela aprovar** — o `<title>` (perdeu "moderno"); o título "Medicina não se faz com pressa." em "Sobre"; toda a seção "Onde atende" (título "No consultório ou por videochamada" e o texto do cartão Online); o parágrafo do CTA final ("A equipe da Dra. Caroline responde pelo WhatsApp e ajuda você a encontrar o melhor horário."); a segunda frase da resposta sobre convênio.
7. **Textos médicos** — os tratamentos, condições e respostas do FAQ são um ponto de partida e devem ser validados pela médica (inclusive a duração da consulta e a resposta sobre convênio, que são sugestões).

### Promover a v2 para a página principal

1. Mover `v2/index.html`, `v2/foto-dra-caroline.jpg`, `v2/og-image.jpg` e `v2/apple-touch-icon.png` para a raiz (substituindo os atuais) e apagar a pasta `v2/`.
2. No `<head>`, trocar `<meta name="robots" content="noindex, nofollow" />` por `<link rel="canonical" href="https://caroline.med.br/" />`.
3. Remover `/v2` de todas as URLs: `grep -n '/v2/' index.html`.

## Imagens (v2)

- `foto-dra-caroline.jpg` — 900 px de largura, 141 KB (o original de 1435 px, 1,98 MB, continua na raiz).
- `og-image.jpg` — 1200×630, preview ao compartilhar o link no WhatsApp/Instagram. Mostra nome, "Medicina da dor" e o domínio, sem CRM.
- `apple-touch-icon.png` — ícone ao salvar o site na tela inicial do iPhone.

## Analytics

Na v2, cada botão de WhatsApp tem um `data-cta` (`header`, `hero`, `sinais`, `presencial`, `online`, `final`), enviado no evento `whatsapp_click` como `cta_location`. Parâmetros de evento personalizados normalmente só aparecem nos relatórios do GA4 depois de registrados como dimensão personalizada (**Admin → Definições personalizadas**, escopo evento, parâmetro `cta_location`). Visitas à prévia aparecem no GA com o caminho `/v2/`.

## Publicar no GitHub Pages

1. Commit e push para o branch `main` deste repositório (`caracaroli.github.io`).
2. No GitHub: **Settings → Pages** → Source: `Deploy from a branch`, branch `main`, pasta `/ (root)`.
3. Em **Custom domain**, o valor `caroline.med.br` já será lido do arquivo `CNAME`. Marque **Enforce HTTPS** assim que o certificado for emitido (pode levar alguns minutos após o DNS propagar).

## DNS (no provedor do domínio caroline.med.br)

| Tipo  | Nome | Valor |
|-------|------|-------|
| A     | @    | 185.199.108.153 |
| A     | @    | 185.199.109.153 |
| A     | @    | 185.199.110.153 |
| A     | @    | 185.199.111.153 |
| CNAME | www  | caracaroli.github.io |

Domínios `.med.br` são registrados no Registro.br — a edição de DNS é feita lá, em "Editar zona".

## Instagram

Bio sugerida (link da bio → `https://caroline.med.br`):

```
CRM 39.634
Consulta com escuta de verdade, sem pressa
✨ Dor crônica não precisa ser sua rotina
Atendimento presencial e online
Agende ↓
```
