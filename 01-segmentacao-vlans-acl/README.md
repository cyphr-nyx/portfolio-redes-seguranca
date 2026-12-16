# Projeto 01: Segmentação de Rede Corporativa e Controle de Acesso (VLANs + ACL)

## Objetivo
Simular a infraestrutura de rede de uma empresa segmentada por departamentos (TI, Visitantes e Financeiro) utilizando VLANs, roteamento *Router-on-a-Stick* e Listas de Controle de Acesso (ACLs) para mitigar riscos de segurança.

## Topologia
![Topologia da Rede](topologia.png)

## Tecnologias e Conceitos Aplicados
* **Cisco Packet Tracer**
* **VLANs (IEEE 802.1Q):** Isolamento lógico de domínios de broadcast.
* **Router-on-a-Stick:** Roteamento Inter-VLAN através de sub-interfaces.
* **ACL Estendida (Access Control List):** Filtragem de pacotes na camada de rede.

## Visão de Segurança (Foco em SOC / Blue Team)
Em ambientes corporativos, redes de visitantes ou dispositivos não gerenciados representam um alto vetor de ataque. A implementação da ACL `BLOQUEIO_VISITANTES` na sub-interface `Gig0/0.20` garante que, mesmo que um dispositivo na rede de visitantes seja comprometido por malware, o atacante não conseguirá realizar **movimento lateral** ou varreduras contra os servidores críticos do departamento Financeiro.

## Testes de Validação

### 1. Conectividade Autorizada (TI -> Financeiro)
O setor de TI possui permissão para administrar o servidor financeiro:
![Teste TI](print-ping-ti.png)

### 2. Bloqueio de Acesso Indevido (Visitantes -> Financeiro)
O tráfego originado na VLAN 20 com destino à VLAN 30 é descartado pelo roteador:
![Teste Bloqueio](print-ping-visitante.png)
