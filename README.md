# Aplicação P2P para Compartilhamento de Arquivos. <br>

## Resumo sobre Redes P2P (Peer-to-Peer): <br>

### Redes P2P (peer-to-peer) são arquiteturas descentralizadas onde cada nó, chamado de peer, pode atuar como cliente e servidor ao mesmo tempo. Diferente do modelo cliente-servidor tradicional, os peers compartilham diretamente recursos como arquivos, dados ou serviços, sem a necessidade de um servidor central. Exemplos de aplicações P2P incluem redes de compartilhamento de arquivos (como BitTorrent), comunicação direta entre usuários e até soluções de blockchain. <br>

## O código implementa uma aplicação P2P para compartilhamento de arquivos. Ele possui dois modos principais: <br>

1. Modo Servidor: o peer atua como servidor e disponibiliza arquivos que estão em uma pasta
chamada 'compartilhado'. Quando outro peer solicita a lista de arquivos ou um download, o servidor
responde diretamente.<br>

2. Modo Cliente: o peer atua como cliente e pode se conectar a outro peer para listar os arquivos
disponíveis e fazer o download do arquivo desejado. <br>

# O que o código faz e como funciona: <br>

## Como funciona? <br>

## Servidor:<br>

+ Escolha a opção 1 no menu.
+ Adicione arquivos na pasta compartilhado.
+ Ele ficará aguardando peers que queiram baixar os arquivos. <br>

## Cliente: <br>

- Escolha a opção 2 no menu.
- Conecte ao IP do servidor.
- Liste arquivos disponíveis e baixe o desejado. <br>

## O código utiliza sockets TCP para estabelecer comunicação entre os peers. As funções principais são: <br>
- start_server(): inicia o servidor e aguarda conexões.<br>
- handle_client(): processa pedidos de clientes (listar arquivos ou enviar arquivos).<br>
- list_files(): conecta a outro peer para listar arquivos disponíveis.<br>
- download_file(): baixa um arquivo específico de outro peer.<br>

### O usuário pode escolher no menu inicial se deseja atuar como servidor ou cliente.



