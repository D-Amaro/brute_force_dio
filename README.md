# Brute Force DIO

# 🔐 Ataque de Brute Force, Enumeração e Análise de Tráfego em Ambiente Controlado

Projeto desenvolvido para o desafio **"Criando um Ataque de Brute Force de Senhas com Medusa e Kali Linux"**, parte do **Bootcamp Santander Cibersegurança do Zero à Prática** na [DIO](https://www.dio.me).

> ⚠️ **Aviso Ético:** Todas as técnicas, ferramentas e comandos documentados neste repositório foram executados exclusivamente em **ambiente de laboratório isolado e controlado** (máquinas virtuais locais), com fins estritamente educacionais. Nunca utilize essas práticas em sistemas ou redes sem autorização prévia.

---

## 🎯 Objetivos do Projeto

- Configurar um ambiente de laboratório com máquinas virtuais para testes de segurança.
- Simular ataques de força bruta em serviços como **FTP** utilizando **Medusa** e wordlists personalizadas.
- Explorar vulnerabilidades conhecidas em serviços de teste (**vsftpd 2.3.4**) com **Metasploit (`msfconsole`)**.
- Analisar a exposição de credenciais em formulários web (**DVWA**) através de técnica **Man-in-the-Middle (MitM)** com **Ettercap** e **Wireshark**.
- Realizar enumeração de usuários em serviço **SMB** mal configurado com **enum4linux**.
- Propor medidas de mitigação e boas práticas de defesa.

---

## 🖥️ Ambiente e Configuração de Rede

- **Virtualizador:** Oracle VM VirtualBox
- **Máquina Atacante:** Kali Linux
- **Máquina Alvo:** Metasploitable 2 (incluindo DVWA)
- **Modo de Rede:** `Bridged Adapter` (para manter a comunicação entre as máquinas na rede)

### 🛠️ Troubleshooting de Conectividade
Durante a preparação do laboratório, ocorreram erros de conexão (`Destination Host Unreachable`) ao testar a comunicação com `ping`. Após verificação, foi identificado que o **endereço IP da máquina alvo havia mudado** na rede. Com o novo IP identificado, a conectividade entre Kali Linux e Metasploitable 2 foi restabelecida normalmente.

---

## 🧪 Cenários Executados

### 1. Criação de Wordlist e Brute Force em FTP com Medusa

Inicialmente foram realizados testes com wordlists padrão disponíveis no Kali Linux, porém sem obter o resultado esperado para o cenário. Para validar o funcionamento prático do ataque e concluir o laboratório, foi elaborada uma **wordlist customizada** de usuários e senhas.

Comando utilizado com o **Medusa**:

```bash
medusa -h <IP_DO_ALVO> -U <caminho/lista_usuarios.txt> -P <caminho/lista_senhas.txt> -M ftp -t <numero_threads>
```

**Parâmetros utilizados:**
- `-h`: define o endereço IP da máquina alvo.
- `-U`: define o arquivo de wordlist com os nomes de usuários.
- `-P`: define o arquivo de wordlist com as senhas.
- `-M ftp`: especifica o módulo do serviço alvo (FTP).
- `-t`: define a quantidade de *threads* simultâneas para o ataque.

---

### 2. Exploração Complementar: `vsftpd 2.3.4` com Metasploit

Aplicando conhecimentos dos módulos seguintes do bootcamp, também foi realizada a exploração do serviço **vsftpd 2.3.4** na máquina alvo utilizando o **`msfconsole`** (Metasploit Framework), demonstrando como versões vulneráveis e desatualizadas permitem acesso direto e rápido ao sistema alvo.

---

### 3. Formulário Web (DVWA): Man-in-the-Middle com Ettercap e Wireshark

Para o cenário do formulário web no **DVWA**, foi aplicada a técnica **Man-in-the-Middle (MitM)** para analisar a segurança do tráfego de autenticação:

- **Ettercap:** utilizado para interceptar (*sniffing*) o tráfego enviado entre as máquinas alvo.
- **Wireshark:** utilizado para capturar e inspecionar os pacotes circulando na rede.

**Resultado observado:** devido à ausência de criptografia na comunicação (tráfego em texto claro via HTTP), foi possível visualizar diretamente as credenciais de login trafegando na rede.

---

### 4. Enumeração de Usuários em SMB com `enum4linux`

Foi realizada a exploração de um serviço **SMB** mal configurado por meio da ferramenta **`enum4linux`**:

```bash
enum4linux -a <IP_DO_ALVO>
```

**Resultado observado:** a enumeração revelou usuários registrados no ambiente de teste. Com essa lista de usuários válidos em mãos, torna-se possível direcionar novos ataques de força bruta ou *password spraying* específicos para cada conta encontrada.

---

## 🛡️ Medidas de Mitigação e Boas Práticas

Para proteger ambientes reais contra os vetores explorados neste laboratório, recomendam-se as seguintes práticas:

- **Políticas de senhas fortes:** exigir comprimento mínimo, complexidade e evitar senhas padrão ou previsíveis.
- **Autenticação Multifator (MFA):** adicionar uma segunda camada de verificação além da senha.
- **Bloqueio de IP / Conta após tentativas falhas:** implementar *rate limiting* ou ferramentas como `Fail2Ban` para barrar ataques automatizados de força bruta.
- **Criptografia em trânsito:** utilizar protocolos seguros (HTTPS/TLS em aplicações web, SFTP/SSH no lugar de FTP e assinatura/criptografia no SMB) para impedir a captura de credenciais via MitM.
- **Atualização de serviços:** manter softwares e daemons atualizados, removendo versões vulneráveis (como o `vsftpd 2.3.4`).
- **Segmentação de rede:** isolar serviços críticos e limitar o acesso lateral entre máquinas.
- **Monitoramento de tráfego e logs:** utilizar soluções de IDS/IPS e auditoria contínua de logs para detectar varreduras, enumerações e picos de falhas de autenticação.

---

## 📁 Estrutura Sugerida do Repositório

```text
.
├── README.md
├── wordlists/       # (Opcional) Wordlists customizadas utilizadas nos testes
└── images/          # (Opcional) Capturas de tela dos comandos e evidências
```
```

Se quiser ajustar algum detalhe, adicionar os nomes exatos dos seus arquivos/prints ou incluir a legenda das imagens no README, é só me avisar!
