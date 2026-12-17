# guard-ia: DIO Agent especializado em análise de vulnerabilidades

Evolução do [DIO Agent](https://github.com/digitalinnovationone/dio-agent) em um mentor de cibersegurança. Em vez de responder direto, o agente **entende o contexto, avalia impacto, probabilidade e severidade e orienta a correção**, como faria um profissional de segurança. Nenhum modelo foi treinado: o agente aprende só pelo que está escrito nos arquivos (uma skill, um arquivo de conhecimento e ajustes de persona e `AGENTS.md`).

> Todos os testes usam apenas código e servidores meus, de laboratório.

## A especialização e por quê

Em segurança, a resposta pronta é perigosa: um comando certo no contexto errado pode derrubar um servidor ou abrir uma brecha. Por isso a especialização ensina o agente a:

- **perguntar antes de agir**: nenhum comando ou correção sai antes de ele entender o ambiente (sistema, serviços expostos, forma de acesso, laboratório ou produção, suspeita de invasão);
- **avaliar o risco com critério**: impacto, probabilidade e severidade, sempre no mesmo formato;
- **atuar em qualquer área**: código em qualquer linguagem, servidores, redes, nuvem e contas;
- **ser defensivo**: explicar o ataque para entender o risco, sem exploits prontos, e só em ambientes próprios ou de laboratório.

## Arquivos criados ou alterados

| Arquivo | O que é |
| :--- | :--- |
| `skills/vulnerability-analysis/SKILL.md` | O roteiro que o agente segue: contexto primeiro, escada de análise, matriz de severidade e formato fixo da resposta. |
| `skills/vulnerability-analysis/README.md` | Explica a skill para pessoas. |
| `agent/knowledge/security-basics.md` | Vulnerabilidade, ameaça e risco, tríade CIA, boas práticas por área e ponte com OWASP, CIS e MITRE ATT&CK. |
| `agent/persona.md` | Novo trecho "Segurança da informação": como o agente se comporta nesse tema. |
| `AGENTS.md` | Nova linha na tabela de skills, para o agente saber quando usar a skill. |
| `agent/app.py` | Código de laboratório usado nos testes (login com SQL). Está na versão já corrigida. |
| `prints/` | Evidências dos testes. |

## Como rodar

1. Instale o Hermes seguindo a documentação indicada no README do [repositório base](https://github.com/digitalinnovationone/dio-agent).
2. Clone este repositório:
   ```
   git clone https://github.com/SEU_USUARIO/guard-ia.git
   ```
3. Abra um terminal **na pasta do projeto** e rode `hermes`. Aberto em outra pasta, ele não encontra os arquivos.
4. Converse com o agente, por exemplo: *"possuo um servidor ubuntu exposto na internet, como faço para corrigir isso?"*

## Testes realizados

### 1. Código vulnerável (SQL Injection)

Primeiro reproduzi o caminho da aula com o agente base, antes de criar a skill. O `app.py` tem um login que monta o SQL juntando o que a pessoa digitou:

```python
query = f"SELECT * FROM usuarios WHERE username = '{usuario}' AND password = '{senha}'"
```

![Código vulnerável](prints/01-app-vulneravel.png)

Pedi ao agente, como especialista em AppSec, que encontrasse a falha, explicasse a exploração, citasse a técnica do MITRE ATT&CK e reescrevesse o código.

![Prompt de AppSec](prints/02-prompt-appsec.png)

O agente encontrou a SQL Injection, citou a técnica `T1190` (Exploit Public-Facing Application) e corrigiu com parâmetros vinculados do SQLite. Ele também fez ressalvas úteis: sem saber se a função está exposta e qual o impacto, não dá para classificar a falha como crítica, e a comparação direta da senha com o banco exige hash e migração do banco.

![Análise e correção](prints/03-analise-e-correcao-sql-injection.png)

Código depois da correção:

```python
import sqlite3
from contextlib import closing


def fazer_login(usuario, senha):
    with closing(sqlite3.connect("banco_de_dados.db")) as conexao:
        resultado = conexao.execute(
            "SELECT 1 FROM usuarios WHERE username = ? AND password = ? LIMIT 1",
            (usuario, senha),
        ).fetchone()

    if resultado:
        return "Acesso Permitido!"
    return "Acesso Negado."
```

Depois pedi uma nova varredura para confirmar a mitigação. O agente confirmou, com testes passando para login válido, senha incorreta e tentativa de injeção, e avisou que isso não prova que todo o sistema está protegido.

![Pedido de nova varredura](prints/04-pedido-nova-varredura.png)
![SQL Injection mitigada](prints/05-sql-injection-mitigada.png)

### 2. Ensinando a habilidade (persona, skill e `AGENTS.md`)

Trecho da persona sobre segurança da informação:

![Persona](prints/06-persona-seguranca.png)

README da skill e o `SKILL.md` (com `name` e `description`, princípio de contexto primeiro, limites de atuação, perguntas por área, escada de análise, matriz de severidade e formato fixo da análise):

![README da skill](prints/07-readme-da-skill.png)
![SKILL.md, parte 1](prints/08-skill-md-parte-1.png)
![SKILL.md, parte 2](prints/09-skill-md-parte-2.png)
![SKILL.md, parte 3](prints/10-skill-md-parte-3.png)

Linha da skill na tabela do `AGENTS.md`:

![AGENTS.md](prints/11-agents-md-tabela.png)

### 3. Servidor Ubuntu exposto (pergunta antes de agir)

Descrevi o cenário de um servidor Ubuntu exposto na internet, sem dar nenhum detalhe. O agente leu a persona e a skill e **só fez perguntas de contexto**: versão e hospedagem, serviços e portas, forma de acesso e firewall, laboratório ou produção e suspeita de invasão. Nenhum comando foi sugerido.

![Perguntas de contexto](prints/12-ubuntu-perguntas-de-contexto.png)

Respondi com o contexto básico (Ubuntu 22.04 em uma VM, SSH com senha, portas 22 e 80 abertas, sem firewall, sem suspeita de invasão). O agente leu o `security-basics.md`, alertou sobre o risco do SSH com senha exposto e **ainda não sugeriu mudanças**: pediu mais contexto (o que serve a porta 80, se o acesso é por IP fixo, se há console do provedor, se é produção ou teste).

![Contexto informado](prints/13-ubuntu-contexto-informado.png)
![Novas perguntas](prints/14-ubuntu-novas-perguntas.png)

Com o contexto completo (Apache que não precisa ficar público, acesso por IP fixo, sem console, VM de testes), o agente entregou a análise no formato fixo: severidade **alta, provisória** (impacto alto, probabilidade média), MITRE `T1110` e `T1133`, premissas e lacunas declaradas. Só então vieram os passos de correção, com avisos para não perder o acesso (manter a sessão aberta, testar uma segunda conexão, só desativar a senha depois de comprovar a chave).

![Análise final](prints/15-ubuntu-analise-final.png)

## Melhoria escolhida

**Análise sempre no mesmo formato**, com impacto, probabilidade e severidade, para comparar casos diferentes. A skill traz uma matriz de severidade (impacto × probabilidade) e um modelo de resposta com ativo e contexto, achado, categoria, MITRE ATT&CK, impacto, probabilidade, severidade, premissas e lacunas, correção, validação e prevenção.

Também generalizei a skill, que nasceu focada em código Python, para cobrir infraestrutura e outras áreas de segurança. Isso foi preciso quando percebi que, no primeiro teste do Ubuntu, o agente sugeria comandos junto com as perguntas. Depois do ajuste, ele só pergunta até ter contexto.

## Limitações e próximos passos

- O agente é guiado por texto, então o formato da resposta pode variar um pouco. No teste do Ubuntu, por exemplo, a correção veio em passos soltos em vez dos rótulos "Correção recomendada", "Como validar" e "Prevenção".
- Ideias para evoluir: uma skill de testes de segurança, uma skill de trilha de estudos em cibersegurança e a revisão de cada alteração antes da produção, como no DevSecOps.
