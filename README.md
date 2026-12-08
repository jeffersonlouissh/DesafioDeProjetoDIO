# 🛡️ Simulação de Malwares em Python — Ransomware & Keylogger (DIO)

> [!WARNING]
> **Aviso Legal e Educacional:** Todo o código e a documentação presentes neste repositório foram desenvolvidos **exclusivamente para fins educacionais**, em ambiente 100% controlado, como parte do desafio de projeto do bootcamp/curso de Cibersegurança da **DIO (Digital Innovation One)**. Nunca utilize essas técnicas contra sistemas, redes ou dispositivos sem autorização explícita.

---

## 📋 Sobre o Projeto

Este projeto prático demonstra, na prática e de forma segura, o funcionamento básico de duas ameaças digitais amplamente estudadas em cibersegurança: **Ransomware** e **Keylogger**.

O objetivo principal não é apenas compreender como esses scripts operam na manipulação de arquivos e captura de entradas do usuário, mas principalmente entender **como eles exploram brechas técnicas e humanas** e **quais estratégias de detecção, prevenção e mitigação** devem ser aplicadas no mundo real.

---

## 🗂️ Estrutura do Repositório

```text
DesafioDeProjetoDIO/
├── imgs/                                             # Capturas de tela numeradas da execução
│   ├── 1-0-executado_arquivo_de_cryptografia.png
│   ├── 1-1-mostra_arquivos_cryptografados.png
│   ├── 1-2-mensagem_de_resgate.png
│   ├── 1-3-restauracao_dos_arquivos_criptografados.png
│   ├── 1-4-arquivo_descriptografado.png
│   ├── 1-5-keylogger_script.png
│   └── 1-6-funcionamento_keylogger.png
├── keylogger/                                        # Simulação de Keylogger
│   ├── keylogger.pyw                                 # Script de captura furtiva (sem janela de console)
│   └── log.txt                                       # Arquivo de saída com teclas registradas nos testes
├── ransomware/                                       # Simulação de Ransomware
│   ├── test_files/                                   # Arquivos fictícios usados na simulação
│   │   ├── dados_confidecial.txt
│   │   └── senhas.txt
│   ├── chave.key                                     # Chave simétrica gerada durante o teste
│   ├── descriptografar.py                            # Script para restaurar os arquivos criptografados
│   ├── LEIA ISSO.txt                                 # Mensagem simulada de "resgate"
│   └── ransomware.py                                 # Script que criptografa os arquivos de teste
├── .gitignore
├── requirements.txt
└── README.md
```

---

## ⚙️ Tecnologias e Bibliotecas Utilizadas

- **Python 3**
- **[cryptography](https://pypi.org/project/cryptography/) (`Fernet`)**: utilizada na simulação de ransomware para gerar a chave simétrica (AES-128 em modo CBC com autenticação HMAC) e cifrar/decifrar os arquivos de teste.
- **[pynput](https://pypi.org/project/pynput/) (`keyboard.Listener`)**: utilizada na simulação de keylogger para monitorar eventos de teclado no sistema operacional.

---

## 🔐 Parte 1: Ransomware Simulado

Localização: [`ransomware/`](./ransomware)

### Como funciona

1. **Criptografia (`ransomware.py`)**:
   - Gera uma chave simétrica via `Fernet.generate_key()` e a salva em `chave.key`.
   - Percorre recursivamente o diretório controlado `test_files/` utilizando `os.walk()`.
   - Lê o conteúdo de cada arquivo alvo (`dados_confidecial.txt` e `senhas.txt`), cifra os bytes com a chave gerada e sobrescreve o arquivo original.
   - Cria o arquivo `LEIA ISSO.txt` simulando uma nota de resgate.

2. **Descriptografia (`descriptografar.py`)**:
   - Lê a chave armazenada em `chave.key`.
   - Percorre novamente o diretório `test_files/` e aplica `f.decrypt(dados)` em cada arquivo para restaurar seu conteúdo original.

### Evidências de Execução (Ransomware)

#### 1. Execução do script `ransomware.py`
![Execução do ransomware](./imgs/1-0-executado_arquivo_de_cryptografia.png)

#### 2. Conteúdo dos arquivos após a criptografia
![Arquivos criptografados](./imgs/1-1-mostra_arquivos_cryptografados.png)

#### 3. Nota de resgate gerada (`LEIA ISSO.txt`)
![Mensagem de resgate](./imgs/1-2-mensagem_de_resgate.png)

#### 4. Execução do script de restauração (`descriptografar.py`)
![Restauração dos arquivos](./imgs/1-3-restauracao_dos_arquivos_criptografados.png)

#### 5. Verificação dos arquivos restaurados
![Arquivo descriptografado](./imgs/1-4-arquivo_descriptografado.png)

---

## ⌨️ Parte 2: Keylogger Simulado

Localização: [`keylogger/`](./keylogger)

### Como funciona

1. **Captura de teclas (`keylogger.pyw`)**:
   - Utiliza `keyboard.Listener(on_press=on_press)` da biblioteca `pynput` para interceptar teclas pressionadas pelo usuário.
   - Registra caracteres comuns diretamente em `log.txt`.
   - Trata teclas especiais de forma legível (`space`, `enter`, `tab`, `backspace`, `esc`) e ignora teclas modificadoras listadas em `IGNORE` (`shift`, `ctrl`, `alt`, `caps_lock`, `cmd`), mantendo o log mais limpo.

2. **Furtividade (Execução sem console)**:
   - O arquivo utiliza a extensão **`.pyw`** (`keylogger.pyw`), que no Windows faz o interpretador Python (`pythonw.exe`) executar o script em segundo plano, sem abrir uma janela de terminal visível para o usuário.

3. **Sobre Exfiltração Automática por E-mail**:
   - Em cenários reais (e na extensão avançada apresentada no desafio), keyloggers costumam combinar a captura local com módulos de envio automático (por exemplo, via SMTP com `smtplib` e temporizadores) para exfiltrar o arquivo `log.txt` ao atacante.
   - Neste repositório, optou-se por manter apenas o registro local em ambiente controlado, evitando o armazenamento ou exposição de credenciais de e-mail no código-fonte. Do ponto de vista defensivo, tentativas de envio periódico via SMTP a partir de processos Python desconhecidos são justamente um dos principais indicadores de comprometimento detectáveis por firewalls e EDRs.

### Evidências de Execução (Keylogger)

#### 1. Código e inicialização do `keylogger.pyw`
![Script do keylogger](./imgs/1-5-keylogger_script.png)

#### 2. Captura em tempo real no arquivo `log.txt`
![Funcionamento do keylogger](./imgs/1-6-funcionamento_keylogger.png)

---

## 🚀 Como Executar em Ambiente Controlado

> [!IMPORTANT]
> Execute os scripts apenas em pastas de teste isoladas ou máquinas virtuais dedicadas.

1. **Clone o repositório e acesse a pasta do projeto:**
   ```bash
   git clone <url-do-seu-repositorio>
   cd DesafioDeProjetoDIO
   ```

2. **(Recomendado) Crie e ative um ambiente virtual Python:**
   ```bash
   python -m venv venv
   # No Windows (PowerShell):
   .\venv\Scripts\Activate.ps1
   # No Linux/macOS:
   source venv/bin/activate
   ```

3. **Instale as dependências:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Testando o Ransomware Simulado:**
   ```bash
   cd ransomware
   python ransomware.py        # Criptografa os arquivos em test_files/ e gera LEIA ISSO.txt
   python descriptografar.py   # Restaura os arquivos usando chave.key
   ```

5. **Testando o Keylogger Simulado:**
   ```bash
   cd keylogger
   python keylogger.pyw        # Inicia a captura em log.txt (pressione Ctrl+C no terminal para encerrar)
   ```

---

## 🛡️ Reflexão sobre Defesa, Detecção e Mitigação

A prática evidencia como scripts relativamente simples conseguem comprometer a confidencialidade e a disponibilidade dos dados. No mundo real, a proteção contra ransomware e keyloggers exige **defesa em profundidade (Defense in Depth)**:

### 1. Antivírus e EDR (Endpoint Detection and Response)
- **O que mitigam:** Soluções modernas não dependem apenas de assinaturas de arquivos conhecidos; elas monitoram comportamentos anômalos, como um processo alterando dezenas de arquivos rapidamente (comportamento típico de ransomware) ou instalando *hooks* globais de teclado (`SetWindowsHookEx` / bibliotecas como `pynput`).
- **Boa prática:** Manter o antivírus/EDR sempre atualizado e com proteção em tempo real e proteção contra adulteração ativadas.

### 2. Firewall e Monitoramento de Rede
- **O que mitigam:** Keyloggers e ransomwares avançados precisam se comunicar externamente para exfiltrar logs (via SMTP, HTTP/HTTPS) ou buscar chaves/comandos em servidores C2 (*Command and Control*).
- **Boa prática:** Configurar regras de firewall restritivas para tráfego de saída (*egress filtering*), bloquear conexões suspeitas em portas como 25/465/587 (SMTP) originadas por aplicações não autorizadas e monitorar logs de rede.

### 3. Sandboxing e Ambientes Isolados
- **O que mitigam:** Executar arquivos suspeitos, anexos desconhecidos ou scripts em desenvolvimento dentro de máquinas virtuais (VMs) ou *sandboxes* impede que o malware alcance o sistema principal ou a rede corporativa.
- **Boa prática:** Nunca testar ou abrir executáveis e scripts não confiáveis diretamente no sistema operacional de uso diário.

### 4. Estratégia de Backup Seguro (Regra 3-2-1)
- **O que mitiga:** É a principal linha de defesa para recuperar dados atingidos por ransomware sem ceder à extorsão.
- **Boa prática:** Manter **3** cópias dos dados, em **2** mídias diferentes, com pelo menos **1** cópia *offline* ou imutável (desconectada da rede para não ser criptografada junto com o sistema).

### 5. Princípio do Menor Privilégio e Controle de Execução
- **O que mitigam:** Reduzem o raio de ação caso uma conta ou aplicação seja comprometida.
- **Boa prática:** Evitar usar contas com privilégios de administrador no dia a dia, restringir a execução de scripts não assinados (`AppLocker`, políticas do PowerShell) e monitorar processos executados em segundo plano (como `pythonw.exe`).

### 6. Conscientização do Usuário (Fator Humano)
- **O que mitiga:** A maioria das infecções começa por engenharia social (*phishing*, anexos maliciosos, links falsos ou downloads piratas).
- **Boa prática:** Treinar usuários continuamente para desconfiar de e-mails urgentes, verificar remetentes e domínios reais, não habilitar macros desconhecidas, utilizar gerenciadores de senhas e ativar autenticação multifator (MFA) — o que reduz o impacto mesmo caso uma senha seja capturada por um keylogger.
