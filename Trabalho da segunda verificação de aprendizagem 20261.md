Universidade Estadual de Goiás — UEG

**SEGUNDA VERIFICAÇÃO DE APRENDIZAGEM (VA2)**

*Dokploy e Publicação de Aplicações em Nuvem*

**Instituição**: Universidade Estadual de Goiás (UEG)  
**Curso**: Sistemas de Informação (7º Período)  
**Disciplina**: Infraestrutura para Sistemas de Informação  
**Docente**: Prof. Guiliano Rangel Alves  
**Título**: SEGUNDA VERIFICAÇÃO DE APRENDIZAGEM (VA2) — DOKPLOY E PUBLICAÇÃO DE APLICAÇÕES  
**Data de Início**: 16/05/2026  
**Prazo de Entrega**: 20/06/2026  
**Peso na Nota Final**: 100 pontos (composição da nota conforme plano de ensino)

### **2\. Objetivo Geral**

Esta atividade tem como objetivo consolidar os conhecimentos práticos adquiridos ao longo do semestre sobre infraestrutura em nuvem, virtualização e orquestração de contêineres. O aluno deverá implementar um ambiente de servidor Linux utilizando a Oracle Cloud Infrastructure (OCI) ou alternativas equivalentes, configurar a ferramenta de gerenciamento Dokploy, e realizar o ciclo completo de publicação de uma aplicação web *fullstack* integrada ao GitHub, garantindo sua disponibilidade pública na internet.

### **3\. Requisitos Técnicos Obrigatórios**

#### **3.1 Instalação de Servidor Linux**

O grupo deve provisionar um servidor Linux (preferencialmente Ubuntu 22.04 LTS ou superior). As opções de infraestrutura incluem o *Oracle Cloud Free Tier* (recomendado), *AWS Free Tier*, *Azure for Students* ou, em último caso, uma Máquina Virtual local. É obrigatória a configuração de acesso via SSH, atualização do sistema e ajuste de regras de *firewall*.

#### **3.2 Instalação do Dokploy**

Deverá ser instalado o Dokploy como orquestrador principal. O processo exige a instalação prévia do Docker e Docker Compose. O grupo deve demonstrar o acesso à interface administrativa web e a configuração inicial de segurança.

#### **3.3 Servidor de Página Descritiva**

Implementação de um servidor web (Nginx ou Apache) para hospedar uma página estática HTML. Esta página deve conter a descrição do projeto, as tecnologias utilizadas, os nomes dos integrantes da equipe e os links para o repositório e para a aplicação principal.

#### **3.4 Aplicação Web Completa**

Desenvolvimento ou adaptação de uma aplicação composta por:  
**Backend**: Node.js, Python (Flask/Django) ou Java (Spring).  
**Frontend**: React, Vue ou Angular.  
**Banco de Dados**: PostgreSQL, MySQL ou SQLite.  
O código deve estar hospedado no GitHub com histórico de *commits* que comprovem o desenvolvimento.

#### **3.5 Publicação no Dokploy**

A aplicação deve ser publicada via Dokploy utilizando integração com GitHub Webhooks para *deploy* automático. Devem ser configuradas as variáveis de ambiente necessárias e a persistência de dados via volumes para o banco de dados.

#### **3.6 Disponibilidade na Internet**

A aplicação deve estar acessível publicamente. Caso o servidor possua IP público (OCI/AWS), deve-se utilizar o domínio automático ou IP. Caso seja uma VM local, é obrigatório o uso do [**Tatunnel**](https://tatunnel.guiliano.com.br/) ou similar para exposição do serviço.

### **4\. Critérios de Avaliação (Matriz Detalhada)**

| Etapa | Descrição do Critério | Pontos |
| ----- | ----- | :---: |
| 1 | Infraestrutura Base: Instalação Linux, SSH, Firewall, Docker e Documentação. | 20 |
| 2 | Dokploy: Instalação, configuração inicial, acesso web e documentação. | 20 |
| 3 | Página Descritiva: Servidor Web funcional e conteúdo informativo da equipe. | 15 |
| 4 | Aplicação Web: Backend, Frontend, Banco de Dados e GitHub. | 25 |
| 5 | Publicação: Integração GitHub, Deploy Automático, Variáveis e Volumes. | 15 |
| 6 | Disponibilidade: Acesso via URL pública funcional. | 5 |
| **TOTAL** |  | 100 |

### **5\. Sistema de Pontuação Parcial**

Para garantir uma avaliação justa, cada etapa será pontuada de forma incremental, permitindo que o aluno receba crédito pelo progresso realizado, mesmo que não atinja a funcionalidade total de um componente.

*"A pontuação parcial valoriza o esforço técnico e a documentação do processo de tentativa e erro, essenciais na gestão de infraestrutura."*

| Status da Etapa | Percentual da Pontuação | Exemplo(Etapa de 20 pts) |
| ----- | :---: | ----- |
| Não iniciada | 0% | 0,0 pts |
| Iniciada, mas incompleta (apenas rascunhos/instalação falha) | 40% | 8,0 pts |
| Parcialmente completa (funciona com erros graves) | 70% | 14,0 pts |
| Completa com pequenas falhas (ajustes menores pendentes) | 90% | 18,0 pts |
| Completa e funcional (conforme requisitos) | 100% | 20,0 pts |

### **6\. Cronograma e Datas Importantes**

* 20/06/2026: Prazo final para entrega da documentação e repositório (via Discord/Moodle) e Apresentação e Defesa Oral dos projetos (última aula do semestre).

### **7\. Formato de Entrega**

7.1 Documentação Técnica: Página Descritiva publicada no servidor, com detalhamento da instalação e configurações necessárias.

7.2 Repositório GitHub: Link do repositório público contendo o código-fonte, *Dockerfile*, *docker-compose.yml* e um *README.md* instrutivo.

7.3 Apresentação Oral: Demonstração de 5 a 10 minutos por grupo, focando na arquitetura e no funcionamento da aplicação ao vivo.

### **8\. Orientações Gerais**

8.1 Grupos: Máximo de 02 alunos por grupo. A participação de todos os membros na defesa oral é obrigatória para a atribuição da nota individual.

8.2 Suporte: O atendimento será realizado prioritariamente no canal \#va2-dokploy no Discord. Não serão fornecidas soluções prontas, mas sim orientações para que o grupo encontre o caminho técnico.

Atenção: Plágio de código ou relatórios idênticos entre grupos resultará em nota ZERO para todos os envolvidos, sem direito a recuperação.

### **9\. Exemplos de Aplicações Sugeridas**

Para facilitar o início do desenvolvimento, os grupos podem optar por:

1. Sistema de Tarefas (Todo List): CRUD completo com autenticação simples.  
2. Blog Minimalista: Cadastro de posts e visualização pública.  
3. Catálogo de Produtos: Listagem de itens com busca e detalhes.  
4. Gestão de Agendamentos: Sistema para reserva de horários ou salas.

### **10\. Resumo e Próximos Passos**

A VA2 consolida o aprendizado de todo o semestre, simulando um cenário real de DevOps e Cloud Engineering. Ao finalizar este projeto, o aluno estará apto a gerenciar servidores, orquestrar contêineres e automatizar o ciclo de vida de aplicações modernas.

Próximo passo: Formação dos grupos e criação da conta no *Oracle Cloud Free Tier* para provisionamento da primeira instância Ubuntu.

Prof. Guiliano Rangel Alves

Local e data: Anápolis/GO, 13 de junho de 2026