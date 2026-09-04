# 🔌 Configuração de Acesso em Switch Cisco

> Foco em acesso via **Console**, **Telnet** e **SSH**, com explicações simples e diretas.

## 🧭 Visão Geral
Este documento descreve passo a passo como configurar um switch Cisco para permitir gerenciamento local e remoto, aplicando boas práticas básicas de segurança.

### ✅ Ao final desta configuração, o switch terá:

- Senha para modo privilegiado
- Acesso local via console protegido
- IP de gerenciamento configurado
- Acesso remoto seguro via SSH

## 🔐 1. Protegendo o modo privilegiado

Switch# configure terminal
Switch(config)# enable secret love

📌 **Explicação:**  
O comando `enable secret` define a senha do modo privilegiado (`Switch#`).  
Essa senha é armazenada de forma **criptografada**, sendo a forma recomendada.

## 🖥️ 2. Configuração do acesso via Console

Switch(config)# line console 0
Switch(config-line)# password faith
Switch(config-line)# login
Switch(config-line)# exit

📌 **Explicação:**
- `line console 0` → acessa a linha de console
- `password faith` → define a senha
- `login` → obriga autenticação

📝 **Uso típico:** configuração inicial e acesso físico ao equipamento.

---

## 🌐 3. Configuração do acesso remoto via Telnet (VTY)

```txt
Switch(config)# line vty 0 15
Switch(config-line)# password hope
Switch(config-line)# login
Switch(config-line)# end
```

📌 **Explicação:**
- `line vty 0 15` → habilita até 16 acessos remotos simultâneos
- `password hope` → senha do acesso remoto
- `login` → exige autenticação

⚠️ **Atenção:** Telnet não é seguro (tráfego em texto claro).

---

## 🏷️ 4. Configuração de IP de gerenciamento

```txt
Switch# configure terminal
Switch(config)# interface vlan 1
Switch(config-if)# ip address 192.168.1.200 255.255.255.0
Switch(config-if)# no shutdown
Switch(config-if)# exit
Switch(config)# ip default-gateway 192.168.1.1
```

📌 **Explicação:**
- `interface vlan 1` → interface lógica de gerenciamento
- `ip address` → endereço IP do switch
- `no shutdown` → ativa a interface
- `ip default-gateway` → permite acesso de outras redes

---

## 🔑 5. Preparação para acesso SSH

```txt
Switch(config)# hostname SW1
Switch(config)# ip domain-name gustavokalau.com.br
Switch(config)# crypto key generate rsa
Switch(config)# ip ssh version 2
```

📌 **Explicação:**
- `hostname` + `ip domain-name` → exigidos para criar chaves SSH
- `crypto key generate rsa` → gera chaves criptográficas
- `ip ssh version 2` → utiliza a versão mais segura do SSH

---

## 👤 6. Criação de usuário local

```txt
Switch(config)# username gustavo password kalau
```

📌 **Explicação:**
Cria um usuário local que será usado na autenticação do SSH.

---

## 🔒 7. Permitindo apenas SSH nas linhas VTY

```txt
Switch(config)# line vty 0 15
Switch(config-line)# transport input ssh
Switch(config-line)# end
```

📌 **Explicação:**
Restringe o acesso remoto **somente ao protocolo SSH**, bloqueando o Telnet.

✅ Boa prática de segurança.

---

## 💾 8. Salvando a configuração

```txt
Switch# write memory
```

📌 **Explicação:**
Salva as configurações na memória permanente (NVRAM).

---

## 🧠 Resumo rápido (cola de revisão)

✅ `enable secret` → senha do modo privilegiado  
✅ `console` → acesso físico local  
✅ `VTY` → acesso remoto  
✅ `Telnet` ❌ inseguro  
✅ `SSH` ✅ seguro  
✅ `VLAN 1` → gerenciamento  
✅ `write memory` → salva configuração

---

## 📚 Glossário básico

- **Console:** acesso físico direto ao switch  
- **VTY:** linhas virtuais para acesso remoto  
- **Telnet:** acesso remoto sem criptografia  
- **SSH:** acesso remoto criptografado  
- **VLAN:** rede lógica  
- **Gateway:** saída para outras redes

---

=================================================================================================
Switch# configure terminal
Switch(config)# enable secret love
!
Switch#(config)# line console 0
Switch#(config-line)# password faith
Switch#(config-line)# login
Switch#(config-line)# exit
!
Switch#(config)# line vty 0 15
Switch#(config-line)# password hope
Switch#(config-line)# login
Switch#(config-line)# end
Switch#
!
Switch# configure terminal
Switch(config)# interface vlan 1
Switch(config-if)# ip address 192.168.1.200 255.255.255.0
Switch(config-if)# no shutdown
Switch(config-if)#exit
Switch(config)# ip default-gateway 192.168.1.1
!
Switch(config)# ip ssh version 2
Switch(config)#hostname SW1
Switch(config)#ip domain-name gustavokalau.com.br
Switch(config)# crypto key generate rsa
!
Switch(config)# username gustavo password kalau
!
Switch(config)# line vty 0 15
Switch(config-line)# transport input ssh
Switch(config-line)#end
Switch)#wr

Outros comandos:

no ip domain-lookup
!
line console 0
exec-timeout 0 0
logging synchronous
history size 20
!
line vty 0 15
exec-timeout 0 0
logging synchronous
history size 20