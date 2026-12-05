# 🛡️ Laboratório de Alta Disponibilidade: HSRP + OSPF

Projeto prático desenvolvido no **Cisco Packet Tracer** com o objetivo de implementar redundância de gateway e roteamento dinâmico, garantindo a continuidade do acesso à internet (`8.8.8.8`) para a rede local mesmo em caso de falha de um roteador de borda ou link WAN.

---

## 🗺️ Topologia da Rede

![Topologia da Rede](Topologia.png)


---

## 📋 Tabela de Endereçamento IP

| Dispositivo | Interface | Endereço IP | Máscara | Função |
| :--- | :--- | :--- | :--- | :--- |
| **R1 (Ativo)** | `G0/0` | `10.0.1.2` | `255.255.255.252` (`/30`) | Link WAN (ISP) |
| **R1 (Ativo)** | `G0/1` | `192.168.10.2` | `255.255.255.0` (`/24`) | LAN / HSRP Ativo |
| **R2 (Standby)** | `G0/0` | `10.0.2.2` | `255.255.255.252` (`/30`) | Link WAN (ISP) |
| **R2 (Standby)** | `G0/1` | `192.168.10.3` | `255.255.255.0` (`/24`) | LAN / HSRP Standby |
| **Gateway Virtual** | HSRP Grp 10 | `192.168.10.1` | `255.255.255.0` (`/24`) | Gateway Padrão da LAN |
| **ISP** | Links WAN | `10.0.1.1` / `10.0.2.1` | `255.255.255.252` (`/30`) | Provedor / OSPF Área 0 |
| **Servidor Externo** | `Fa0` | `8.8.8.8` | `255.255.255.0` (`/24`) | Destino de Teste (Internet) |
| **PC1** | `Fa0` | `192.168.10.x` | `255.255.255.0` (`/24`) | Host de Teste (GW: `192.168.10.1`) |

---

## ⚙️ Tecnologias e Protocolos Utilizados

* **HSRP (Hot Standby Router Protocol):** Configurado no Grupo 10 entre `R1` e `R2` com o IP virtual `192.168.10.1`. Elimina o ponto único de falha na rede interna, permitindo que o `R2` assuma o tráfego automaticamente caso o `R1` fique indisponível.
* **OSPF (Open Shortest Path First):** Roteamento dinâmico configurado na **Área 0** entre os roteadores de borda e o ISP. Permite a descoberta automática de rotas e reconvergência rápida em caso de queda de link.
* **Switching (Camada de Acesso):** Configuração de portas em modo `access` para integração dos hosts finais aos roteadores de borda.

---


## 🎥 Teste de Failover na Prática

(Tst.mp4)

**Cenário validado:**
1. Ping contínuo (`ping -t 8.8.8.8`) iniciado a partir do `PC1` trafegando pelo `R1` (Ativo).
2. Simulação de falha crítica no `R1`.
3. Transição automática do HSRP (`Standby -> Active`) no `R2` e restabelecimento da conectividade sem intervenção manual.

---

## 🔧 Troubleshooting Realizado

Durante a implementação e validação do laboratório, foram diagnosticados e corrigidos os seguintes pontos:

* **Divergência de máscara de sub-rede na WAN:** A interface `G0/0` do `R1` estava configurada como `/24` em vez de `/30`, impedindo o fechamento direto de adjacência OSPF com o ISP e forçando o desvio de tráfego pelo `R2`. Corrigido para `255.255.255.252` e validado via `show ip route`.
* **Restauração de interface LAN:** Reconfiguração do endereçamento IP e ativação (`no shutdown`) da interface `G0/1` do `R1` para normalização do estado `Active` no HSRP.
* **Validação de conectividade ponta a ponta:** Isolamento de falhas entre a camada de acesso (switch) e o gateway virtual até a estabilização do teste de failover.

---

## 🚀 Como executar o projeto

1. Baixe o arquivo `.pkt` disponível neste repositório.
2. Abra o arquivo utilizando o **Cisco Packet Tracer**.
3. No `PC1`, abra o *Command Prompt* e execute `ping -t 8.8.8.8`.
4. Desconecte o cabo ou desative a interface do `R1` para observar o failover automático para o `R2`.
