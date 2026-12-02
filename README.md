# Método Escala

Landing de apresentação de infoproduto + checkout estruturado (99Freelas · projeto 801671).

index.html apresenta o produto (painel animado, módulos, bônus, oferta, garantia) e checkout.html tem 3 etapas com validação de CPF, Pix, cartão com visual do cartão, boleto, order bump e cupom (teste: ESCALA10). O pagamento é simulado e conecta com o gateway escolhido.

## Tecnologia
- HTML, CSS e JavaScript, sem build: publica direto na Vercel (Framework: Other).
- Animações: GSAP + ScrollTrigger e rolagem suave com Lenis (arquivos locais em `assets/js`).
- Fontes locais em `assets/fonts` (carregam rápido e sem depender do Google Fonts).
- Mobile first, sem rolagem horizontal (testado em 360 px, 390 px e 1366 px) e respeita `prefers-reduced-motion`.

## Publicar
1. Na Vercel: **Add New › Project › Import** este repositório.
2. Framework Preset: **Other**. Sem comando de build.
3. Deploy.

> Prévia de layout feita por Breno Silveira Leal. Textos, fotos (Unsplash) e números são ilustrativos e serão trocados pelo conteúdo real do cliente.
