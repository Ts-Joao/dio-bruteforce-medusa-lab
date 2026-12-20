# Simulação de Ataques de Força Bruta com Kali Linux e Medusa

> **Aviso Legal:** Este projeto foi desenvolvido estritamente para fins educacionais e de auditoria de segurança em um ambiente de laboratório isolado (rede *Host-Only*). Não execute esses testes em sistemas ou redes sem autorização prévia e expressa.

---

## Objetivo do Projeto

Implementar, documentar e analisar cenários controlados de ataques de força bruta e *password spraying* utilizando **Kali Linux** e **Medusa** contra ambientes intencionalmente vulneráveis (**Metasploitable 2** e **DVWA**), demonstrando na prática como credenciais fracas expõem serviços e quais medidas de mitigação devem ser aplicadas.

---

## 1. Arquitetura e Configuração do Ambiente

O laboratório foi configurado no **VirtualBox** utilizando uma rede isolada (**Host-Only Adapter**) para impedir qualquer tráfego externo e garantir um ambiente seguro para testes.

| Máquina Virtual | Sistema Operacional | IP Exemplo | Função |
| :--- | :--- | :--- | :--- |
| **Atacante** | Kali Linux | `192.168.56.101` | Execução das ferramentas (Nmap, Medusa) |
| **Alvo** | Metasploitable 2 (com DVWA) | `192.168.56.102` | Serviços vulneráveis (FTP, HTTP, SMB) |

### Reconhecimento Inicial (Nmap)

Antes dos testes de credenciais, foi realizada a enumeração de portas e versões de serviços ativos no alvo:

```bash
nmap -sV -p 21,80,139,445 192.168.56.102