
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)

![pynput](https://img.shields.io/badge/pynput-keyboard%20listener-4B8BBE?style=for-the-badge)

![Cybersecurity](https://img.shields.io/badge/Cybersecurity-Awareness-2C2C2C?style=for-the-badge)

![Simulation](https://img.shields.io/badge/Simulation-Educational-5A5A5A?style=for-the-badge)

![Logging](https://img.shields.io/badge/Logging-File%20Based-6A5ACD?style=for-the-badge)

![Status](https://img.shields.io/badge/Status-Educational%20Project-3B6D11?style=for-the-badge)

````markdown
#### ☕ Stealth Keylogger em Python

Simulação educacional de um capturador de teclas (Keylogger) desenvolvido em Python.

Este projeto demonstra, de forma teórica, como eventos de teclado podem ser interceptados e registrados, evidenciando como credenciais e informações sensíveis podem ser expostas em sistemas desprotegidos.

---

#### ☕ Como Funciona

O logger opera através de um "escutador" (Listener) que intercepta eventos de hardware:

Início do Script (Listener Ativo)
            │
            ▼
Captura de evento de pressionamento
      ├── Tecla Alfanumérica → grava caractere (.char)
      ├── Tecla de Espaço    → grava " " (espaço real)
      ├── Tecla Enter        → grava "\n" (nova linha)
      └── Tecla Especial     → grava [Key.nome]
            │
            ▼
     Escrita em log.txt (Append Mode)
            │
            ▼
     Loop contínuo até interrupção manual

---

#### ☕ Técnicas Demonstradas

| Técnica        | Biblioteca        | Descrição |
|----------------|------------------|----------|
| Interceptação  | pynput.keyboard  | Monitora eventos de pressionamento de teclas em tempo real |
| Persistência   | open(..., "a")   | Salva os dados sem apagar o conteúdo anterior |
| Tratamento     | try/except       | Diferencia caracteres comuns de teclas especiais |

---

#### ☕ Como Executar

> Este repositório não contém código funcional de captura real de teclas.  
> Ele é apenas uma simulação educacional para estudo de segurança.

Pré-requisitos:
- Python 3 instalado
- Biblioteca `pynput`

```bash
# Clone o repositório
git clone https://github.com/seu-usuario/python-keylogger.git
cd python-keylogger

# Instale a dependência
pip install pynput
````

---

#### ☕ Estrutura do Repositório

python-keylogger/
├── keylogger.py    # Simulação conceitual
├── log.txt         # Exemplo de saída (mock)
└── README.md

---

#### ☕ Reflexão sobre Defesa

Entender o funcionamento de um Keylogger é fundamental para estruturar defesas eficazes.

Medidas recomendadas:

* MFA (Autenticação Multifator)
* Gerenciadores de Senha
* EDR / Antivírus
* Firewalls

---

#### ☕ Aviso

Este projeto tem fins estritamente educacionais.

O uso de técnicas de monitoramento sem consentimento é ilegal e viola princípios éticos de segurança da informação.

```
```
