# 🕵️‍♂️ Guia de Estudos: Ataques Man-in-the-Middle (MitM) e Análise de Tráfego

Este repositório documenta os conceitos fundamentais estudados na aula de **Man-in-the-Middle (MitM)** do Bootcamp de Cibersegurança da [Digital Innovation One (DIO)](https://dio.me), abrangendo interceptação de comunicações, análise de pacotes com **Wireshark**, conceitos de manipulação de rede (**ARP Spoofing**) e contramedidas defensivas.

---

## 🧭 1. O que é um Ataque Man-in-the-Middle (MitM)?

Um ataque **Man-in-the-Middle ("Homem no Meio")** é uma técnica de espionagem e interceptação na qual um atacante se posiciona secretamente entre duas partes legítimas que acreditam estar se comunicando diretamente (ex.: Cliente ⇄ Servidor).

```
Fluxo Normal:
[Cliente] <=====================================> [Servidor]

Fluxo Man-in-the-Middle:
[Cliente] <=====> [Atacante (Proxy/Relay)] <=====> [Servidor]
                    ↳ Lê, altera ou redireciona dados
```

### Principais Características e Riscos
* **Sequestro de Sessão e Proxy Oculto:** O invasor atua como retransmissor em tempo real, fingindo ser o servidor para o cliente e o cliente para o servidor.
* **Espionagem (Sniffing):** Captura de credenciais, tokens de sessão e dados sensíveis que trafegam sem criptografia.
* **Manipulação de Tráfego:** Alteração de informações em trânsito (ex.: troca de dados bancários ou injeção de links maliciosos).

---

## 🦈 2. Etapa 2: Análise de Tráfego com Wireshark

O **Wireshark** é o principal analisador de protocolos de rede (*packet sniffer*) open-source utilizado tanto por administradores de rede quanto por analistas de segurança (SOC / Blue Team).

### O que ele permite fazer na prática defensiva?
1. **Captura de Pacotes:** Monitorar interfaces de rede em tempo real ou abrir arquivos de captura (`.pcap` / `.pcapng`) de incidentes.
2. **Filtragem Precisa:** Isolar protocolos específicos (`http`, `arp`, `dns`, `tcp`) para investigar anomalias sem se perder no volume de tráfego.
3. **Inspeção Profunda:** Visualizar cabeçalhos das camadas TCP/IP (Ethernet, IP, TCP/UDP, Aplicação) e reconstruir fluxos de dados (*Follow TCP/HTTP Stream*).

### Sinais de Alerta no Wireshark para Detectar MitM
* **Anomalias de ARP:** Múltiplas respostas ARP (*ARP Spoofing*) associando o mesmo endereço IP (como o Gateway padrão) a endereços MAC diferentes.
* **Tráfego em Texto Claro:** Presença de credenciais visíveis em protocolos sem criptografia (HTTP, FTP, Telnet).

---

## 🔀 3. Etapa 3: Conceitos de Manipulação de Rede (Ettercap e ARP)

Ferramentas como **Ettercap** e **Bettercap** demonstram como redes locais (LAN) sem proteções podem ter o roteamento manipulado.

### Modos Conceituais de Operação (Visão Teórica)
* **Baseado em IP / MAC:** Filtragem e monitoramento direcionado por endereço lógico (IP) ou endereço físico da placa de rede (MAC).
* **ARP / PublicARP (*ARP Cache Poisoning*):** O protocolo **ARP** (que traduz IP em endereço MAC na rede local) não possui autenticação nativa. Em um ataque ARP, mensagens falsificadas associam o MAC do atacante ao IP do roteador/gateway, fazendo com que o tráfego da rede passe por ele antes de seguir ao destino.

---

## 🛡️ 4. Como Proteger Redes contra Ataques MitM

A mitigação de ataques Man-in-the-Middle exige proteção em múltiplas camadas (da camada física/enlace até a aplicação):

1. **Criptografia de Ponta a Ponta (HTTPS / TLS):**
   * Mesmo que o tráfego seja interceptado, o uso rigoroso de **HTTPS (TLS)** impede que o conteúdo seja lido em texto claro.
   * **HSTS (HTTP Strict Transport Security):** Impede ataques de *SSL Stripping* (downgrade forçado de HTTPS para HTTP).
2. **Segurança na Camada 2 (Switches Corporativos):**
   * **Dynamic ARP Inspection (DAI):** Recurso em switches gerenciáveis que valida pacotes ARP e descarta respostas falsificadas.
   * **DHCP Snooping:** Impede servidores DHCP falsos (*Rogue DHCP*) na rede local.
3. **Uso de VPNs em Redes Não Confiáveis:**
   * Em redes Wi-Fi públicas ou compartilhadas, uma **VPN** cria um túnel criptografado que protege o tráfego contra interceptação local.
4. **Substituição de Protocolos Legados:**
   * Trocar HTTP, FTP e Telnet por **HTTPS**, **SFTP** e **SSH**, além de validar rigorosamente certificados digitais (evitando ignorar alertas de certificado inválido no navegador).

---

## ⚖️ Aviso Ético
Todo o conteúdo documentado neste repositório tem finalidade exclusivamente educativa e defensiva, com foco na compreensão dos vetores de interceptação de rede e na aplicação de controles de proteção e monitoramento.
