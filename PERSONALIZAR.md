# Personalizar: Márcio Barber Shop

## O que é este site

Página única para a Márcio Barber Shop (São Miguel, Juazeiro do Norte, CE), focada em levar o visitante ao WhatsApp. HTML, CSS e JavaScript nativos, sem build. Abra o `index.html` no navegador ou publique a pasta inteira.

**Status: prévia comercial.** A página está com `noindex, nofollow`.

## Arquivos

| Arquivo | Para que serve |
|---|---|
| `index.html` | Página completa (estilos e script internos) |
| `assets/img/ambiente.svg`, `corte.svg`, `barba.svg` | Ilustrações provisórias da galeria |
| `assets/img/favicon.svg` | Ícone provisório com a letra M (não é a logo) |
| `assets/fonts/` | Cinzel e DM Sans, com as licenças SIL OFL |

Publique a pasta `assets` junto com o `index.html`.

## Dados usados na página

- WhatsApp: (88) 99382-7732 (`5588993827732`)
- Instagram: https://www.instagram.com/marcio_barber.shop/
- Endereço: Rua São Benedito, 595, São Miguel, Juazeiro do Norte, CE, 63050-090
- Google: 4,9 estrelas, 67 avaliações na data da pesquisa
- Slogan: A diferença está nos detalhes. Expressão: #VemParaCá

## Pendências para confirmar com o responsável

- [ ] **Logo original** em alta resolução. Trocar o nome tipográfico (`.logo`, no topo e no rodapé) e o `favicon.svg`.
- [ ] **Fotografias autorizadas** do ambiente, de um corte e de uma barba.
- [ ] **Valores dos serviços.** Hoje os cards levam ao WhatsApp.
- [ ] **Horários definitivos.** Os atuais vieram da pesquisa no Google (tabela em `#local`).
- [ ] **CEP** 63050-090.
- [ ] **Depoimento** "Top, melhor barbearia da cidade.": pedir autorização ou remover o bloco `<figure>` da seção de avaliações.
- [ ] **Outros depoimentos** autorizados, se houver.
- [ ] **Nota e quantidade de avaliações:** atualizar antes de publicar (aparecem no hero e na seção de avaliações).
- [ ] **História da empresa e equipe** (seção "Nossa identidade").
- [ ] **CNPJ**, se quiser exibir no rodapé.
- [ ] **Link oficial do perfil no Google.** Hoje o botão abre uma pesquisa. Ao trocar, ajustar também o aviso abaixo do botão.
- [ ] **Domínio definitivo.**

## Como trocar as fotos

1. Salve em `assets/img/` em WebP, 800 x 600 (4:3), de preferência abaixo de 120 KB cada.
2. Troque o `src` das três imagens da seção "Inspirações" e escreva um `alt` que descreva a foto.
3. Mantenha `width`, `height` e `loading="lazy"`.
4. Se todas forem fotos reais e autorizadas, remova a frase "Imagens ilustrativas para apresentação do conceito." e revise a linha de apoio da seção.

## Antes de publicar a versão definitiva

- [ ] Remover a tag `<meta name="robots" content="noindex, nofollow">`.
- [ ] Adicionar `og:url`, `og:image` e a tag canonical com o domínio final.
- [ ] Completar o JSON-LD com `url`, `image` e, depois de confirmados, os horários (`openingHoursSpecification`).
- [ ] Clicar em todos os botões de WhatsApp, no Instagram e no Google Maps.
- [ ] Conferir a página em 320px, 390px e no computador.
