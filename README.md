# 🔐 Simulação de Ataques de Força Bruta com Kali Linux e Medusa

Projeto prático desenvolvido para o desafio da **DIO**, focado na configuração de um ambiente controlado de laboratório, execução de testes de autenticação com a ferramenta **Medusa** e análise de medidas defensivas contra ataques de força bruta.

> **⚠️ Aviso Legal e Ético:** Todas as atividades, comandos e resultados documentados neste repositório foram realizados exclusivamente em ambiente isolado de laboratório (máquinas virtuais locais sem acesso externo), com finalidade estritamente educacional e de auditoria defensiva. Nunca execute testes de intrusão em sistemas sem autorização prévia e formal.

---

## 🎯 Objetivos do Projeto

- Configurar uma rede isolada (**Host-Only**) no VirtualBox entre máquina atacante e alvo vulnerável.
- Realizar reconhecimento básico de rede e enumeração de serviços ativos com **Nmap**.
- Simular três vetores distintos de ataque de força bruta utilizando o **Medusa**:
  1. Força bruta tradicional no serviço **FTP**;
  2. Automação de tentativas em **formulário de autenticação Web (DVWA)**;
  3. **Password Spraying** no protocolo **SMB** com lista de usuários enumerados.
- Propor contramedidas práticas de hardening e monitoramento para mitigar cada cenário.

---

## 🏗️ Arquitetura do Laboratório

O ambiente foi estruturado no **Oracle VM VirtualBox** utilizando o adaptador de rede **Host-Only**, garantindo comunicação apenas entre o host e as VMs internas:

| Papel | Sistema / Aplicação | Endereço IP (Exemplo) | Serviços Alvo |
| :--- | :--- | :--- | :--- |
| **Atacante** | Kali Linux | `192.168.56.101` | Medusa, Nmap, Wordlists |
| **Alvo** | Metasploitable 2 + DVWA | `192.168.56.102` | FTP (`21`), HTTP (`80`), SMB (`139`/`445`) |

---

## 📂 Estrutura do Repositório

```text
.
├── README.md
├── wordlists/
│   ├── usuarios.txt
│   └── senhas.txt
├── scripts/
│   └── executar_testes.sh
└── images/
    ├── 01-rede-nmap.png
    ├── 02-ataque-ftp.png
    ├── 03-ataque-dvwa.png
    └── 04-ataque-smb.png
