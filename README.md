# 🔒 Gestão de Usuários e Políticas de Segurança — PortfolioHUB

[cite_start]Este documento descreve a arquitetura de controle de acesso, governança de identidades e políticas de segurança implementadas na implantação do PortfolioHUB[cite: 8, 31]. [cite_start]Toda a estrutura de proteção foi projetada com o suporte consultivo do **Google Gemini**, garantindo conformidade com as melhores práticas de mercado (OWASP Top 10 e Cis Benchmarks).

---

## 👥 1. Gestão de Usuários e Integração com GitHub

[cite_start]Para garantir a governança e o controle sobre quem pode modificar o código do PortfolioHUB, a gestão de identidades foi centralizada no ecossistema do GitHub utilizando o modelo de Controle de Acesso Baseado em Funções (RBAC)[cite: 9, 32].

### 🏗️ Estrutura de Times (GitHub Teams)
[cite_start]O acesso ao repositório foi segmentado em três níveis de privilégios estritos, aplicando o *Princípio do Menor Privilégio* (PoLP)[cite: 32]:

* [cite_start]**Team: `portfolio-admins` (Administradores):** - **Permissão:** `Admin`[cite: 32].
  - [cite_start]**Escopo:** Gerenciamento de segredos de ambiente, configuração de Webhooks de integração e administração de acessos de terceiros[cite: 32].
* [cite_start]**Team: `portfolio-developers` (Desenvolvedores):** - **Permissão:** `Write` (Escrita)[cite: 32].
  - [cite_start]**Escopo:** Criação de ramificações (*feature branches*), submissão de commits e abertura de requisições de pull (*Pull Requests*)[cite: 32, 36].
* [cite_start]**Team: `portfolio-auditors` (Auditores/Avaliadores):** - **Permissão:** `Read` (Leitura)[cite: 32].
  - [cite_start]**Escopo:** Visualização do código-fonte, análise de logs de segurança e auditoria de conformidade sem permissão de alteração[cite: 32].

### 🔄 Fluxo de Autenticação Integrada
[cite_start]A integração de controle de acesso garante que as atualizações de portfólio exibidas na plataforma web sigam o ciclo de autenticação seguro do GitHub[cite: 9, 32]:
1. [cite_start]O desenvolvedor autentica-se via chaves SSH criptografadas ou Tokens de Acesso Pessoal (PAT) com escopos limitados[cite: 9, 32].
2. [cite_start]A sincronização de repositórios no painel do PortfolioHUB consome apenas dados expostos por escopos autorizados via GitHub API[cite: 8, 32].

---

## 🛡️ 2. Políticas de Segurança Hardening (Guiadas pelo Gemini)

[cite_start]Sob a orientação técnica do Google Gemini, foram mapeadas e ativadas camadas de proteção para mitigar vulnerabilidades e impedir o vazamento de informações sensíveis.

### 📑 Regras de Proteção de Ramificação (Branch Protection)
[cite_start]Para manter a integridade da ramificação principal (`main`), as seguintes restrições automatizadas foram configuradas no GitHub[cite: 34, 35]:
* [cite_start]**Bloqueio de Push Direto:** Nenhum usuário, incluindo administradores, pode realizar commits diretamente na `main`[cite: 34, 35].
* [cite_start]**Revisão por Pares Obrigatória (Code Review):** Todo *Pull Request* exige a aprovação de pelo menos 1 revisor do time de desenvolvimento antes de ser integrado[cite: 34, 37].
* [cite_start]**Passagem de Status Check:** Integrações automatizadas de validação de sintaxe e testes devem retornar sucesso antes da liberação do código[cite: 34, 40].

### 🔑 Gerenciamento de Segredos (Secrets Management)
* [cite_start]Nenhuma chave de API, credencial de banco de dados ou token de produção é armazenado diretamente no código-fonte[cite: 9, 34].
* [cite_start]Todas as chaves sensíveis são injetadas em tempo de execução utilizando **GitHub Secrets** e mapeadas como variáveis de ambiente no ambiente do PortfolioHUB[cite: 9, 34].

### 🔍 Varredura Automatizada contra Vulnerabilidades
[cite_start]Alinhado às recomendações de SecOps do Gemini, o repositório conta com monitoramento ativo:
* [cite_start]**GitHub Secret Scanning:** Varredura em tempo real em cada push para detectar e bloquear commits que contenham acidentalmente strings de senhas ou tokens privados[cite: 34].
* [cite_start]**Dependabot Alerts:** Alertas automatizados que escaneiam o arquivo de dependências do projeto e notificam o time sobre bibliotecas antigas ou vulneráveis, gerando correções automáticas[cite: 34, 50].

---

## 🛠️ 3. Checklist de Auditoria e Conformidade

[cite_start]Abaixo encontra-se a validação das diretrizes de segurança aplicadas no projeto para garantir uma homologação robusta em ambiente de produção[cite: 34, 43]:

- [x] [cite_start]Autenticação de Dois Fatores (2FA) ativada e exigida para todos os membros da organização[cite: 34].
- [x] [cite_start]Regras de Branch Protection ativas na ramificação `main`[cite: 34, 35].
- [x] [cite_start]Removidos quaisquer rastros de credenciais ou senhas em texto claro do histórico do Git[cite: 9, 34].
- [x] [cite_start]Dependabot ativo e configurado para varreduras semanais[cite: 34, 50].
- [x] [cite_start]Revisão final de vulnerabilidades de código validada com o auxílio do Gemini.
