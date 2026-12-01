# # Jogo de Adivinhação com Flask — Docker Compose

## 1. Visão geral

Este projeto consiste em um jogo de adivinhação desenvolvido com Flask no backend e React no frontend.

A infraestrutura foi containerizada utilizando Docker Compose, com PostgreSQL para persistência dos dados e NGINX como proxy reverso e balanceador de carga.

A solução permite executar os componentes de forma integrada, com possibilidade de escalar as instâncias do backend e atualizar as versões das imagens.

## 2. Arquitetura da solução

A aplicação é composta pelos seguintes serviços:

| Serviço | Tecnologia | Responsabilidade |
|---|---|---|
| Frontend | React + NGINX | Interface do jogo e proxy reverso |
| Backend 1 | Python 3.12 + Flask | Processamento das requisições |
| Backend 2 | Python 3.12 + Flask | Segunda instância do backend |
| Banco de dados | PostgreSQL 16 | Armazenamento persistente dos jogos |

### Fluxo da aplicação

1. O usuário acessa a aplicação pelo navegador.
2. O NGINX recebe as requisições HTTP.
3. As requisições da API são encaminhadas para as instâncias Flask.
4. O NGINX distribui as requisições entre os backends utilizando o algoritmo `least_conn`.
5. Os backends consultam e armazenam informações no PostgreSQL.
6. Os dados são mantidos em um volume Docker persistente.

**URL de acesso:** http://localhost

## 3. Estrutura dos arquivos

```text
guess_game/
├── docker-compose.yml
├── Dockerfile.backend
├── requirements.txt
├── run.py
├── guess/
├── repository/
└── frontend/
    ├── Dockerfile
    └── nginx.conf
```

## 4. Tecnologias utilizadas

- Docker e Docker Compose
- Python 3.12
- Flask 3.0.3
- Node.js 18
- React 18
- NGINX 1.27
- PostgreSQL 16

## 5. Configuração e execução

### Pré-requisitos

- Docker Desktop instalado.
- Docker Compose disponível.
- Git instalado.

### Clonar o repositório

```bash
git clone https://github.com/fams/guess_game.git
cd guess_game
```

### Construir as imagens

```bash
docker compose build
```

### Iniciar os serviços

```bash
docker compose up -d
```

### Verificar os containers

```bash
docker compose ps
```

### Acessar a aplicação

Abra o navegador e acesse:

http://localhost

## 6. Configuração dos containers

### Backend

O backend utiliza Python 3.12 e Flask.

O Dockerfile instala as dependências do arquivo `requirements.txt` e disponibiliza a aplicação na porta 5000.

Foram configuradas duas instâncias do backend:

- backend1
- backend2

Ambas utilizam a mesma imagem e compartilham o acesso ao banco PostgreSQL.

### Frontend

O frontend utiliza Node.js 18 para construir a aplicação React.

Foi utilizado um processo de build em múltiplas etapas (*multi-stage build*), no qual a aplicação é compilada e os arquivos finais são servidos pelo NGINX.

### NGINX

O NGINX atua como proxy reverso e balanceador de carga.

A configuração utiliza o algoritmo `least_conn`, direcionando as requisições para a instância com menos conexões ativas.

As requisições da API são encaminhadas para o grupo de backends, enquanto as demais requisições servem a interface React.

### PostgreSQL

O PostgreSQL utiliza uma imagem independente e possui volume persistente configurado:

```yaml
volumes:
  - postgres_data:/var/lib/postgresql/data
```

Essa configuração permite preservar os dados mesmo quando os containers são removidos e recriados.

## 7. Persistência dos dados

Para verificar os jogos armazenados no banco:

```bash
docker compose exec db psql -U postgres -d postgres -c "SELECT game_id, attempts FROM game;"
```

Para testar a persistência:

```bash
docker compose down
docker compose up -d
```

O volume do PostgreSQL é preservado nesse processo.

**Atenção:** não utilizar `docker compose down -v` caso queira manter os dados, pois essa opção remove os volumes.

## 8. Atualização das imagens

As imagens possuem versões definidas no arquivo `docker-compose.yml`.

Exemplo:

```yaml
image: guess-game-backend:1.0
```

Para atualizar a versão, altere a identificação da imagem e reconstrua os serviços:

```bash
docker compose build
docker compose up -d
```

Essa estratégia permite controlar as versões dos componentes da aplicação.

## 9. Políticas de reinicialização

Os serviços possuem a política:

```yaml
restart: unless-stopped
```

Essa configuração permite que os containers sejam reiniciados automaticamente em situações de falha ou reinicialização do Docker, desde que não tenham sido parados manualmente.

## 10. Testes realizados

Foram realizados os seguintes testes durante a implementação:

| Teste | Resultado |
|---|---|
| Construção das imagens Docker | Aprovado |
| Inicialização dos serviços | Aprovado |
| Healthcheck do PostgreSQL | Aprovado |
| Acesso ao frontend pelo NGINX | Aprovado |
| Criação de jogos | Aprovado |
| Participação em jogos | Aprovado |
| Comunicação com PostgreSQL | Aprovado |
| Persistência após recriação dos containers | Aprovado |
| Configuração do balanceamento NGINX | Implementada |

A persistência foi validada removendo os containers com `docker compose down`, recriando-os e verificando que os registros dos jogos continuavam disponíveis no PostgreSQL.

## 11. Funcionalidades originais do jogo

- Criação de um novo jogo com uma senha fornecida pelo usuário.
- Tentativa de adivinhar a senha.
- Feedback sobre letras corretas e suas respectivas posições.
- Armazenamento das senhas utilizando Base64.
- Retorno de mensagens para tentativas incorretas.

### Principais rotas

- `/create`: cria um novo jogo e retorna um identificador.
- `/guess/<game_id>`: recebe uma tentativa e compara com a senha armazenada.

### Classes importantes

- `Guess`: responsável pela lógica de comparação entre a senha e a tentativa.
- `WrongAttempt`: exceção utilizada quando a tentativa está incorreta.

## 12. Como jogar

### Criar um jogo

1. Acesse http://localhost.
2. Digite uma frase secreta.
3. Crie o jogo.
4. Guarde o identificador gerado (`game_id`).

### Participar de um jogo

1. Acesse a opção de participação.
2. Informe o identificador do jogo.
3. Digite uma tentativa.
4. Envie para receber o resultado.

## 13. Comandos úteis

Verificar os serviços:

```bash
docker compose ps
```

Visualizar os logs:

```bash
docker compose logs -f
```

Visualizar os logs de um backend:

```bash
docker compose logs -f backend1
```

Parar os serviços:

```bash
docker compose stop
```

Iniciar novamente:

```bash
docker compose start
```

Remover containers e rede, preservando os volumes:

```bash
docker compose down
```

## 14. Melhorias futuras

- Implementar monitoramento dos containers.
- Adicionar métricas de desempenho.
- Implementar autenticação de usuários.
- Aprimorar o escalonamento das instâncias do backend.
- Implementar automação de deploy.
- Adicionar testes automatizados de integração.

## 15. Licença

Este projeto está licenciado sob a MIT License, conforme o repositório original.