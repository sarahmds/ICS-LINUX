## 1. Máquinas virtuais

![Máquinas virtuais do projeto](apresentacoes/máquinas.png)

Ambiente composto pelo servidor de banco de dados, servidor web e máquina cliente.

## 2. Máquina cliente

![Configuração da máquina cliente](apresentacoes/cliente.png)

Máquina cliente com Debian de 64 bits.

## 3. Servidor web

![Configuração do servidor web](apresentacoes/web.png)

Servidor web `servidor-web` com Debian de 64 bits.

## 4. Servidor de banco de dados

![Configuração do servidor de banco de dados](apresentacoes/database-server.png)

Servidor dedicado ao banco de dados, com suas interfaces de rede configuradas.

## 5. Endereços de rede

![Endereços de rede do servidor de banco de dados](apresentacoes/ip.png)

Saída de `ip addr`, com as interfaces e os endereços de rede do servidor de banco de dados.

## 6. Banco de dados da loja

![Banco de dados e produtos cadastrados](apresentacoes/db.png)

MariaDB em execução, banco `loja_db`, tabelas `Pedido` e `Produto` e produtos cadastrados.

## 7. Teste de conectividade local

![Ping para o endereço local](apresentacoes/ping.png)

Ping para `127.0.0.1`, confirmando a conectividade de loopback.

## 8. Loja no navegador

![Página da loja no navegador](apresentacoes/vitrine.png)

Vitrine da LojaInfoWeb com o catálogo de produtos.

## 9. Painel administrativo

![Painel administrativo da loja](apresentacoes/adm-local.png)

Painel administrativo com opções para gerenciar pedidos e produtos.

## 10. Vitrine no ambiente local

![Vitrine local da LojaInfoWeb](apresentacoes/vitrine-local.png)

Vitrine local acessada pelo domínio `lojainfoweb.com.br`.

## 11. Resolução do domínio e conectividade a partir do cliente

![Ping do cliente para lojainfoweb.com.br](apresentacoes/ping-cliente-local.png)

O domínio `lojainfoweb.com.br` resolve para `10.25.1.74`; o ping feito pelo cliente teve 0% de perda de pacotes.

## 12. Requisições registradas pelo Apache

![Log de acesso do Apache no servidor frontend](apresentacoes/log-apache-srv-frontend.png)

Log do Apache com requisições `GET` bem-sucedidas (`200`) para a página inicial e `store.css`, feitas pelo Firefox em Linux x86_64.
