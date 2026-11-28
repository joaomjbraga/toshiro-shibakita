# 🐳 Docker: Utilização Prática no Cenário de Microsserviços

![Docker](https://img.shields.io/badge/Docker-blue)
![Nginx](https://img.shields.io/badge/Nginx-green)
![PHP](https://img.shields.io/badge/PHP-purple)
![MySQL](https://img.shields.io/badge/MySQL-orange)
![Linux](https://img.shields.io/badge/Linux-lightgrey)

Projeto prático desenvolvido durante a Live Coding ministrada por **Denilson Bonatti** (*Expert Instructor* na **Digital Innovation One - DIO**), utilizando o estudo de caso fictício **"A História de Toshiro Shibakita"** para demonstrar a aplicação real de containers em uma arquitetura de microsserviços.

---

## Sobre o Projeto

Muito se fala sobre containers e, consequentemente, sobre o **Docker** no ambiente moderno de desenvolvimento. Mas qual é a real função de um container em cenários de microsserviços e quais exemplos práticos podem ser aplicados no dia a dia?

Este projeto responde a essas perguntas na prática, migrando uma aplicação monolítica tradicional para um ambiente containerizado com múltiplas réplicas independentes, simulando um cenário próximo ao de produção em nuvem.

---

## Arquitetura da Solução

A solução divide a responsabilidade da aplicação em camadas isoladas e comunicáveis:

1. **Load Balancer (Nginx):** Atua como porta de entrada (*Reverse Proxy*) escutando na porta `4500`. Ele recebe todas as requisições externas e as distribui de forma equilibrada (algoritmo *Round Robin*) entre as instâncias disponíveis da aplicação.
2. **Camada de Aplicação (Microsserviços Web / PHP):** Múltiplas réplicas idênticas da aplicação rodando em containers independentes. Cada container processa a lógica de negócio, insere registros e retorna na tela o seu próprio identificador (`Host`).
3. **Camada de Persistência (MySQL):** Banco de dados centralizado que recebe as gravações feitas pelas diferentes réplicas da aplicação; cada registro guarda o `Host` da réplica que o criou.

### Fluxo da Requisição
```text
[ Cliente / curl ] 
       │
       ▼ (Porta 4500)
[ Nginx Load Balancer ]
       │
       ├───► [ Réplica App 1 ] ──┐
       ├───► [ Réplica App 2 ] ──┼──► [ Banco de Dados MySQL ]
       └───► [ Réplica App 3 ] ──┘
```

---

## Pré-requisitos

Para reproduzir este ambiente em uma instância em nuvem (ou localmente, ajustando os IPs), você precisará de:
* **Sistema Operacional:** Linux (Ubuntu/Debian recomendado) ou WSL2 no Windows.
* **Docker Engine:** Instalado e em execução.

---

## Como Executar

### 1. Obtenha o projeto

Baixe/extraia os arquivos deste projeto em uma pasta de sua máquina e entre nela pelo terminal:
```bash
cd toshiro-shibakita-main
```

### 2. Build da imagem do Load Balancer
Gere a imagem Docker customizada do Nginx contendo as regras de proxy reverso e balanceamento:
```bash
docker build -f dockerfile -t nginx-lb .
```

### 3. Suba o container do Load Balancer
Inicie o container em segundo plano (`-d`), mapeando a porta `4500` do host para a porta `4500` do container:
```bash
docker run -d --name nginx-lb -p 4500:4500 nginx-lb
```

> **Nota:** as réplicas PHP não estão neste repositório elas correspondem às instâncias criadas na AWS durante a aula. Antes de testar, ajuste os IPs em `nginx.conf` e os dados de conexão em `index.php` (`$servername`, `$username`, `$password`, `$database`) conforme o seu ambiente.

### 4. Importe a tabela no banco

O arquivo `banco.sql` cria a tabela `dados` usada por `index.php`. Importe-o no database `meubanco` (que precisa existir previamente):

```bash
mysql -u root -p meubanco < banco.sql
```

Se o MySQL estiver em outra máquina, informe `-h <host_do_banco>` no comando.

### 5. Teste o Balanceamento de Carga
Execute o comando `curl` repetidas vezes para simular múltiplos acessos:
```bash
curl http://localhost:4500
```

**Resultado esperado:** quando as três réplicas estiverem acessíveis, o campo **`Host`** exibido na resposta HTML/texto irá alternar entre os IDs/nomes das três réplicas configuradas, comprovando que o Nginx está distribuindo a carga corretamente.

---

## 🧹 Comandos Úteis de Gerenciamento

* **Verificar containers em execução:**
  ```bash
  docker ps
  ```
* **Visualizar logs do Load Balancer em tempo real:**
  ```bash
  docker logs -f nginx-lb
  ```
* **Parar e remover o container:**
  ```bash
  docker stop nginx-lb && docker rm nginx-lb
  ```

---

## 🎓 Créditos e Referências

* **Instrutor:** Denilson Bonatti
* **Plataforma de Ensino:** [Digital Innovation One (DIO)](https://dio.me)
* **Tema:** Docker Utilização prática no cenário de Microsserviços
