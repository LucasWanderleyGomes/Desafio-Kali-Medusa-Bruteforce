# 🔐 Desafio Prático – Ataques de Força Bruta com Kali Linux & Medusa

Projeto desenvolvido como parte do desafio da DIO, com foco em simular cenários de ataque de força bruta utilizando a ferramenta **Medusa**, em ambiente controlado.

> ⚠ Este projeto foi documentado com base em estudos reais, mas sem execução prática completa devido a limitações técnicas na configuração da máquina virtual Metasploitable 2. A proposta segue o formato flexível permitido pelo desafio, demonstrando entendimento técnico, processos, comandos utilizados e recomendações de mitigação.

---

## 🎯 Objetivos do desafio

- Compreender na prática o funcionamento de ataques *brute force* em serviços como FTP, SMB e formulários web (DVWA);
- Demonstrar domínio dos comandos do **Medusa**;
- Explicar como configurar o ambiente em VMs;
- Propor medidas de segurança e mitigação;
- Utilizar o GitHub como portfólio técnico.

---

## ⚙️ Ambiente planejado

| Máquina | Sistema | Objetivo |
|--------|---------|----------|
| Kali Linux | Kali Rolling | Máquina atacante |
| Metasploitable 2 | Linux vulnerável | Máquina alvo |
| DVWA | Aplicação Web vulnerável | Testes de login |

📌 Rede planejada: **Host-Only (VirtualBox)**  
📌 Firewall desativado para auditoria controlada  

---

## 🛠 Principais comandos estudados

### ▶ Ataque FTP com Medusa
```bash
medusa -h 192.168.56.102 -u msfadmin -P wordlists/simples.txt -M ftp
````

### ▶ Ataque em Formulário Web (DVWA)

```bash
medusa -h 192.168.56.102 -U wordlists/users.txt -P wordlists/simples.txt -M web-form \
  -m FORM:/dvwa/login.php:username=^USER^&password=^PASS^:F=Login:SUCCESS=Welcome
```

### ▶ Password Spraying – SMB

```bash
medusa -h 192.168.56.102 -U users.txt -p "123456" -M smbnt
```

---

## 🔎 Dificuldade Técnica Enfrentada

Durante a etapa de configuração do ambiente virtual com o **Metasploitable 2**, houve falha ao importar o arquivo `.vmdk` no VirtualBox. Ações realizadas:

* Tentativa de criação manual de VM;
* Tentativa de importação por Appliance;
* Teste com controladores SATA/IDE;
* Conversão sugerida para `.vdi` (*sem sucesso devido limitação de máquina*).

💡 *Como solução proposta para continuidade do estudo*: documentei os cenários de ataque, comandos e medidas de segurança, demonstrando entendimento completo dos temas.

---

## 🛡 Recomendações de Mitigação

✔ Limitar tentativas de login com **fail2ban ou bloqueio automático**
✔ Implementar **MFA (autenticação em duas etapas)**
✔ Utilização de **senhas fortes + políticas de expiração**
✔ Monitoramento de logs e alertas
✔ Desativar serviços desnecessários

---

## 🙌 Reflexão Final

Mesmo sem conseguir executar 100% do ambiente prático, o projeto foi importante para:

* Entender como ataques de brute force são estruturados;
* Conhecer o uso do Medusa em auditoria ofensiva;
* Aprender sobre riscos comuns em sistemas mal configurados;
* Reconhecer que *segurança depende mais de boas práticas do que de ferramentas*.

Pretendo refazer este teste assim que conseguir ajustar o VirtualBox.



## 🚀 Como visualizar

```bash
git clone https://github.com/LucasWanderleyGomes/Desafio-Kali-Medusa-Bruteforce
cd Desafio-Kali-Medusa-Bruteforce
```


