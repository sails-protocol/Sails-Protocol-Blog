---
slug: gen2-bitcoin-escrow-dispute-design
title: "¿Quien decide una disputa puede mover el bitcoin? Cómo diseñamos el escrow Gen-2 de Sails"
description: "Cómo Gen-2 separa la decisión de su ejecución, qué compromisos implica y qué muestran las pruebas locales."
date: 2026-12-20
tags: [protocol, architecture]
draft: false
---

El comprador marca el pago como enviado. El vendedor abre su aplicación bancaria y no ve el abono. El bitcoin ya está bloqueado. En ese momento, no basta con tener un botón para abrir una disputa. ¿Quién decide? ¿Quién puede mover los fondos? ¿Qué pasa si alguien no está disponible?

<!-- truncate -->

Gen-2 es la segunda generación del depósito en garantía de Sails para Bitcoin en cadena. Lo diseñamos para mantener sencillo el intercambio habitual y limitar el poder de cada persona cuando algo sale mal.

## Dos formas de liberar los fondos

El depósito en garantía bloquea temporalmente el BTC bajo reglas fijadas antes del depósito. El pago en moneda local se realiza por separado. Marcarlo como enviado no prueba que el vendedor lo haya recibido. Cuando hay acuerdo, comprador y vendedor firman juntos; ni el árbitro ni los operadores firman esa liberación.

```mermaid
flowchart TD
  A["BTC en garantía"] --> B{"¿Cooperan las partes?"}
  B -->|Sí| C["Comprador y vendedor firman"]
  B -->|Disputa| D["El árbitro decide; la parte favorecida y dos operadores firman"]
```

**En palabras:** si ambas partes cooperan, firman juntas. En caso de disputa, una persona arbitra el caso. La parte favorecida y al menos dos de los tres operadores designados firman la transacción. El nodo comprueba la decisión registrada y el destino autorizado antes de finalizar la transacción. Verificarlos en la propia herramienta de firma de los operadores sigue siendo un requisito del diseño, no una protección ya entregada. Los operadores no vuelven a juzgar el caso. La parte perdedora no tiene que cooperar.

## Una ventaja medible

El paralelo más directo es [Hodl Hodl](https://hodlhodl.com/blog/en/escrow-explained): su modelo documentado de disputa combina la clave de la plataforma con la de una de las partes. Gen-2 requiere dos claves operativas además de la firma de la parte favorecida. La diferencia se ve en dos situaciones:

| Durante una disputa | Modelo documentado de Hodl Hodl | Diseño de Sails Gen-2 |
| --- | --- | --- |
| Una clave operativa no está disponible | Falta la firma de la plataforma | Los otros dos operadores aún pueden firmar con la parte favorecida |
| Una clave operativa se ve comprometida | Junto con la firma de una de las partes, alcanza el umbral | Junto con la firma de una parte, aún falta otro operador |

```mermaid
flowchart LR
  A["Un operador no está disponible"] --> B["Los otros dos pueden firmar con la parte favorecida"]
  C["Dos operadores no están disponibles"] --> D["No se alcanza el umbral de firmas"]
```

**En palabras:** Gen-2 está diseñado para tolerar que un operador no esté disponible en la vía de disputa, pero no dos. Es una propiedad del umbral de firmas, no una medida de seguridad general ni de tiempos de atención.

[Peach](https://peachbitcoin.com/terms-and-conditions/) es otro precedente cercano: documenta vías de disputa que la plataforma puede desbloquear para la parte favorecida. [Bisq 1](https://bisq.wiki/dispute-resolution-in-bisq-1/) usa un depósito bajo el control de los dos traders y otro procedimiento para el arbitraje. [RoboSats](https://learn.robosats.org/docs/escrow/) usa facturas en espera de Lightning; [P2P.me](https://www.p2p.me/tnc) liquida USDC mediante contratos en Base. Son respuestas distintas, no una clasificación general.

## El costo de esta decisión

Separar la decisión de su ejecución limita el poder de una clave, pero no evita que un fallo arbitral sea equivocado. Dos operadores deben estar disponibles y comprobar los datos, lo que puede alargar una disputa. La parte favorecida también debe poder firmar o recuperar el acceso. Y tres claves no equivalen a tres operaciones independientes si todas dependen del mismo administrador o pueden verse afectadas por la misma caída.

Así abordamos el equilibrio entre autocustodia, una vía para resolver disputas y una experiencia sencilla. En una operación habitual, basta con las dos partes. En la excepción, la autoridad adicional tiene límites explícitos. Si falta alguna condición para mover los fondos, la interfaz debe explicar la espera, sin instar a pagar o firmar de nuevo.

## Qué vimos y qué queda por medir

La [suite pública de regtest en la revisión integrada](https://github.com/sails-protocol/Sails-Protocol/blob/405add2856dae8a9f2e0dd0cb9f7f0e65e266779/tests/regtest/gen2.regtest.ts) contiene escenarios reproducibles de liberación cooperativa (G2-C), ejecución de una decisión arbitral (G2-D), reorganización y reinicio (G2-F), y recuperación sin el nodo Sails (G2-REC). Son casos de prueba, no una afirmación de que los volvimos a ejecutar para este artículo ni evidencia de un recorrido completo en Market o una cartera independiente. Se utiliza una red de prueba y claves de prueba, sin fondos reales; las observaciones locales de interfaz todavía requieren evidencia reproducible e independiente.

Queremos medir **los pasos y el tiempo de una liberación normal** y **el tiempo de ejecución de una disputa cuando un operador no está disponible y la parte perdedora no coopera**, con operadores que no compartan los mismos puntos de fallo. Conviene separar la espera operativa de las confirmaciones de Bitcoin. Gen-2 aún no está disponible en producción.

## Qué pueden aprovechar otros equipos de Bitcoin

El problema de ingeniería original era la integración: ¿cómo puede una cartera incorporar el intercambio P2P sin reconstruir su sistema de custodia de claves ni implementar todo el depósito en garantía? Sails Protocol define las reglas de coordinación y liquidación; Sails P2P Trading SDK es la superficie de integración, y Sails Market es uno de sus consumidores. El trabajo de Gen-2 dio lugar a un [formato de solicitud de firma independiente de la blockchain](https://github.com/sails-protocol/Sails-Protocol/blob/405add2856dae8a9f2e0dd0cb9f7f0e65e266779/packages/sails-sdk/src/modules/escrow-signing.ts), con un [verificador específico de Bitcoin](https://github.com/sails-protocol/Sails-Protocol/blob/405add2856dae8a9f2e0dd0cb9f7f0e65e266779/packages/sails-sdk/src/modules/gen2-escrow-verifier.ts). La solicitud identifica la red, el escrow, la ronda de firma y la operación; la respuesta queda vinculada a esa solicitud. Una cartera compatible conserva el control de sus claves. Si no puede firmar por sí misma un escrow Gen-2, el diseño contempla un firmante compatible separado. El [módulo de liquidación del SDK](https://github.com/sails-protocol/Sails-Protocol/blob/405add2856dae8a9f2e0dd0cb9f7f0e65e266779/packages/sails-sdk/src/modules/settlement-gen2.ts) coordina la solicitud y la respuesta, sin exigir que la aplicación implemente la política de gasto.

Esta es la base del objetivo de integración plug-and-play, no una afirmación de que todas las carteras ya puedan utilizar Gen-2. Pagar o recibir BTC no equivale a firmar un escrow Taproot. Hay que probar la combinación de cartera, firmante, versión del SDK y nodo antes de ofrecer un depósito.

El mismo trabajo de arquitectura puede orientar a otros proyectos, aunque no desarrollen un mercado de intercambio de divisas P2P. Por ejemplo:

- **Equipos de carteras:** incorporar un flujo de compra y venta de Bitcoin a una cartera existente sin sustituir su modelo de custodia ni recrear el proceso de negociación y disputas.
- **Marketplaces y aplicaciones de pagos:** estudiar un escrow en Bitcoin para una compra o un servicio profesional cuya entrega pueda ser objeto de disputa. Una plataforma podría evaluar una política de ejecución con autoridad limitada en lugar de tener una clave unilateral de liberación. Cada aplicación tendría que definir su contrato, sus pruebas y su procedimiento de disputa; son posibles casos de uso, no productos Sails ya entregados.
- **Equipos de herramientas de firma y liquidación:** estudiar el rechazo de solicitudes para otra negociación u otra red, la recuperación tras perder un dispositivo y la conciliación después de un reinicio sin tratar los reintentos como pagos nuevos. Las [pruebas del firmante](https://github.com/sails-protocol/Sails-Protocol/blob/405add2856dae8a9f2e0dd0cb9f7f0e65e266779/packages/sails-sdk/tests/gen2-signer.test.ts), la [guía operativa de conciliación](https://github.com/sails-protocol/Sails-Protocol/blob/405add2856dae8a9f2e0dd0cb9f7f0e65e266779/docs/GEN2_SPEND_RECONCILIATION_RUNBOOK.md) y los [escenarios regtest](https://github.com/sails-protocol/Sails-Protocol/blob/405add2856dae8a9f2e0dd0cb9f7f0e65e266779/tests/regtest/gen2.regtest.ts) ofrecen puntos de partida concretos para ensayos independientes con claves y fondos de prueba.

Estas referencias apuntan a la revisión pública integrada el 28 de diciembre de 2026 ([lote 7, PR #1024](https://github.com/sails-protocol/Sails-Protocol/pull/1024)). Muestran implementación y escenarios de prueba que otros ingenieros pueden examinar y reproducir; no constituyen una nueva auditoría de seguridad, publicación en npm ni una prueba de interoperabilidad en producción. El siguiente reto es demostrar el recorrido completo con una cartera real de un integrador y operadores independientes. La [guía de integración del SDK Gen-2](https://github.com/sails-protocol/Sails-Protocol/blob/405add2856dae8a9f2e0dd0cb9f7f0e65e266779/docs/SDK_GEN2_INTEGRATION.md) describe las dos vías de firma propuestas y sus criterios de aceptación.
