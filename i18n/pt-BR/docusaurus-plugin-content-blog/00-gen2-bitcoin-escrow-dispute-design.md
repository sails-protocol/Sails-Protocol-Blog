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

**Em palavras:** quando os dois concordam, eles assinam. Se uma disputa precisar ser executada, o árbitro decide o mérito. A parte favorecida e pelo menos dois dos três operadores designados assinam a saída. Os operadores verificam a decisão registrada e o destino autorizado; não reabrem o julgamento. A parte que perdeu não precisa cooperar.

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

O [Peach](https://peachbitcoin.com/terms-and-conditions/) é um precedente próximo por ter caminhos de disputa que a plataforma pode desbloquear para a parte favorecida. O [Bisq 1](https://bisq.wiki/Dispute_Resolution_in_Bisq_1/) usa um escrow controlado pelos dois traders e outro procedimento para arbitragem. O [RoboSats](https://learn.robosats.org/docs/escrow/) usa faturas em espera no Lightning, e o [P2P.me](https://www.p2p.me/tnc) liquida USDC por contratos na Base. São respostas diferentes ao mesmo problema, em redes e modelos de operação distintos. A comparação não é um ranking geral.

## O preço dessa escolha

Separar decisão de execução reduz o poder de uma chave, mas não torna o julgamento mais justo. Dois operadores precisam estar disponíveis e conferir os dados antes de assinar. Isso pode alongar a disputa. A parte favorecida também precisa conseguir assinar ou recuperar seu acesso. E três chaves não significam três operações independentes: se tudo depende do mesmo administrador ou da mesma infraestrutura, uma única falha pode derrubar mais de um operador.

É assim que encaramos o trilema entre autocustódia, recurso em caso de disputa e simplicidade. Não tentamos maximizar os três em todos os passos. No dia a dia, o usuário não precisa conhecer a equipe de arbitragem. Na exceção, a autoridade adicional é limitada e explícita. E, se faltar uma condição para mover os fundos, a interface precisa explicar por que está aguardando, sem empurrar o usuário a pagar ou assinar de novo.

## O que já vimos e o que falta medir

Os relatos internos da candidata em regtest descrevem a retomada após fechar o navegador e reiniciar o nó, uma liberação cooperativa com três confirmações e a exibição da decisão de disputa. Um teste separado de reembolso interrompido registra que a capacidade da oferta voltou uma única vez. São observações preliminares de engenharia numa rede de testes sem valor real; as evidências dessa candidata não estão vinculadas publicamente aqui. Não são verificação independente, e exibir uma decisão não prova a execução da disputa com os operadores na versão final.

O próximo passo é medir **quantas ações e quanto tempo o caminho normal exige** e **quanto tempo a execução de uma disputa leva, com um operador indisponível e sem ajuda da parte perdedora**, usando operadores com falhas realmente separadas. Convém medir a espera operacional à parte das confirmações do Bitcoin. O Gen-2 ainda não está disponível em produção.

Para quem integra uma carteira, o [guia do SDK Gen-2](https://github.com/sails-protocol/Sails-Protocol/blob/main/docs/SDK_GEN2_INTEGRATION.md) é o ponto de partida técnico.
