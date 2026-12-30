# NC Fisioterapia

Site de uma clínica de fisioterapia em Luziânia (GO), feito para ela ser encontrada no Google e receber agendamentos pelo WhatsApp.

**No ar:** https://ncfisioterapia.com.br

> **About in English.** One-page website for a physiotherapy clinic in Luziânia, Brazil. Built with Next.js, TypeScript, Tailwind CSS and GSAP, exported as static files and deployed to GitHub Pages by GitHub Actions. All content lives in a single typed file, visitors book an appointment through a pre-filled WhatsApp message, and the site stores no personal data.

<p align="center">
  <img src="docs/prints/computador.webp" alt="Topo do site no computador: o título Movimento com cuidado sobre fundo creme, com os botões Agendar pelo WhatsApp e Ver tratamentos" width="85%">
</p>

## O problema

A clínica tinha acabado de abrir. Precisava aparecer para quem procura fisioterapia na região e transformar a visita em conversa no WhatsApp, sem formulário que guardasse dados de paciente.

O conteúdo também tinha regra: a Resolução COFFITO 424/2013 exige nome e registro profissional à vista, e o projeto não usa depoimento, preço, antes e depois nem promessa de resultado.

## O que o site faz

- **Agendamento pelo WhatsApp:** um modal pede nome, tratamento, período e observação, monta a mensagem e abre o WhatsApp. Nada fica salvo no site.
- **Mensagem por tratamento:** cada serviço tem um botão que já leva o texto certo.
- **Como chegar:** mapa do Google e botões para Google Maps e Waze.
- **Busca local:** dados estruturados da clínica (endereço, horário, serviços, coordenadas), sitemap e robots gerados no build.
- **Sem foto, sem buraco:** enquanto a clínica não envia fotos, cada espaço mostra uma ilustração feita em código.

## Stack

| Tecnologia | Por que |
| --- | --- |
| Next.js 16 e React 19 | Componentes no desenvolvimento e site estático na entrega |
| TypeScript | O conteúdo é tipado, então erro de preenchimento aparece antes de publicar |
| Tailwind CSS 4 | Cores e espaçamentos da marca num lugar só |
| GSAP e ScrollTrigger | Animações ligadas à rolagem da página |
| GitHub Actions e Pages | Publica a cada push na `main`, sem custo de hospedagem |

## Decisões técnicas

- **Conteúdo em um arquivo só.** Dados e textos ficam em [`clinica.ts`](site/src/content/clinica.ts), e os componentes não têm texto fixo.
- **O build protege a clínica.** Um [script](site/scripts/check-conteudo.mjs) roda antes do build e barra a publicação se faltar o nome da responsável ou o CREFITO. Outros campos sem confirmação ficam fora da página.
- **Título rápido.** A entrada do topo é CSS puro, para não esperar o JavaScript carregar.
- **Mapa sob demanda.** O Google Maps só carrega quando a pessoa chega perto dele. A altura já fica reservada, então a página não pula.
- **Acessibilidade.** O modal prende o foco, fecha com Esc e devolve o foco a quem o abriu. Quem pede menos movimento vê a página sem as animações de rolagem.

## Rodar localmente

```bash
cd site
npm install
npm run dev
```

Depois abra http://localhost:3000. O projeto não usa variáveis de ambiente obrigatórias.

| Comando | O que faz |
| --- | --- |
| `npm run build` | Gera o site estático em `site/out` |
| `npm run lint` e `npm run typecheck` | Conferem o código |
| `npm run conteudo` | Lista os campos que a clínica ainda não confirmou |

Como editar conteúdo, trocar fotos e cuidar do domínio está no [manual do site](site/README.md).

## Estrutura

```
.github/workflows/   publicação no GitHub Pages
docs/prints/         imagens deste README
site/
  scripts/           checagem de conteúdo e geração de ícones
  src/app/           página, metadados, sitemap e robots
  src/components/    seções da página e peças de interface
  src/content/       dados e textos da clínica
  src/lib/           animações, SEO e links do WhatsApp
```

## Créditos

- Padrões de animação e composição inspirados na landing page `cairn-agents-landing` (licença MIT).
- Fontes Cormorant Garamond e Inter, do Google Fonts. Ícones Lucide.

## Autor

Pedro Augusto Gomes Peres · [github.com/ppedrogomes18](https://github.com/ppedrogomes18) · [LinkedIn](https://www.linkedin.com/in/pedroaugustoperes)

## Direitos

O código está publicado como portfólio. A marca, o logo e os textos pertencem à NC Fisioterapia.
