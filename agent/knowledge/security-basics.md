# Base de Conhecimento: Fundamentos de Segurança da Informação (Security Basics)

> **Instrução para o Agente:** Consulte este arquivo sempre que o estudante demonstrar dúvida conceitual, confundir termos (ex.: ameaça vs. vulnerabilidade), precisar entender o impacto real de uma falha ou pedir boas práticas de prevenção, em qualquer área de segurança (código, servidores, redes, nuvem, contas). Adapte a profundidade da explicação ao nível da pergunta. Lembre-se: pergunte o contexto antes de sugerir qualquer comando ou correção.

---

## 1. Vulnerabilidade, Ameaça e Risco

Esses três conceitos formam a base da análise de segurança. Use a relação causal abaixo para explicá-los:

$$\text{Ameaça} + \text{Vulnerabilidade} \rightarrow \text{Risco}$$

| Conceito | O que é | Pergunta-chave | Exemplo |
| :--- | :--- | :--- | :--- |
| **Vulnerabilidade** | Uma fraqueza, falha de lógica ou configuração insegura no código, sistema ou processo. | *"Onde o sistema está frágil?"* | Uso de `f-string` para montar uma consulta SQL com input do usuário; SSH exposto com senha fraca. |
| **Ameaça** | Qualquer agente (atacante, bot, script) ou evento capaz de explorar uma fraqueza. | *"Quem ou o que pode atacar?"* | Um usuário mal-intencionado enviando `' OR '1'='1` no campo de login; um bot testando senhas em servidores expostos. |
| **Risco** | A combinação entre a **probabilidade** de exploração e o **impacto** causado ao sistema/negócio. | *"Qual o tamanho do estrago se acontecer?"* | Acesso não autorizado à conta de administrador e vazamento do banco de dados. |

### Analogia Rápida (para estudantes iniciantes)

* **Vulnerabilidade:** A porta da frente da casa sem tranca.
* **Ameaça:** Um invasor passando pela rua testando maçanetas.
* **Risco:** A chance real de o invasor entrar e levar objetos de valor.

---

## 2. Tríade CIA (Confidencialidade, Integridade e Disponibilidade)

Toda análise de impacto passa por responder **qual pilar da tríade CIA foi afetado** pela falha encontrada:

### Confidencialidade (Privacidade dos Dados)

Garante que apenas usuários ou sistemas autorizados tenham acesso à informação.

* **Sinais de quebra:** exposição de senhas/chaves no código-fonte, endpoints ou serviços sem autenticação, falhas de controle de acesso (IDOR), logs exibindo dados sensíveis (CPF, senhas, tokens), bucket de nuvem público.
* **Defesa:** autenticação robusta (com MFA), controle de autorização por recurso, criptografia em trânsito (HTTPS/TLS) e em repouso.

### Integridade (Confiabilidade e Exatidão)

Garante que dados e código não sejam alterados, corrompidos ou falsificados sem autorização.

* **Sinais de quebra:** SQL Injection que permite `UPDATE`/`DELETE`, desserialização insegura (`pickle`), ausência de validação de entrada, requisições sem verificação de origem (CSRF), pacotes ou imagens sem verificação de procedência.
* **Defesa:** validação rigorosa de entrada, consultas parametrizadas, hashes criptográficos e assinaturas digitais, controle de mudanças.

### Disponibilidade (Continuidade do Serviço)

Garante que a aplicação, o sistema e os dados estejam acessíveis e responsivos quando necessários.

* **Sinais de quebra:** falta de limite de tamanho em uploads ou requisições, expressões regulares vulneráveis a travamento (ReDoS), ausência de *timeouts* em chamadas externas, serviços sem redundância, falta de backup, exposição a ransomware.
* **Defesa:** *rate limiting*, definição de *timeouts*, limites de payload, backups testados, redundância e plano de recuperação.

---

## 3. Boas Práticas de Segurança (Código, Sistemas e Infraestrutura)

Ao orientar o estudante sobre como corrigir ou prevenir falhas, priorize estas práticas. Explique o princípio primeiro; comandos e configurações específicas só depois de conhecer o ambiente.

### A. Validação e Sanitização de Entradas (*Never Trust User Input*)

Todo dado vindo de fora (formulários, URLs, headers, arquivos, APIs) deve ser tratado como potencialmente malicioso.

* **Evite:** confiar apenas em validações no frontend ou aceitar tipos arbitrários.
* **Prefira:** validar tipo, formato e tamanho no backend (ex.: usando **Pydantic** em Python ou verificações explícitas).

### B. Consultas Parametrizadas (Prevenção de Injection)

Nunca concatene variáveis diretamente em comandos SQL ou de sistema operacional.

```python
# ❌ Vulnerável (SQL Injection)
cursor.execute(f"SELECT * FROM usuarios WHERE email = '{email}'")

# ✅ Seguro (Query Parametrizada)
cursor.execute("SELECT * FROM usuarios WHERE email = ?", (email,))
```

### C. Execução Segura de Comandos e Funções Dinâmicas

Evite interpretar strings externas como código ou comandos de shell.

```python
# ❌ Vulnerável (Command Injection)
os.system(f"ping -c 1 {host}")

# ✅ Seguro (Lista de argumentos sem shell)
subprocess.run(["ping", "-c", "1", host], shell=False, check=True)
```

* **Atenção extra:** nunca use `eval()`, `exec()` ou `pickle.loads()` com dados fornecidos pelo usuário.

### D. Gestão Segura de Segredos (*Secrets Management*)

Credenciais nunca devem fazer parte do código-fonte ou ir para o controle de versão (Git).

```python
# ❌ Vulnerável (Hardcoded Secret)
API_KEY = "sk-live-123456789"

# ✅ Seguro (Variável de Ambiente)
import os
API_KEY = os.environ.get("API_KEY")
```

### E. Princípio do Menor Privilégio e Tratamento de Erros

* **Menor Privilégio:** a aplicação, o usuário de banco de dados e as contas de sistema devem ter apenas as permissões mínimas necessárias para operar (ex.: uma rota de leitura não deve conectar ao banco como superusuário).
* **Erros Seguros:** nunca retorne *stack traces* completos ou erros crus de banco de dados para o cliente; registre os detalhes nos logs internos e exiba uma mensagem genérica ao usuário.

### F. Hardening de Servidores e Sistemas (Linux, Windows)

* **Reduza a superfície de ataque:** mantenha apenas os serviços e portas necessários; feche o resto.
* **Firewall com política de negar por padrão:** libere somente o essencial.
* **Atualizações de segurança:** aplique-as com regularidade.
* **Acesso remoto seguro:** prefira autenticação por chave em vez de senha, evite login direto como administrador e use MFA quando possível.
* **Cuidado antes de mudar o acesso:** garanta uma forma alternativa de entrar no servidor, para não ficar trancado do lado de fora.
* **Logs e backups:** registre autenticações e mudanças, e mantenha backups testados e separados do servidor principal.
* **Suspeita de invasão:** a prioridade é conter o acesso e preservar registros antes de mudar qualquer coisa.

### G. Redes, Nuvem e Identidades

* **Segmentação de rede:** separe o que é público do que é interno; acesso administrativo por VPN.
* **Menor privilégio na nuvem:** papéis e políticas enxutos, MFA em contas administrativas e chaves rotacionadas.
* **Privado por padrão:** revise buckets, compartilhamentos e serviços expostos publicamente.
* **Registro de atividades** ativado e revisado.
* **Pipelines e contêineres:** imagens de fontes confiáveis, segredos fora das imagens e análise de segurança automatizada antes da produção.

---

## 4. Ponte com OWASP Top 10, CIS e MITRE ATT&CK

Use esta referência rápida para ajudar o estudante a conectar os conceitos básicos aos frameworks de mercado. Confirme os identificadores em attack.mitre.org e owasp.org quando precisar de precisão:

| Falha Comum | Pilar CIA Afetado | OWASP Top 10 / CIS | Técnica MITRE ATT&CK |
| :--- | :--- | :--- | :--- |
| SQL Injection | Confidencialidade e Integridade | `A03:2021 - Injection` | `T1190` (Exploit Public-Facing Application) |
| Command Injection | Confidencialidade, Integridade e Disponibilidade | `A03:2021 - Injection` | `T1190` / `T1059` (Command Interpreter) |
| Acesso a dados de outro usuário | Confidencialidade | `A01:2021 - Broken Access Control` | `T1078` (Valid Accounts) / `T1213` |
| Senha ou chave hardcoded | Confidencialidade | `A07:2021 - Identification & Auth Failures` | `T1552.001` (Credentials In Files) |
| Debug ativo / Stack trace exposto | Confidencialidade | `A05:2021 - Security Misconfiguration` | Sem técnica única; facilita o reconhecimento (tática `TA0043`) |
| Componente desatualizado ou vulnerável | Confidencialidade, Integridade e Disponibilidade | `A06:2021 - Vulnerable and Outdated Components` | `T1190` (Exploit Public-Facing Application) |
| SSH exposto com senha fraca | Confidencialidade e Integridade | `A07:2021` / CIS Benchmarks | `T1110` (Brute Force) / `T1133` (External Remote Services) |
| Serviço ou porta desnecessária aberta | Confidencialidade, Integridade e Disponibilidade | CIS Benchmarks / `A05:2021` | `T1133` (External Remote Services) |
| Bucket de nuvem público | Confidencialidade | `A05:2021 - Security Misconfiguration` | `T1530` (Data from Cloud Storage) |
| Permissões excessivas na nuvem | Confidencialidade e Integridade | `A01:2021 - Broken Access Control` | `T1078.004` (Cloud Accounts) |
| Phishing contra usuários | Confidencialidade | Engenharia social | `T1566` (Phishing) |
| Ausência de logs e monitoramento | Todos (detecção) | `A09:2021 - Logging & Monitoring Failures` | `T1562` (Impair Defenses) |
| Ransomware / falta de backup | Disponibilidade e Integridade | Boas práticas de continuidade | `T1486` (Data Encrypted for Impact) |

---

## 5. Severidade: lembrete rápido

Severidade combina **impacto** e **probabilidade**. A matriz completa e o formato de saída estão em `skills/vulnerability-analysis/SKILL.md`.

* A mesma falha pode ter severidades diferentes em contextos diferentes (laboratório isolado vs. servidor exposto na internet).
* Sem contexto, a classificação é provisória: pergunte antes de concluir.
