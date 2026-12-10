# PedidoFlow

Sistema de pedidos para restaurantes e lanchonetes que coloca atendente, cozinha, entregador e gestor no mesmo fluxo, com o status de cada pedido visível em tempo real.

## O problema

Em muitos estabelecimentos, o pedido passa por papel, mensagem de WhatsApp e memória da equipe. O resultado é conhecido: item esquecido, tempo de preparo sem registro, entrega sem responsável claro e gestor sem número para decidir.

## Como funciona

1. **Atendente** registra o pedido com itens, observações e forma de pagamento.
2. **Cozinha** recebe o pedido na fila, confirma o início do preparo e marca quando está pronto.
3. **Entregador** vê os pedidos prontos, assume a entrega e confirma a conclusão.
4. **Gestor** acompanha tudo em um painel: pedidos por etapa, tempo médio de preparo, tempo de entrega e onde o fluxo trava.

## Status do pedido

`recebido` → `em preparo` → `pronto` → `saiu para entrega` → `entregue`

Cada mudança de status fica registrada com horário e responsável. Isso permite medir onde o tempo é gasto de verdade, em vez de discutir por impressão.

## O que o gestor enxerga

- Pedidos em aberto por etapa
- Tempo médio entre recebimento, preparo e entrega
- Pedidos atrasados e em qual etapa atrasaram
- Volume por horário e por dia da semana
- Itens mais pedidos

## Piloto

A primeira versão é um piloto para medir antes de automatizar: registrar o fluxo como ele acontece hoje, levantar a linha de base de tempo e erro, e só depois decidir o que vale automatizar.

## Estado do projeto

Em desenvolvimento. Este repositório documenta o desenho do sistema e evolui com o piloto.

## Autor

João Luis Feitosa Leite — analista de processos, automação e IA aplicada a operações.
Portfólio: https://joao-luisz.github.io/joao-luis-site
