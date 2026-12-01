# Lab NN · Título do lab

> **Domínio:** 2.0 Network Access · **Ferramenta:** Packet Tracer (versão) · **Data:** mm/aaaa

## Objetivo

O que este lab demonstra, em 2 ou 3 linhas.

## Topologia

![Topologia](topologia.png)

| Dispositivo | Interface | Endereço IP | Máscara | Gateway |
|---|---|---|---|---|
| R1 | G0/0 | 192.168.10.1 | 255.255.255.0 | — |
| PC1 | Fa0 | 192.168.10.10 | 255.255.255.0 | 192.168.10.1 |

## Configuração

Só os trechos que importam, com um comentário do que cada um faz. As configs completas estão em [`configs/`](configs/).

```
SW1(config)# vlan 10
SW1(config-vlan)# name VENDAS
```

## Verificação

Os comandos `show` que provam que funcionou, com a saída.

```
SW1# show vlan brief
```

## Troubleshooting

O que deu errado no caminho e como eu resolvi.

## O que aprendi

Os pontos principais, com as suas palavras.

## Arquivos

- `topologia.png`: print da topologia
- `lab.pkt`: arquivo do Packet Tracer
- `configs/`: `show running-config` de cada equipamento
