# Documentação Técnica: Dokploy Local + Cloudflare Tunnel
**Disciplina:** Infraestrutura para Sistemas de Informação (7º Período)  
**Curso:** Bacharelado em Sistemas de Informação  
**Instituição:** Universidade Estadual de Goiás (UEG)  
**Docente:** Prof. Guiliano Rangel Alves  
**Discentes:** Lilian Reis e Matheus Henrique  
**Trabalho da Segunda Verificação de Aprendizagem (VA2) — 2026/1**

---

## 1. Visão Geral da Arquitetura

Esta documentação descreve a implementação de um ambiente de servidor Linux local configurado com orquestração de contêineres e disponibilizado de forma pública na internet. Devido a limitações comuns no provisionamento do *Oracle Cloud Infrastructure (OCI)*, optou-se pela solução de **Virtualização Local associada à exposição de serviços via túneis seguros do Cloudflare (Cloudflare Tunnel)**.

Abaixo, a representação da arquitetura lógica implementada:

```mermaid
graph TD
    subgraph Internet ["Acesso Público (Internet)"]
        PublicUser["Usuário / Desenvolvedor"]
        GitHub["GitHub Webhooks"]
    end

    subgraph CloudflareCloud ["Nuvem Cloudflare"]
        TunnelEntry["*.trycloudflare.com"]
    end

    subgraph LocalVM ["Servidor VM Ubuntu Server (Local)"]
        direction TB
        subgraph HostFirewall ["Firewall UFW"]
            direction TB
            PortSSH["Porta 22 (SSH)"]
            PortHTTP["Porta 80/443 (Traefik)"]
            PortProxy["Porta 8080 (Nginx)"]
            PortApp["Porta 8081 (App Host)"]
            PortSSH ~~~ PortHTTP ~~~ PortProxy ~~~ PortApp
        end

        subgraph DockerSwarm ["Orquestração Docker & Docker Swarm"]
            direction TB
            Dokploy["Dokploy Panel (Porta 3000)"]
            Nginx["Nginx Web Server (Porta 8080)"]
            Traefik["Traefik Proxy (Porta 80/443)"]
            Dokploy ~~~ Nginx ~~~ Traefik
            
            subgraph AppStack ["Stack da Aplicação"]
                direction TB
                AppBackend["Backend (Java Spring - Port 8081)"]
                AppDatabase[(PostgreSQL DB)]
                VolumeDB[("Volume Persistente (pgdata)")]
                AppBackend ~~~ AppDatabase ~~~ VolumeDB
            end
        end
        
        Cloudflared["Agente Cloudflared"]
        HostFirewall ~~~ Cloudflared
    end

    PublicUser -->|HTTPS| TunnelEntry
    GitHub -->|HTTPS Webhook| TunnelEntry
    TunnelEntry -->|Túnel Seguro de Saída| Cloudflared
    Cloudflared -->|localhost:3000| Dokploy
    Cloudflared -->|localhost:8080| Nginx
    Cloudflared -->|localhost:8081| AppBackend
    AppBackend --> AppDatabase
    AppDatabase --- VolumeDB
```

---

## 2. Preparação do Servidor Linux (Infraestrutura Base)

### 2.1 Virtualização da Máquina
O ambiente operacional de suporte foi provisionado utilizando o hypervisor **VirtualBox** com o seguinte perfil técnico:
* **Sistema Operacional:** Ubuntu Server 24.04 LTS (64-bit)
* **Memória RAM:** 2 GB
* **Armazenamento:** 50 GB de Disco Rígido Dinâmico
* **Rede:** Interface configurada em modo **Bridge Adapter** (para obtenção de um IP dinâmico atribuído pelo DHCP da rede local física).

### 2.2 Conexão SSH
O acesso remoto à VM Linux foi estabelecido utilizando o cliente **PuTTY** a partir da máquina hospedeira Windows:
1. No campo **Host Name (or IP address)**, inseriu-se o `<IP_DA_VM>`.
2. A porta configurada foi a padrão **22** com a opção de conexão **SSH**.
3. Clicou-se em **Open** e realizou-se a autenticação informando o usuário `server` e a respectiva senha configurada.

### 2.3 Atualização de Pacotes e Dependências Iniciais
Realizou-se a atualização completa da árvore de pacotes do Ubuntu e a instalação de utilitários cruciais para a manipulação de dados e scripts:
```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y curl wget git unzip software-properties-common
```

---

## 3. Segurança e Firewall (UFW)

Para assegurar o tráfego correto e proteger a VM contra conexões espúrias na rede local, foi configurado o firewall padrão do Ubuntu (*Uncomplicated Firewall - UFW*), permitindo portas seletivas:

```bash
# Ativação do firewall
sudo ufw enable

# Regras de liberação
sudo ufw allow 22/tcp     # SSH (Acesso remoto)
sudo ufw allow 80/tcp     # HTTP (Traefik/Dokploy)
sudo ufw allow 443/tcp    # HTTPS (Traefik/Dokploy)
sudo ufw allow 3000/tcp   # Porta Nativa do Painel Administrativo Dokploy
sudo ufw allow 8080/tcp   # Porta Alternativa para Nginx (Página Descritiva)
sudo ufw allow 8081/tcp   # Porta de Acesso Direto ao Backend
```

---

## 4. Instalação e Configuração do Dokploy

O Dokploy foi adotado como o orquestrador principal e painel de gerenciamento do ciclo de deploy.

### 4.1 Script de Instalação Automatizada
A instalação foi efetuada de forma simplificada por meio do assistente oficial do Dokploy, que gerencia a instalação de dependências como Docker, Docker Compose e configura o Docker Swarm (necessário para o Traefik interno do painel):

```bash
curl -sSL https://dokploy.com/install.sh | sh
```

### 4.2 Acesso Administrativo Inicial
Após o encerramento do script, o painel ficou acessível localmente através da porta `3000`. O primeiro acesso exige a criação de credenciais mestres (E-mail e Senha) para administração do Dokploy.

---

## 5. Configurações de Segurança e Cookies do Dokploy

Ao utilizar túneis e redirecionamentos reversos sem SSL configurado na origem (apenas criptografados pelo Cloudflare na ponta de entrada), é comum que o painel Dokploy recuse a autenticação devido à flag `Secure` aplicada aos cookies de autenticação (Better-Auth). 

Para contornar o problema e permitir logins estáveis, aplicou-se a seguinte atualização no container do Dokploy para aceitar requisições originárias de URLs alternativas/túneis:

```bash
docker service update \
  --env-add BETTER_AUTH_TRUSTED_ORIGINS=http://localhost:3000,https://<URL_DO_TUNNEL_CLOUDFLARE>.trycloudflare.com \
  --env-add BETTER_AUTH_URL=https://<URL_DO_TUNNEL_CLOUDFLARE>.trycloudflare.com \
  dokploy
```

---

## 6. Exposição Pública via Cloudflare Tunnel

Utilizou-se o **Cloudflare Quick Tunnels** (`cloudflared`) para expor os serviços internos sem a necessidade de redirecionamento de portas (port forwarding) no roteador doméstico ou IP público estático.

### 6.1 Instalação do Cliente Cloudflared
```bash
curl -fsSL https://pkg.cloudflare.com/cloudflare-main.gpg | sudo tee /usr/share/keyrings/cloudflare-main.gpg >/dev/null
echo 'deb [signed-by=/usr/share/keyrings/cloudflare-main.gpg] https://pkg.cloudflare.com/cloudflared any main' | sudo tee /etc/apt/sources.list.d/cloudflared.list
sudo apt-get update && sudo apt-get install cloudflared
```

### 6.2 Execução Concorrente dos Túneis
Para manter os túneis rodando simultaneamente sem interrupções, optou-se pela duplicação de sessões ativas no cliente SSH (**PuTTY**). Para cada serviço exposto, uma conexão/janela separada foi aberta e mantida ativa executando o respectivo comando:

* **Sessão 1 (Painel Dokploy):**
  ```bash
  cloudflared tunnel --url http://localhost:3000
  ```

* **Sessão 2 (Página Descritiva - Nginx):**
  ```bash
  cloudflared tunnel --url http://localhost:8080
  ```

* **Sessão 3 (Aplicação Web - Backend):**
  ```bash
  cloudflared tunnel --url http://localhost:8081
  ```

---

## 7. Servidor de Página Descritiva (Nginx)

De acordo com o **Item 3.3** e **Item 7.1** do edital, foi configurada uma página estática HTML servida pelo Nginx.

### 7.1 Arquivos da Página Estática
A página foi criada no diretório `/var/www/descritiva/index.html` contendo os dados do projeto, tecnologias e links de acesso da equipe.

### 7.2 Configuração do Servidor Nginx (Porta 8080)
Como o Traefik (instalado pelo Dokploy) retém o tráfego da porta 80, o Nginx foi reconfigurado para responder na porta **8080**:

```nginx
# Arquivo: /etc/nginx/sites-available/descritiva
server {
    listen 8080;
    server_name _;

    root /var/www/descritiva;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

```bash
# Ativação do site e desativação da configuração padrão
sudo ln -s /etc/nginx/sites-available/descritiva /etc/nginx/sites-enabled/
sudo rm -f /etc/nginx/sites-enabled/default

# Reinício do Nginx
sudo nginx -t
sudo systemctl restart nginx
```

---

## 8. Ciclo de Deploy e Publicação da Aplicação

A stack publicada consiste em um backend **Java Spring Boot**, orquestrado conjuntamente com um banco de dados **PostgreSQL** por meio de um arquivo Docker Compose gerenciado no painel do Dokploy.

### 8.1 Dockerfile da Aplicação (Localizado em `/backend/Dockerfile` no projeto original)
```dockerfile
# Etapa 1: Build com Maven
FROM maven:3.9-eclipse-temurin-21 AS build
WORKDIR /app

# Copia os arquivos de dependências primeiro (cache de camadas) - Caminhos relativos à raiz do repositório
COPY backend/pom.xml .
RUN mvn dependency:go-offline -B

# Copia o código-fonte e compila
COPY backend/src ./src
RUN mvn clean package -DskipTests -B


# Etapa 2: Imagem final leve (apenas JRE)
FROM eclipse-temurin:21-jre-alpine
WORKDIR /app

# Copia o JAR gerado
COPY --from=build /app/target/*.jar app.jar

# Porta padrão do Spring Boot
EXPOSE 8080

# Inicia a aplicação
ENTRYPOINT ["java", "-jar", "app.jar"]

```

### 8.2 Docker Compose de Implantação (Localizado na raiz `/docker-compose.yml`)
```yaml
version: '3.8'

services:
  backend:
    build:
      context: .
      dockerfile: ./backend/Dockerfile
    ports:
      - "8081:8080"
    environment:
      - SPRING_DATASOURCE_URL=jdbc:postgresql://db:5432/${DB_NAME}
      - SPRING_DATASOURCE_USERNAME=${DB_USER}
      - SPRING_DATASOURCE_PASSWORD=${DB_PASSWORD}
      - SPRING_JPA_HIBERNATE_DDL_AUTO=update
      - SPRING_PROFILES_ACTIVE=prod
      - APP_JWT_SECRET=${APP_JWT_SECRET}
      - GEMINI_API_KEY=${GEMINI_API_KEY}
      - TELEGRAM_BOT_TOKEN=${TELEGRAM_BOT_TOKEN}
      - WHATSAPP_VERIFY_TOKEN=${WHATSAPP_VERIFY_TOKEN}
      - WHATSAPP_ACCESS_TOKEN=${WHATSAPP_ACCESS_TOKEN}
    depends_on:
      db:
        condition: service_healthy
    restart: unless-stopped

  db:
    image: postgres:15-alpine
    environment:
      POSTGRES_USER: ${DB_USER}
      POSTGRES_PASSWORD: ${DB_PASSWORD}
      POSTGRES_DB: ${DB_NAME}
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${DB_USER} -d ${DB_NAME}"]
      interval: 10s
      timeout: 5s
      retries: 5
    restart: unless-stopped

volumes:
  pgdata:
```

### 8.3 Integração com GitHub Webhooks (CI/CD Automático)
1. No Dokploy, o repositório GitHub foi conectado via autenticação OAuth.
2. Criou-se um serviço do tipo **Compose** apontando para o arquivo `./docker-compose.yml` da branch ativa.
3. Copiou-se a **URL do Webhook** de deploy fornecida pelo Dokploy.
4. No repositório GitHub, a URL foi cadastrada em **Settings → Webhooks** com o tipo `application/json` ativado para eventos de `push`.
5. Qualquer alteração no código enviada ao repositório agora dispara o rebuild e o redeploy imediato e automatizado da aplicação.

---

## 9. Links Úteis e Status do Ambiente

* **Página Descritiva:** `https://<random-nginx-name>.trycloudflare.com` (Exposta via Cloudflare Tunnel na porta 8080)
* **Dokploy Console:** `https://<random-dokploy-name>.trycloudflare.com` (Exposto via Cloudflare Tunnel na porta 3000)
* **API Backend:** `https://<random-api-name>.trycloudflare.com` (Exposto via Cloudflare Tunnel na porta 8081)
* **Repositório da Aplicação (Controle Financeiro):** [GitHub - ControleFinanceiro](https://github.com/lilianreis/ControleFinanceiro)
