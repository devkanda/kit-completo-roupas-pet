# Negócio da Moda Pet A4 — versão 2.3 (novos bônus de costura)

Página estática em português do Brasil, sem dependências de sistema de build. Revisada a partir da versão 1.1 brasileira; a versão original continua separada.

## Publicação na Vercel

1. Extraia o ZIP. Coloque `index.html`, `vercel.json` e a pasta `assets/` juntos na raiz do projeto.
2. Importe na Vercel como site estático (framework **Other**, sem comando de build). A página inicial é `index.html`.
3. Abra a prévia publicada em seu celular e computador; confira imagens, respostas do FAQ e todos os botões antes de anunciar.

## Mudanças da versão 2.2 e 2.3

- Restaurados integralmente os cinco pontos de dor da versão brasileira original, mantendo o restante da copy enxuta.
- A apresentação de Camila Andrade usa a imagem `assets/atelie_costura_pet_v22.webp`, gerada com IA para ilustrar a atividade de costura, sem mostrar um rosto e sem representar Camila. A legenda esclarece a função ilustrativa.
- Dois bônus futuros foram anunciados conforme a escolha final do usuário: **Kit Passeio & Segurança** (Peitoral Colete + Porta-Saquinho Higiênico) e **Kit Datas Comemorativas** (Gorro de Natal + Gravata/Bandana Temática). Como o order bump já oferece um peitoral e uma guia, produza um peitoral estilo colete efetivamente distinto, sem confundir os dois materiais. Antes de liberar moldes de peitorais, verifique caimento, resistência e fixações das peças confeccionadas; não prometa proteção contra lesões ou desempenho de vendas sem testes ou dados.
- Oferta, cartões, FAQ, barra e CTA revisados para informar que quatro bônus estão disponíveis imediatamente e dois estão em desenvolvimento, sem custo adicional quando disponibilizados. O pacote de 11 PDFs e 126 páginas + planilha não mudou. Os novos bônus ainda precisam ser produzidos e entregues a quem comprar enquanto a promessa estiver publicada. Não há prazo artificial nem data de lançamento inventada.
- Checkout, preço, rastreamento, imagens de catálogo, depoimentos, manual, garantias e demais seções preservados.

## Antes de anunciar

- Combine internamente uma data realista para finalizar os dois novos bônus e um processo de liberação que contemple as compradoras anteriores (por exemplo, atualizar a pasta de entrega e avisá-las por e-mail). Atualize os cards e o FAQ quando os materiais forem disponibilizados. Não anuncie os novos bônus como disponíveis enquanto não estiverem prontos.

- Substitua o arquivo entregue às clientes pelo kit corrigido de **11 PDFs, 126 páginas A4, planilha Excel e leia-me**. A oferta informa 36 variações por tamanho, incluindo 3 tamanhos do gabarito/plano de corte de camas; 33 correspondem às categorias de roupas e acessórios.
- O checkout principal informado é `https://pay.cakto.com.br/tdrek7a_1407715`. O checkout foi aberto em 16/12/2026: produto e idioma corretos, valor base de **R$ 27,00** e **R$ 0,99 de taxa de serviço da Cakto**, total de **R$ 27,99** sem adicionais. A página informa a taxa. O order bump Aconchego & Passeio Pet em A4 (4 Moldes Inéditos + 12 Tags) é opcional e permanece somente na Cakto, pelo preço confirmado de R$ 12,90. Na verificação anterior, a descrição do bump mencionava R$ 14,90: alinhe esse texto na Cakto. Nenhuma compra foi realizada e nenhuma configuração da Cakto foi alterada. Se a taxa mudar, atualize os avisos na página.
- Pixel Meta configurado: **2042664129415600**. A página dispara `PageView` uma vez por carregamento e `CheckoutClick` (evento personalizado) nos dois links diretos para a Cakto, somente quando a visitante autoriza cookies de marketing. A preferência é guardada no navegador por até 180 dias e pode ser alterada pelo rodapé. Recusar não impede navegar ou comprar.
- Como a UTMify está vinculada à Cakto, não foi incluído um segundo script UTMify na página. Os links encaminham UTMs e identificadores reconhecidos de campanhas diretamente ao checkout. A página não dispara `InitiateCheckout` ou `Purchase`: confirme esses eventos na integração da Cakto/Meta e a atribuição de vendas na UTMify. O evento personalizado `CheckoutClick` serve para diagnóstico, não como uma compra.
- Caso troque o checkout, altere `CAKTO_CHECKOUT_URL` no início do HTML e os dois `href` identificados por `data-checkout="true"`.
- A garantia de 7 dias foi confirmada. O rodapé aponta para os termos e políticas oficiais da Cakto, orienta sobre o e-mail de suporte disponibilizado por ela e informa separadamente a medição pela Meta.
- Após publicar, teste no Gerenciador de Eventos da Meta: abra a página, recuse cookies e confirme ausência de eventos Meta na landing; em seguida, permita cookies e confirme um PageView; clique no checkout e valide CheckoutClick, InitiateCheckout (se configurado na Cakto) e, com uma compra legítima de teste, Purchase e atribuição na UTMify. O funcionamento de serviços externos e a deduplicação na integração não podem ser comprovados apenas pelo código da página.
- A calculadora continua disponível como opção de teste. Por padrão, `SHOW_SIMULATOR: false`; para exibi-la, altere para `true`.

## Alterações anteriores mantidas na versão 2.3

### Oferta e copy
- Preservadas a identidade visual azul-escura/verde, a proposta comercial de moda pet, as cinco chamadas para ação, o preço de R$ 27,00, os quatro bônus disponíveis, a garantia de 7 dias, a apresentação de Camila Andrade e as quatro conversas reais (mensagens inalteradas).
- Reduzidos os relatos de mercado, benefícios repetidos, títulos decorativos e textos da oferta. A calculadora foi desativada por padrão.
- FAQ esclarece a experiência básica de costura necessária (sem necessidade de experiência profissional ou modelagem). O material não é um curso do zero. Inclui a explicação sobre montagem das folhas A4 e sobre o plano de corte das camas.
- Evitadas afirmações de lucro garantido, resultados universais, escassez ou acesso vitalício não confirmado. O kit é digital; as clientes baixam e guardam os arquivos.

### Imagens e prévias
- Cinco referências visuais atualizadas: laço e gravata social comprida, regata de malha, capa de chuva sem capuz e com faixa abdominal, vestido com saia de camada única, camas com bordas contínuas e cantos arredondados.
- As três imagens de bandana, colete e moletom foram mantidas. As imagens são referências visuais geradas por IA, não fotos de protótipos costurados com os moldes; isso é informado uma única vez no catálogo. Recomenda-se substituí-las por fotos das peças efetivamente confeccionadas quando disponíveis.
- Mockup e seis prévias são renderizações das páginas reais do kit revisado. Incluem o novo manual de impressão e a folha de encaixe do tamanho GG.
- Os arquivos de imagem alterados têm nomes com sufixo `_v2`, para evitar reaproveitamento de cache de imagens antigas. WebP com dimensões declaradas; carregamento adiado fora da primeira dobra.

## Auditoria técnica

- Contagem das páginas confirmada diretamente no kit corrigido. Verificação de correspondência da oferta, grades, fotos de referência, 11 PDFs e 126 páginas.
- HTML analisado sem erros de parsing. Referências locais, prévias, IDs, âncoras e links de checkout conferidos. JavaScript validado por Node.js e testado em DOM simulado: FAQ (11 perguntas), lightbox (6 imagens, fechamento e teclado), calculadora ativada/desativada e casos positivo, negativo e zero, parâmetros de campanha, preferências de marketing, PageView e CheckoutClick, sem disparo de InitiateCheckout/Purchase pela landing.
- Regras responsivas revisadas: cards de catálogo em linha imagem/texto no celular, duas colunas de prévias em telas pequenas, grades de benefícios e bônus adaptáveis. Contraste do CTA verde melhorado. O Chrome local não estava operacional; não foi possível realizar uma inspeção final em navegador real neste ambiente. A versão 2.1 foi verificada em desktop no site publicado, incluindo funcionamento de CTAs, FAQ, prévias, carregamento da biblioteca Meta após consentimento e encaminhamento de UTMs. A nova versão 2.3 requer republicação e revisão visual em desktop e celular, além da confirmação dos eventos recebidos pela Meta. O destino real do checkout foi conferido separadamente, sem transação.
- O teste de caimento das peças físicas deve ser realizado pela responsável pelo material. A página não promete um resultado físico específico nem vendas garantidas.

## Recomendação de teste
Manter a versão brasileira anterior como controle. Comparar a nova página com o mesmo criativo, público, oferta e checkout. Avaliar visita à página, clique no checkout, início de checkout e compras com rastreamento consistente. O resultado de campanha é o que determina se a copy mais curta converte melhor.
