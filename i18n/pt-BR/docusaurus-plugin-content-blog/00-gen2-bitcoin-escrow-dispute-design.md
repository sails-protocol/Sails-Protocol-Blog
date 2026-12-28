---
slug: gen2-bitcoin-escrow-dispute-design
title: "Quem decide uma disputa pode mover o bitcoin? Como o Sails desenhou o escrow Gen-2"
description: "Como o Gen-2 separa decisão e execução, o custo dessa escolha e o que os ensaios locais já mostraram."
date: 2026-12-20
tags: [protocol, architecture]
draft: false
---

O comprador marcou o pagamento como enviado. O vendedor abriu o banco e não viu o dinheiro. O bitcoin já está travado. Nesse momento, o que importa não é só se existe um botão de disputa. É saber quem pode decidir o caso, quem pode liberar os fundos e o que acontece se alguém não estiver disponível.

<!-- truncate -->

Foi para responder a essas perguntas que desenhamos o Gen-2, a segunda geração do escrow de Bitcoin on-chain do Sails. O objetivo é manter simples a negociação que dá certo e limitar o poder de cada pessoa quando ela dá errado.

## O que acontece com o BTC

O escrow é um depósito temporário na rede Bitcoin, com regras de movimentação definidas antes do depósito. O pagamento em moeda local acontece fora dele. Marcar um Pix como enviado não é a mesma coisa que confirmar que o vendedor recebeu o dinheiro. No caminho normal, comprador e vendedor assinam juntos para liberar o BTC. O árbitro e os operadores não assinam essa liberação.

```mermaid
flowchart TD
  accTitle: Dois caminhos de liberação
  accDescr: Quando as partes cooperam, elas assinam juntas. Na disputa, quem decide não é quem executa sozinho.
  A["BTC travado no escrow"] --> B{"As partes cooperam?"}
  B -->|Sim| C["Comprador + vendedor assinam"]
  B -->|Há disputa| D["Árbitro decide; parte favorecida + 2 de 3 operadores assinam"]
```

**Em palavras:** quando os dois concordam, eles assinam. Se uma disputa precisar ser executada, o árbitro decide o mérito. A parte favorecida e pelo menos dois dos três operadores designados assinam a saída. O nó verifica a decisão registrada e o destino autorizado antes de finalizar a transação. A conferência desses dados na própria ferramenta de assinatura dos operadores é uma exigência do desenho, ainda não entregue. Os operadores não reabrem o julgamento. A parte que perdeu não precisa cooperar.

## A vantagem que dá para medir

O paralelo mais direto é o [Hodl Hodl](https://hodlhodl.com/blog/en/escrow-explained): na disputa, a documentação descreve a chave da plataforma combinada com a de uma das partes. O Gen-2 exige duas chaves operacionais além da assinatura da parte favorecida. Isso muda dois resultados bem específicos:

| Situação no caminho de disputa | Hodl Hodl, no desenho documentado | Sails Gen-2, no desenho |
| --- | --- | --- |
| Uma chave operacional está indisponível | Falta a assinatura da plataforma | Os outros dois operadores ainda podem assinar com a parte favorecida |
| Uma chave operacional é comprometida | Com a assinatura de uma das partes, alcança o limiar de assinatura | Com a assinatura de uma parte, ainda falta outro operador |

```mermaid
flowchart LR
  A["Um operador indisponível"] --> B["Os outros dois podem assinar com a parte favorecida"]
  C["Dois operadores indisponíveis"] --> D["Não há assinaturas suficientes"]
```

**Em palavras:** no caminho de disputa, o Gen-2 foi desenhado para tolerar um operador indisponível, não dois. Isso mede o limiar, não o tempo de atendimento nem a segurança de cada implantação.

O [Peach](https://peachbitcoin.com/terms-and-conditions/) é um precedente próximo por ter caminhos de disputa que a plataforma pode desbloquear para a parte favorecida. O [Bisq 1](https://bisq.wiki/dispute-resolution-in-bisq-1/) usa um escrow controlado pelos dois traders e outro procedimento para arbitragem. O [RoboSats](https://learn.robosats.org/docs/escrow/) usa faturas em espera no Lightning, e o [P2P.me](https://www.p2p.me/tnc) liquida USDC por contratos na Base. São respostas diferentes ao mesmo problema, em redes e modelos de operação distintos. A comparação não é um ranking geral.

## O preço dessa escolha

Separar decisão de execução reduz o poder de uma chave, mas não torna o julgamento mais justo. Dois operadores precisam estar disponíveis e conferir os dados antes de assinar. Isso pode alongar a disputa. A parte favorecida também precisa conseguir assinar ou recuperar seu acesso. E três chaves não significam três operações independentes: se tudo depende do mesmo administrador ou da mesma infraestrutura, uma única falha pode derrubar mais de um operador.

É assim que encaramos o trilema entre autocustódia, recurso em caso de disputa e simplicidade. Não tentamos maximizar os três em todos os passos. No dia a dia, o usuário não precisa conhecer a equipe de arbitragem. Na exceção, a autoridade adicional é limitada e explícita. E, se faltar uma condição para mover os fundos, a interface precisa explicar por que está aguardando, sem empurrar o usuário a pagar ou assinar de novo.

## O que já vimos e o que falta medir

A [suíte pública de regtest na revisão integrada](https://github.com/sails-protocol/Sails-Protocol/blob/405add2856dae8a9f2e0dd0cb9f7f0e65e266779/tests/regtest/gen2.regtest.ts) contém cenários reproduzíveis de liberação cooperativa (G2-C), execução de uma decisão arbitral (G2-D), reorganização da cadeia e reinício (G2-F), e recuperação sem o nó Sails (G2-REC). São casos de teste, não uma afirmação de que os executamos novamente para este artigo nem prova da jornada completa no Market ou em carteira independente. O ambiente usa rede e chaves de teste, sem fundos reais; as observações locais da interface ainda exigem evidência reproduzível e independente.

O próximo passo é medir **quantas ações e quanto tempo o caminho normal exige** e **quanto tempo a execução de uma disputa leva, com um operador indisponível e sem ajuda da parte perdedora**, usando operadores com falhas realmente separadas. Convém medir a espera operacional à parte das confirmações do Bitcoin. O Gen-2 ainda não está disponível em produção.

## O que outros times de Bitcoin podem aproveitar

O problema de engenharia original era a integração: como uma carteira pode oferecer negociação P2P sem reconstruir seu cofre de chaves nem implementar todo o escrow do zero? O Sails Protocol define as regras de coordenação e liquidação; o Sails P2P Trading SDK é a camada de integração, e o Sails Market é um de seus consumidores. O trabalho do Gen-2 levou a um [formato de pedido de assinatura independente da blockchain](https://github.com/sails-protocol/Sails-Protocol/blob/405add2856dae8a9f2e0dd0cb9f7f0e65e266779/packages/sails-sdk/src/modules/escrow-signing.ts), com um [verificador específico de Bitcoin](https://github.com/sails-protocol/Sails-Protocol/blob/405add2856dae8a9f2e0dd0cb9f7f0e65e266779/packages/sails-sdk/src/modules/gen2-escrow-verifier.ts). O pedido identifica a rede, o escrow, a rodada de assinatura e a operação; a resposta fica vinculada àquele pedido. Uma carteira compatível mantém o controle de suas chaves. Se ela não puder assinar um escrow Gen-2 diretamente, o desenho prevê um assinador compatível separado. O [módulo de liquidação do SDK](https://github.com/sails-protocol/Sails-Protocol/blob/405add2856dae8a9f2e0dd0cb9f7f0e65e266779/packages/sails-sdk/src/modules/settlement-gen2.ts) coordena o pedido e a resposta, sem exigir que o aplicativo implemente a política de gasto.

Essa é a base da proposta de integração plug-and-play do SDK, não uma afirmação de que toda carteira já funciona com o Gen-2. Pagar ou receber BTC é diferente de assinar um escrow Taproot. É preciso comprovar a combinação de carteira, assinador, versão do SDK e nó antes de oferecer um depósito.

O mesmo trabalho de arquitetura pode orientar outros projetos, mesmo que não construam uma plataforma P2P de câmbio. Por exemplo:

- **Times de carteiras:** levar uma experiência de compra e venda de Bitcoin a uma carteira existente, sem substituir seu modelo de custódia nem recriar todo o fluxo de negociação e disputas.
- **Marketplaces e aplicações de pagamento:** estudar escrow em Bitcoin para uma compra ou um serviço profissional cuja entrega possa ser contestada. Uma plataforma pode avaliar uma política de execução com autoridade limitada em vez de deter uma chave unilateral de liberação. Cada aplicação ainda precisa definir o próprio contrato, as evidências e o processo de disputa; são possibilidades de uso, não produtos Sails já entregues.
- **Times de assinadores e infraestrutura de liquidação:** estudar a recusa de pedidos de assinatura de outra negociação ou rede, a recuperação após perda do dispositivo e a conciliação de uma liquidação depois de um reinício, sem tratar uma repetição como novo pagamento. Os [testes do assinador](https://github.com/sails-protocol/Sails-Protocol/blob/405add2856dae8a9f2e0dd0cb9f7f0e65e266779/packages/sails-sdk/tests/gen2-signer.test.ts), o [guia de conciliação](https://github.com/sails-protocol/Sails-Protocol/blob/405add2856dae8a9f2e0dd0cb9f7f0e65e266779/docs/GEN2_SPEND_RECONCILIATION_RUNBOOK.md) e os [cenários em regtest](https://github.com/sails-protocol/Sails-Protocol/blob/405add2856dae8a9f2e0dd0cb9f7f0e65e266779/tests/regtest/gen2.regtest.ts) oferecem pontos de partida concretos para experimentos independentes com chaves e fundos de teste.

As referências apontam para a revisão pública integrada em 28 de dezembro de 2026 ([lote 7, PR #1024](https://github.com/sails-protocol/Sails-Protocol/pull/1024)). Elas mostram implementação e cenários de teste que outros engenheiros podem estudar e reproduzir, não uma nova auditoria de segurança, publicação no npm ou prova de interoperabilidade em produção. O próximo desafio é demonstrar a jornada completa com uma carteira real de um integrador e operadores independentes. O [guia de integração do SDK Gen-2](https://github.com/sails-protocol/Sails-Protocol/blob/405add2856dae8a9f2e0dd0cb9f7f0e65e266779/docs/SDK_GEN2_INTEGRATION.md) descreve os dois caminhos de assinatura propostos e seus critérios de aceite.
