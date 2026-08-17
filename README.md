# Structura Engenharia — Landing Page

Landing page institucional para captação de leads de uma empresa de engenharia civil, direcionada ao WhatsApp. Single-file (HTML + CSS + JS inline), mobile-first, sem dependência de build.

## Stack

- **Bootstrap 5.3** (CDN) — grid e componentes (offcanvas)
- **Bootstrap Icons 1.10.5** (CDN) — ícones de interface
- **Google Fonts** — Montserrat (títulos) e Open Sans (corpo)
- Sem framework JS, sem build step — é um único arquivo `.html` que roda em qualquer lugar

## Estrutura da página

| Seção | Descrição |
|---|---|
| Header | Logo (skyline em SVG) + botão WhatsApp + menu hambúrguer, fixo no topo (`sticky-top`) |
| Menu offcanvas | Abre pelo hambúrguer; links de âncora para Início, Especialidades, Diferenciais e Contato |
| Hero | Título, subtítulo e CTA "Solicitar Orçamento Técnico" sobre imagem de fundo com overlay |
| Especialidades | 3 cards (Reforço Estrutural, Reformas Residenciais, Laudos Técnicos ART) com ícones SVG customizados em duas cores e divisórias entre colunas |
| Autoridade e Confiança | Bloco navy arredondado com selo institucional CREA-SP, texto de credibilidade e 3 diferenciais (Segurança, Qualidade, Normas Técnicas) |
| Estatísticas | 4 colunas (+500 Obras, 15+ Anos, 100% ART, Atendimento SP e Região) com divisórias |
| CTA final | Banner clicável, leva direto ao WhatsApp |
| WhatsApp flutuante | Botão fixo no canto inferior direito, visível em toda a navegação |

## ⚙️ Configuração antes de publicar

Existem 3 coisas que **precisam** ser trocadas antes de colocar no ar:

### 1. Número de WhatsApp
Usa um número de exemplo (`5511999999999`) em **4 lugares**: botão do header, menu offcanvas, CTA do hero, CTA final e botão flutuante. Procure por `wa.me/5511999999999` e substitua pelo número real no formato `55DDDNÚMERO` (sem espaços, sem `+`).

### 2. Selo CREA-SP
O emblema circular (navy + dourado) ao lado de "CREA-SP" é um **placeholder genérico** que criei para representar visualmente um selo institucional — não é uma reprodução do selo oficial do conselho. Se a empresa é de fato registrada, troque pelo emblema real (procure por `crea-badge-wrap` no CSS/HTML).

### 3. Imagem do hero
O fundo do hero usa uma foto de banco (Unsplash) como placeholder. Recomendado trocar por uma foto real de obra ou equipe da Structura — a propriedade fica em `.hero-section` no CSS, dentro do `background`.

## Menu offcanvas

O ícone de hambúrguer no header abre um menu lateral funcional (componente `offcanvas` do Bootstrap), com âncoras para as seções:

| Link | Aponta para |
|---|---|
| Início | `#inicio` (hero) |
| Especialidades | `#especialidades` |
| Diferenciais | `#autoridade` |
| Contato | `#contato` (CTA final) |

Se adicionar ou renomear seções, lembre de manter os `id`s correspondentes.

## Personalização visual

Cores e tipografia centralizadas em variáveis CSS no topo do `<style>`:

```css
:root {
    --structura-navy: #0A1A33;
    --structura-navy-light: #10264a;
    --structura-orange: #F5821F;
    --structura-orange-hover: #d96f10;
    --structura-gold: #D4A017;
    --text-dark: #212529;
    --bg-light: #F1F3F5;
}
```

Trocar essas variáveis já atualiza botões, ícones, títulos e o bloco de autoridade de forma consistente.

## Rastreamento (Meta Pixel)

Esta versão **ainda não tem** o Meta Pixel implementado. Se quiser, posso adicionar seguindo o mesmo padrão usado no projeto da SolarTech: base code no `<head>` + evento `Contact` disparado nos pontos de clique do WhatsApp (header, hero, CTA final, botão flutuante), cada um com um `content_name` diferente para comparar performance por CTA.

## Como testar localmente

Não precisa de servidor nem instalação — é um HTML estático:

1. Abra o arquivo `.html` direto no navegador, **ou**
2. Sirva localmente para evitar bloqueios de CORS em alguns navegadores:
   ```bash
   python3 -m http.server 8000
   ```
   e acesse `http://localhost:8000`

Vale testar o menu offcanvas e os links de âncora em um celular real, além dos 4 CTAs de WhatsApp.

## Deploy

Por ser um único arquivo estático, pode ser hospedado em qualquer lugar sem configuração extra: Netlify, Vercel, GitHub Pages, Cloudflare Pages, ou até um bucket S3/CDN simples.

## Checklist antes de publicar

- [ ] Trocar número de WhatsApp nos 4 pontos
- [ ] Trocar/validar o selo CREA-SP pelo emblema real (se aplicável)
- [ ] Trocar imagem de fundo do hero
- [ ] Revisar textos de especialidades, diferenciais e estatísticas (+500, 15+, 100%)
- [ ] Testar o menu offcanvas e as âncoras em um celular real
- [ ] Testar os CTAs de WhatsApp em um celular real
- [ ] Conferir `<title>` e `meta description` para SEO
- [ ] (Opcional) Implementar Meta Pixel para rastrear conversões
