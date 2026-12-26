# Hermes Agent na Oracle Cloud com Telegram e Gemini

Implantação de um agente de IA pessoal, disponível 24 horas pelo Telegram, em uma instância gratuita da Oracle Cloud. O agente roda em Docker, ao lado de um n8n que já estava em produção.

O [Hermes Agent](https://github.com/NousResearch/hermes-agent) é um projeto de código aberto da Nous Research. Este repositório documenta a minha instalação e configuração.

## Arquitetura

```
Telegram  <-->  Hermes Agent (Docker)  <-->  API do Google Gemini
                       |
        Oracle Cloud, Ubuntu 24.04 (ARM)
                       |
             n8n e Ollama (outros containers)
```

## Tecnologias

- Oracle Cloud, VM.Standard.A1.Flex (2 OCPUs, 12 GB de RAM)
- Ubuntu 24.04 e Docker
- Hermes Agent
- Google Gemini (`gemini-3.5-flash-lite`)
- Bot do Telegram

## Pré-requisitos

- Servidor Linux com Docker e pelo menos 2 GB de RAM livres
- Chave de API do Gemini, criada no Google AI Studio
- Token de um bot, criado no @BotFather
- ID numérico do Telegram, informado pelo @userinfobot

## Instalação

### 1. Verificar os recursos do servidor

```bash
free -h
df -h /
sudo docker ps
```

### 2. Criar a pasta de dados e baixar a imagem

```bash
mkdir -p ~/.hermes && chmod 700 ~/.hermes
sudo docker pull nousresearch/hermes-agent
```

### 3. Configurar o modelo de IA

```bash
sudo docker run -it --rm \
  -e PUID=$(id -u) -e PGID=$(id -g) \
  -v ~/.hermes:/opt/data \
  nousresearch/hermes-agent setup
```

### 4. Configurar o Telegram

```bash
sudo docker run -it --rm \
  -e PUID=$(id -u) -e PGID=$(id -g) \
  -v ~/.hermes:/opt/data \
  nousresearch/hermes-agent setup gateway
```

Informe o ID em `Allowed user IDs`. Se o campo ficar vazio, qualquer pessoa pode usar o bot.

### 5. Iniciar em segundo plano

```bash
sudo docker run -d --name hermes \
  --restart unless-stopped \
  --memory=4g \
  -e PUID=$(id -u) -e PGID=$(id -g) \
  -v ~/.hermes:/opt/data \
  nousresearch/hermes-agent gateway run
```

### 6. Definir modelo e idioma

```bash
sudo docker exec -u hermes hermes hermes config set model.default gemini-3.5-flash-lite
sudo docker exec -u hermes hermes hermes config set display.language pt
sudo docker restart hermes
```

Para o agente responder sempre em português, acrescentei uma instrução ao arquivo `~/.hermes/SOUL.md`.

## Segurança

- Acesso ao bot restrito por lista de usuários permitidos
- Nenhuma porta do agente publicada na internet
- Limite de 4 GB de memória, para não afetar os outros containers
- Chaves e tokens guardados somente no servidor, fora deste repositório

## Problema encontrado e solução

**Sintoma:** o bot retornava erro no Telegram.

**Diagnóstico:** os registros (`sudo docker logs --tail 50 hermes`) mostraram `HTTP 503`, sobrecarga temporária do modelo `gemini-3.8-flash` nos servidores do Google. O `gemini-3.6-flash` apresentou o mesmo erro.

**Solução:** troca para o `gemini-3.5-flash-lite`. Em três testes seguidos, as respostas vieram sem erro, em cerca de 12 segundos.

## Comandos úteis

| Ação | Comando |
|---|---|
| Ver o status | `sudo docker ps` |
| Ver os registros | `sudo docker logs --tail 50 hermes` |
| Reiniciar | `sudo docker restart hermes` |
| Parar | `sudo docker stop hermes` |

## Autora

Patrícia Freitas, [@patriciasfreitas-cell](https://github.com/patriciasfreitas-cell)

Instalação feita com apoio do Claude, assistente de IA da Anthropic.
