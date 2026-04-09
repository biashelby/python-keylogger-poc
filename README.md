#### ☕ Python Keylogger — PoC & Análise Defensiva

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![pynput](https://img.shields.io/badge/pynput-listener-2C2C2A?style=for-the-badge)
![Tipo](https://img.shields.io/badge/Tipo-Análise_Defensiva-7F77DD?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Concluído-3B6D11?style=for-the-badge)

Laboratório prático de Segurança da Informação focado na simulação de ataques de captura de teclado (Keylogger). Desenvolvido para estudar as mecânicas de roubo de credenciais e as estratégias defensivas necessárias para mitigá-las.

> ⚠️ **Aviso ético:** Este repositório contém apenas análise técnica do mecanismo. Nenhum vetor de ataque é disponibilizado. O estudo foi conduzido exclusivamente em ambiente isolado para fins acadêmicos.

---

#### ☕ Como um Keylogger Funciona — Análise do Mecanismo

Um keylogger baseado em hook de teclado opera interceptando eventos do sistema operacional antes que cheguem à aplicação alvo. O fluxo é:

```
Usuário pressiona uma tecla
        │
        ▼
Sistema Operacional registra o evento de teclado
        │
        ▼
Hook de teclado (pynput.Listener) intercepta o evento
        │
        ├── Tecla na lista de ignorar? → descarta
        │
        ├── Tecla normal (char)? → grava em log.txt
        │
        └── Tecla especial (Enter, Espaço)?
                ├── Space → grava " "
                ├── Enter → grava "\n"
                └── Outros → grava "[key_name]"
        │
        ▼
log.txt acumula tudo digitado em segundo plano
```

---

#### ☕ Análise Técnica

| Componente | Detalhe |
|---|---|
| Biblioteca | `pynput` — acessa a API de input do SO nativamente |
| Método de hook | `keyboard.Listener` — thread separada, não bloqueia o sistema |
| Persistência do log | Arquivo `log.txt` com append contínuo (`"a"`) |
| Extensão `.pyw` | Executa sem abrir janela de terminal no Windows — stealth básico |
| Filtragem de teclas | Modificadores (Shift, Ctrl, Alt) são ignorados para limpar o log |
| Captura de especiais | `AttributeError` tratado para registrar Enter, Espaço e outras teclas |

**Por que `.pyw` e não `.py`?**
A extensão `.pyw` instrui o Windows a usar `pythonw.exe` em vez de `python.exe`, suprimindo a janela do terminal. É uma técnica de ofuscação elementar, mas eficaz contra usuários não técnicos — e um indicador claro de intenção maliciosa quando encontrado em análise forense.

---

#### ☕ Indicadores de Comprometimento (IoCs)

Sinais que um EDR ou analista forense identificaria durante uma investigação:

| Indicador | Descrição |
|---|---|
| Processo `pythonw.exe` em execução sem janela visível | Uso de `.pyw` para execução silenciosa |
| Arquivo `log.txt` com crescimento contínuo em disco | Acumulação de keystrokes capturados |
| Processo com hook ativo na API de teclado do SO | `pynput` registra listener em nível de sistema |
| Biblioteca `pynput` instalada sem justificativa | Incomum em ambientes corporativos — sinal de alerta |
| Script em diretório de startup ou `%APPDATA%` | Técnica de persistência entre reinicializações |

---

#### ☕ Medidas de Prevenção e Detecção

| Camada | Medida |
|---|---|
| **Detecção** | EDR/Antivírus com análise comportamental de hooks de teclado |
| **Detecção** | Monitoramento de processos `pythonw.exe` não autorizados |
| **Prevenção** | Allowlist de aplicações — bloquear execução de scripts não assinados |
| **Prevenção** | Princípio do menor privilégio — usuários sem permissão de instalar pacotes pip |
| **Mitigação** | Uso de gerenciadores de senha com autofill (não digitação manual) |
| **Mitigação** | MFA — credencial capturada sozinha não é suficiente para acesso |
| **Resposta** | Em caso de suspeita: isolamento do host + análise forense do `log.txt` e processos ativos |

---

#### ☕ Estrutura do Repositório

```
python-keylogger-poc/
├── analise_tecnica.md    # Relatório detalhado do mecanismo
└── README.md
```

> 🔒 O código-fonte do keylogger **não é publicado** neste repositório — apenas analisado nesta documentação.

---

#### ☕ Sobre a Autora

**Bianca Borges Da Silva** — Estudante de Ciência da Computação e Embaixadora Universitária da DIO.
Foco em segurança defensiva, análise de malware e resposta a incidentes.

---

> ⚠️ **Aviso ético:** Este estudo foi realizado em ambiente de laboratório isolado, exclusivamente para fins acadêmicos. A compreensão do mecanismo de ataque é fundamental para construir defesas eficazes.


