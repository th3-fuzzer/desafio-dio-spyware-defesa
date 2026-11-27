# 🛡️ Simulando um Malware de Captura de Dados em Python — Perspectiva Defensiva

> **Bootcamp Cibersegurança — DIO**  
> Desafio: *Simulando um Malware de Captura de Dados Simples em Python e Aprendendo a se Proteger*  
> Autor: [th3-fuzzer](https://github.com/th3-fuzzer)

---

## 📌 Objetivo

Este laboratório demonstra, de forma **exclusivamente educacional**, como um **keylogger baseado em Python** funciona tecnicamente — e mais importante: como o **Blue Team** detecta, monitora e mitiga esse tipo de ameaça.

O foco é **defensivo**: entender o ataque para saber como se proteger.

---

## ⚠️ Aviso Legal

> Este projeto é **estritamente educacional**, desenvolvido em ambiente isolado (VM Kali Linux).  
> Nunca utilize técnicas de captura de entrada em sistemas sem autorização explícita.  
> O uso indevido é crime previsto na **Lei nº 12.737/2012 (Lei Carolina Dieckmann)**.

---

## 🧰 Ambiente do Laboratório

| Item | Detalhe |
|---|---|
| Sistema Operacional | Kali Linux (VM VirtualBox) |
| Linguagem | Python 3 |
| Biblioteca | `pynput >= 1.7.6` |
| Subsistema gráfico | X11 |
| Editor utilizado | GNU nano 9.0 |
| Arquivo de log gerado | `audit_key_events.log` |

---

## 📐 Arquitetura do Simulador

```
Teclado físico
     │
     ▼
Subsistema X11 (Linux)
     │
     ▼
pynput.keyboard.Listener  ◄──── simulador_auditoria.py
     │
     ▼
Buffer (linha_atual[])          ◄─ acumula caracteres
     │
  [Enter pressionado]
     │
     ▼
audit_key_events.log            ◄─ linha completa com timestamp
```

---

## 🔴 Como o Ataque Funciona (T1056.001)

Classificação MITRE ATT&CK: **T1056.001 — Keylogging**

1. Script Python é executado na máquina da vítima
2. `pynput` registra um listener no sistema de janelas (X11/Win32)
3. Cada tecla pressionada dispara o callback `on_press()`
4. Caracteres são acumulados em buffer e salvos por linha no `.log`
5. Em um ataque real, o arquivo seria exfiltrado via SMTP/HTTP POST

---

## 🟢 Detecção — Blue Team

### auditd (Linux Audit Framework)

```bash
# Monitorar acesso a dispositivos de entrada
sudo auditctl -w /dev/input/ -p rwa -k monitor_input_devices

# Consultar alertas gerados
sudo ausearch -k monitor_input_devices
```

### Monitoramento de Processos

```bash
# Verificar processos Python em execução
ps aux | grep python3

# Verificar se processo acessa /dev/input
lsof -p <PID> | grep /dev/input
```

### Análise de Rede (exfiltração)

```bash
# Monitorar tráfego SMTP suspeito
sudo tcpdump -i eth0 port 587 or port 465

# Wireshark: filtrar POST requests com payload
http.request.method == "POST"
```

---

## 🔵 Mitigações Recomendadas

| Controle | Descrição |
|---|---|
| **auditd + SIEM** | Alertas em tempo real para acesso a `/dev/input` |
| **AppArmor / SELinux** | Restringe quais processos podem ler dispositivos de entrada |
| **EDR** | Detecta listeners de teclado não autorizados em memória |
| **MFA obrigatório** | Neutraliza senhas capturadas — acesso ainda é bloqueado |
| **Firewall SMTP** | Bloqueia exfiltração por email não autorizada |
| **Least Privilege** | Scripts nunca executam como root desnecessariamente |

---

## 🗂️ Estrutura do Repositório

```
desafio-dio-spyware-defesa/
│
├── simulador_auditoria.py          # Script educacional com limite de captura
├── requirements.txt                # Dependências do projeto
│
├── evidencias/
│   ├── audit_key_events_sample.log # Amostra comentada do log gerado
│   ├── relatorio-analise-defensiva.txt  # Relatório Blue Team em texto puro
│   └── auditd-rules.conf           # Regras de detecção com auditd
│
└── images/
    ├── 01-instalacao-ambiente-pynput.png
    ├── 02-edicao-script-nano.png
    ├── 03-execucao-captura-terminal.png
    └── 04-log-reconstruido-mousepad.png
```

---

## 🖼️ Evidências do Laboratório

### 1. Instalação do Ambiente — pynput no Kali Linux
![Instalação do ambiente pynput](images/01-instalacao-ambiente-pynput.png)

---

### 2. Edição do Script no nano
> Script `simulador_auditoria.py` aberto no GNU nano 9.0 no Kali Linux.  
> Visível: cabeçalho educacional, importações, configuração do `LOG_FILE` e `MAX_LINHAS`.

![Edição do script no nano](images/02-edicao-script-nano.png)

---

### 3. Execução e Captura em Tempo Real
> Execução com `python3 simulador_auditoria.py`.  
> O terminal exibe cada linha gravada à medida que o Enter é pressionado.  
> 12 linhas capturadas incluindo: "google", "escola", "noticias", "senha 123 46 789", "senha forte".  
> Sessão encerrada com ESC.

![Execução do script e captura](images/03-execucao-captura-terminal.png)

---

### 4. Log Reconstituído — Visualização no Mousepad
> Visão lado a lado: terminal à esquerda com saída do script,  
> Mousepad à direita exibindo `audit_key_events.log` com linhas completas reconstituídas e timestamps.  
> Formato: `[YYYY-MM-DD HH:MM:SS] texto digitado`

![Log reconstituído no Mousepad](images/04-log-reconstruido-mousepad.png)

---

## ⚙️ Como Executar

```bash
# 1. Clonar o repositório
git clone https://github.com/th3-fuzzer/desafio-dio-spyware-defesa
cd desafio-dio-spyware-defesa

# 2. Instalar dependências
pip install -r requirements.txt

# 3. Executar o simulador
python3 simulador_auditoria.py

# 4. Visualizar o log gerado
cat audit_key_events.log
```

> **Comportamento:** Digite qualquer texto e pressione **Enter** para gravar a linha no log.  
> Pressione **ESC** para encerrar. Limite máximo: 50 linhas.

---

## 📚 Referências

- [MITRE ATT&CK T1056.001 — Keylogging](https://attack.mitre.org/techniques/T1056/001/)
- [pynput Documentation](https://pynput.readthedocs.io/)
- [Linux Audit Framework (auditd)](https://linux.die.net/man/8/auditd)
- [Lei nº 12.737/2012 — Lei Carolina Dieckmann](https://www.planalto.gov.br/ccivil_03/_ato2011-2014/2012/lei/l12737.htm)

---

## 👤 Autor

**th3-fuzzer**  
Bootcamp Cibersegurança — Digital Innovation One (DIO)  
[GitHub](https://github.com/th3-fuzzer)
