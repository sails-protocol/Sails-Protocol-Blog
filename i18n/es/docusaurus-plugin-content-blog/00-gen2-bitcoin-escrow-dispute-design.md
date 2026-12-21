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

**En palabras:** si ambas partes cooperan, firman juntas. En caso de disputa, una persona arbitra el caso. La parte favorecida y al menos dos de los tres operadores designados firman la transacción. Los operadores verifican la decisión registrada y el destino autorizado; no vuelven a juzgar el caso. La parte perdedora no tiene que cooperar.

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

[Peach](https://peachbitcoin.com/terms-and-conditions/) es otro precedente cercano: documenta vías de disputa que la plataforma puede desbloquear para la parte favorecida. [Bisq 1](https://bisq.wiki/Dispute_Resolution_in_Bisq_1/) usa un depósito bajo el control de los dos traders y otro procedimiento para el arbitraje. [RoboSats](https://learn.robosats.org/docs/escrow/) usa facturas en espera de Lightning; [P2P.me](https://www.p2p.me/tnc) liquida USDC mediante contratos en Base. Son respuestas distintas, no una clasificación general.

## El costo de esta decisión

Separar la decisión de su ejecución limita el poder de una clave, pero no evita que un fallo arbitral sea equivocado. Dos operadores deben estar disponibles y comprobar los datos, lo que puede alargar una disputa. La parte favorecida también debe poder firmar o recuperar el acceso. Y tres claves no equivalen a tres operaciones independientes si todas dependen del mismo administrador o pueden verse afectadas por la misma caída.

Así abordamos el equilibrio entre autocustodia, una vía para resolver disputas y una experiencia sencilla. En una operación habitual, basta con las dos partes. En la excepción, la autoridad adicional tiene límites explícitos. Si falta alguna condición para mover los fondos, la interfaz debe explicar la espera, sin instar a pagar o firmar de nuevo.

## Qué vimos y qué queda por medir

Los informes internos de una versión candidata en regtest describen la reanudación tras cerrar el navegador y reiniciar el nodo, una liberación cooperativa con tres confirmaciones y la visualización de la decisión arbitral. Una prueba separada de reembolso interrumpido registró que la capacidad de la oferta se restableció una sola vez. Son observaciones preliminares de ingeniería en una red de prueba sin fondos reales; la evidencia de esa versión no está enlazada públicamente aquí. No constituyen una verificación independiente, y mostrar una decisión no demuestra la ejecución de la disputa con los operadores en la versión final.

Queremos medir **los pasos y el tiempo de una liberación normal** y **el tiempo de ejecución de una disputa cuando un operador no está disponible y la parte perdedora no coopera**, con operadores que no compartan los mismos puntos de fallo. Conviene separar la espera operativa de las confirmaciones de Bitcoin. Gen-2 aún no está disponible en producción.

Para integrar una cartera, consulta la [guía de integración del SDK Gen-2](https://github.com/sails-protocol/Sails-Protocol/blob/main/docs/SDK_GEN2_INTEGRATION.md).
