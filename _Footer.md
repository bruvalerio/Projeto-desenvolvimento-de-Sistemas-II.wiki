# TG6 – Descrição da arquitetura do sistema

## <img width="776" alt="Captura de Tela 2024-05-27 às 23 54 54" src="https://github.com/bruvalerio/Projeto-desenvolvimento-de-Sistemas-II/assets/129632889/0b53971b-d1fb-4bfc-b2ae-9570de1f4130">

# Aplicativo Móvel:

## Interface do Usuário: Esta é a interface que os usuários finais interagem.

## Carrinho de Compras: Os usuários podem adicionar itens ao carrinho de compras.

## Pagamento: A etapa final onde os usuários realizam o pagamento dos itens selecionados.

# Plataforma Online:

## Catálogo de Produtos: Exibe os produtos disponíveis para compra.

## Gerenciamento de Inventário: Controla o estoque dos produtos.

## Processamento de Pedidos: Lida com a confirmação e a gestão dos pedidos realizados.

# Backend:

## Serviços de Suporte: Provê suporte ao cliente e outras funcionalidades de suporte.

## Serviços de Pagamento: Trata a verificação e processamento dos pagamentos.

## Banco de Dados: Armazena dados de produtos, usuários, pedidos, etc.

## Serviços de Autenticação: Gerencia a autenticação dos usuários.

# Interações:

## A "Interface do Usuário" do Aplicativo Móvel se comunica com o "Catálogo de Produtos" da Plataforma Online para exibir produtos.

## O "Carrinho de Compras" do Aplicativo Móvel interage com o "Processamento de Pedidos" na Plataforma Online para gerenciar os pedidos.

## O "Pagamento" no Aplicativo Móvel conecta-se com os "Serviços de Pagamento" no Backend.

## "Serviços de Pagamento" no Backend também conecta-se com "Serviços de Autenticação" para garantir que apenas usuários autenticados realizem pagamentos.

## "Serviços de Suporte" no Backend podem se comunicar com "Serviços de Autenticação" para verificar a autenticidade das solicitações.

