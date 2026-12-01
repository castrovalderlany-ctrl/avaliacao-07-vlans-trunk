# Avaliação 07 — Configurações de VLANs tipo Trunk

## 1. Identificação
Curso: Curso Superior de Tecnologia em Redes de Computadores
Disciplina: Comutação de Redes Locais
Atividade: Avaliação 07 — Prática de Simulação de Ambiente Hierárquico: Configurações de VLANs tipo Trunk
Aluno: Valderlany de Castro
Ferramenta utilizada: Cisco Packet Tracer 9.0.1
Arquivo da simulação: [`atividade-7-vlans-trunk.pkt`](atividade-7-vlans-trunk.pkt)

## 2. Objetivo
Configurar o entroncamento (**modo trunk**) nas portas que interligam os switches nas camadas de **Acesso**, **Distribuição** e **Núcleo**. Os trunks devem permitir o tráfego das VLANs criadas na Avaliação 06:

* **VLAN 10 — Alunos**
* **VLAN 20 — Visitantes**

## 3. Topologia

![Topologia](evidencias/topologia.png)

```mermaid
flowchart TB
    R[Router0] -- "Fa0/0 ↔ Fa9/1" --- C1[SW-CORE-01]
    R -- "Fa0/1 ↔ Fa9/1" --- C2[SW-CORE-02]
    C1 == "TRUNK 10,20 · Gig5/1–Gig8/1 (4 enlaces)" === C2
    C1 == "TRUNK 10,20 · Gig1/1, Gig2/1" === D1[SW-DIST-01]
    C2 == "TRUNK 10,20 · Gig1/1, Gig2/1" === D2[SW-DIST-02]
    D1 == "TRUNK · Gig5/1 ↔ Gig0/1" === E1[SW-EDGE-01]
    D1 == "TRUNK · Gig6/1 ↔ Gig0/1" === E2[SW-EDGE-02]
    D2 == "TRUNK · Gig5/1 ↔ Gig0/1" === E3[SW-EDGE-03]
    D2 == "TRUNK · Gig6/1 ↔ Gig0/1" === E4[SW-EDGE-04]
    E1 -- "VLAN 10" --- PC1
    E1 -- "VLAN 20" --- L1[Laptop1]
    E2 -- "VLAN 10" --- PC2
    E2 -- "VLAN 20" --- L2[Laptop2]
    E3 -- "VLAN 10" --- PC3
    E3 -- "VLAN 20" --- L3[Laptop3]
    E4 -- "VLAN 10" --- PC4
    E4 -- "VLAN 20" --- L4[Laptop4]
```

## 4. Pesquisa: enlaces trunk e IEEE 802.1Q

* **Trunk:** enlace entre switches que transporta o tráfego de **várias VLANs** por um único cabo.
* **IEEE 802.1Q:** padrão de encapsulamento que insere uma **tag de 4 bytes** no quadro Ethernet, entre o MAC de origem e o EtherType. Essa tag contém o **VLAN ID** (12 bits) e a prioridade (PCP, 3 bits). O switch de destino lê a tag e entrega o quadro na VLAN correta.
* **VLAN nativa:** VLAN cujos quadros trafegam **sem tag** no trunk. O padrão é a VLAN 1.
* **`switchport mode trunk`:** força a porta a operar sempre como trunk, sem depender de negociação DTP.
* **`switchport trunk allowed vlan 10,20`:** limita o trunk às VLANs necessárias, o que reduz broadcast desnecessário e aumenta a segurança.

## 5. Documentação técnica

### 5.1 VLANs (criadas em todos os switches)

| ID | Nome | Uso |
|----|------|-----|
| 10 | Alunos | Computadores (portas ímpares de acesso) |
| 20 | Visitantes | Notebooks (portas pares de acesso) |

### 5.2 Mapeamento das portas trunk

| Camada | Switch | Interface | Vizinho | Modo | VLANs permitidas |
|--------|--------|-----------|---------|------|------------------|
| Núcleo | SW-CORE-01 | Gig1/1, Gig2/1 | SW-DIST-01 Gig1/1, Gig2/1 | trunk | 10,20 |
| Núcleo | SW-CORE-01 | Gig5/1, Gig6/1, Gig7/1, Gig8/1 | SW-CORE-02 | trunk | 10,20 |
| Núcleo | SW-CORE-02 | Gig1/1, Gig2/1 | SW-DIST-02 Gig1/1, Gig2/1 | trunk | 10,20 |
| Núcleo | SW-CORE-02 | Gig5/1, Gig6/1, Gig7/1, Gig8/1 | SW-CORE-01 | trunk | 10,20 |
| Distribuição | SW-DIST-01 | Gig1/1, Gig2/1 | SW-CORE-01 | trunk | 10,20 |
| Distribuição | SW-DIST-01 | Gig5/1 / Gig6/1 | SW-EDGE-01 / SW-EDGE-02 | trunk | 10,20 |
| Distribuição | SW-DIST-02 | Gig1/1, Gig2/1 | SW-CORE-02 | trunk | 10,20 |
| Distribuição | SW-DIST-02 | Gig5/1 / Gig6/1 | SW-EDGE-03 / SW-EDGE-04 | trunk | 10,20 |
| Acesso | SW-EDGE-01..04 | Gig0/1 | SW-DIST-01/02 | trunk | 10,20 |

Interligação física entre os núcleos: CORE-01 Gig5/1↔CORE-02 Gig7/1, Gig6/1↔Gig6/1, Gig7/1↔Gig8/1 e Gig8/1↔Gig5/1.

### 5.3 Portas de acesso (da Avaliação 06)

| Switch | Fa0/1 (VLAN 10) | Fa0/2 (VLAN 20) |
|--------|-----------------|-----------------|
| SW-EDGE-01 | PC1 — 192.168.1.1 | Laptop1 — 192.168.1.2 |
| SW-EDGE-02 | PC2 — 192.168.1.3 | Laptop2 — 192.168.1.4 |
| SW-EDGE-03 | PC3 — 192.168.1.5 | Laptop3 — 192.168.1.6 |
| SW-EDGE-04 | PC4 — 192.168.1.7 | Laptop4 — 192.168.1.8 |

## 6. Comandos Cisco IOS (sequência completa)

### 6.1 Switches de acesso (SW-EDGE-01, 02, 03 e 04)
```
enable
configure terminal
interface GigabitEthernet0/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20
exit
end
copy running-config startup-config
```

### 6.2 Switches de distribuição (SW-DIST-01 e SW-DIST-02)
```
enable
configure terminal
vlan 10
 name Alunos
exit
vlan 20
 name Visitantes
exit
! Uplinks para o núcleo
interface GigabitEthernet1/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20
exit
interface GigabitEthernet2/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20
exit
! Downlinks para o acesso
interface GigabitEthernet5/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20
exit
interface GigabitEthernet6/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20
exit
end
copy running-config startup-config
```

### 6.3 Switches de núcleo (SW-CORE-01 e SW-CORE-02)
```
enable
configure terminal
vlan 10
 name Alunos
exit
vlan 20
 name Visitantes
exit
! Enlaces para a distribuição
interface GigabitEthernet1/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20
exit
interface GigabitEthernet2/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20
exit
! Enlaces entre os núcleos
interface GigabitEthernet5/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20
exit
interface GigabitEthernet6/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20
exit
interface GigabitEthernet7/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20
exit
interface GigabitEthernet8/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20
exit
end
copy running-config startup-config
```

### 6.4 Validação
```
show interfaces trunk
show vlan brief
```

O `running-config` completo de cada equipamento está na pasta [`configs/`](configs).

## 7. Evidências

### 7.1 `show interfaces trunk` no SW-DIST-01
As portas Gig1/1, Gig2/1, Gig5/1 e Gig6/1 estão em modo **on**, com encapsulamento **802.1q** e status **trunking**, permitindo as VLANs **10,20**. A Gig2/1 aparece como "none" em *forwarding* porque o Spanning Tree bloqueia o enlace redundante com o núcleo, o que é esperado.

![show interfaces trunk](evidencias/show-interfaces-trunk-sw-dist-01.jpg)

### 7.2 PC1 → PC4 (VLAN 10, extremidades opostas da rede): sucesso
O tráfego atravessa EDGE-01 → DIST-01 → CORE-01 → CORE-02 → DIST-02 → EDGE-04 pelos trunks. O mesmo teste falhava na Avaliação 06.
O `ping` para Laptop4 (VLAN 20) continua falhando, o que confirma que as VLANs seguem isoladas.

![ping PC1 PC4](evidencias/ping-pc1-pc4-vlan10.jpg)

### 7.3 Laptop1 → Laptop4 (VLAN 20): sucesso

![ping Laptop1 Laptop4](evidencias/ping-laptop1-laptop4-vlan20.jpg)

## 8. Conclusão
Todas as portas de interligação das camadas de acesso, distribuição e núcleo foram configuradas como trunk 802.1Q, restritas às VLANs 10 e 20. Os testes mostram comunicação fim a fim dentro de cada VLAN entre ramos opostos da topologia, mantendo o isolamento entre Alunos e Visitantes.
