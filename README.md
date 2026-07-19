# caroline.med.br

Landing page da **Dra. Caroline Silva** — medicina da dor ([@dra.silvacarol](https://www.instagram.com/dra.silvacarol/)).

Página estática única (`index.html`), hospedada no GitHub Pages e apontada para `caroline.med.br` (arquivo `CNAME`).

## Antes de publicar (obrigatório)

1. **WhatsApp** — troque todas as ocorrências de `wa.me/55DDDNUMERO` no `index.html` pelo número real, ex.:
   ```
   wa.me/5581999998888
   ```
   (código do país 55 + DDD + número, sem espaços). São 4 ocorrências; um busca-e-substitui resolve.
2. **CRM** — o CFM exige CRM com UF na publicidade médica (ex.: `CRM-PE 39.634`). Confirme a UF e, se houver, adicione o RQE da especialidade. Aparece no header, na seção "Sobre" e no rodapé.
3. **Foto** — na seção "Sobre" há um comentário `<!-- FOTO: ... -->` indicando onde trocar o monograma por um retrato (`foto-dra-caroline.jpg`). Foto profissional aumenta muito a conversão.
4. **Textos médicos** — os tratamentos, condições e respostas do FAQ são um ponto de partida e devem ser validados pela médica.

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
