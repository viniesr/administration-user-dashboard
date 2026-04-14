<h1 align="center">VLF System - Admin Dashboard UI/UX</h1>

<p align="center">
  Um Design System completo e protótipo de alta fidelidade para gestão corporativa de usuários, controle de permissões e logs de auditoria.
</p>

<p align="center">
  <a href="https://www.figma.com/proto/ghVXBoVmoq6QhVyOtfVRKY/Prot%C3%B3tipo-desktop?page-id=0%3A1&node-id=183-468&p=f&viewport=-182%2C145%2C0.32&t=HQYhEfQykxhXKrfJ-1&scaling=contain&content-scaling=fixed&starting-point-node-id=183%3A468&show-proto-sidebar=1" target="_blank">
    <img src="https://img.shields.io/badge/Figma-Visualizar_Protótipo-F24E1E?style=for-the-badge&logo=figma&logoColor=white" alt="Visualizar no Figma" />
  </a>
</p>

<br>

<p align="center">
  <img src="assets/CAPA.png" alt="Preview do VLF System" width="100%">
</p>

## ?? Sobre o Projeto

O **VLF System** nasceu da necessidade de modernizar e centralizar a visão administrativa (Admin View) de sistemas de gestão. O foco deste projeto foi criar uma interface limpa, escalável e com forte feedback visual, permitindo que administradores gerenciem bases de usuários densas sem atrito cognitivo.

Este projeto não é apenas um layout estático; ele foi construído com uma mentalidade de **Engenharia Front-end**, utilizando lógicas de estado, variáveis booleanas e componentização modular dentro do Figma para simular uma aplicação real.

## ?? Principais Funcionalidades

* **Dashboard de KPIs:** Visão macro de usuários ativos, suspensos e alertas de segurança em tempo real.
* **Gestão de Usuários (CRUD):** Fluxos completos para visualizar, editar, criar e bloquear/desbloquear acessos.
* **Controle de Permissões Granular:** Painel dedicado para habilitar/desabilitar permissões específicas (Visualizar, Criar, Excluir).
* **Logs de Auditoria:** Tabela de rastreabilidade de ações críticas de segurança do sistema.
* **Filtragem Dinâmica:** Sistema de filtros na tabela utilizando troca de estados e instâncias visuais.

---

## ?? Arquitetura do Design System

Para garantir a consistência visual e facilitar o *handoff* para o desenvolvimento, o projeto conta com uma biblioteca de componentes robusta. 

<img src="assets/design_system.png" alt="Componentes e Variantes" width="100%">

### Lógicas Implementadas no Protótipo:
* **Auto Layout:** Utilizado em 100% dos cards e tabelas para garantir responsividade e espaçamentos matematicamente precisos.
* **Variáveis e Estados Booleano:** Implementação de lógicas do tipo `Set variable to true/false` para controlar o estado global de botões (ex: Toggle de Bloqueio/Desbloqueio) sem precisar duplicar telas inteiras.
* **Interactive Components:** Menus dropdown, overlays de confirmação de exclusão e inputs com estados de foco integrados nativamente.

---

## ?? Demonstração dos Fluxos

Aqui estão alguns dos fluxos interativos configurados no protótipo:

### 1. Filtragem Dinâmica da Tabela
Navegação entre diferentes estados de visualização de dados utilizando lógicas de *Smart Animate* para simular requisições de banco de dados e aplicação de filtros em tempo real.

<p align="center">
  <img src="assets/usertable.gif" alt="Animação da filtragem da tabela" width="80%">
</p>

### 2. Gestão de Perfil e Permissões
Navegação fluida pelo perfil do usuário, demonstrando a alteração de dados, controle de permissões (switches on/off) e o fluxo de bloqueio/desbloqueio de acesso.

<p align="center">
  <img src="assets/userview.gif" alt="Animação da visão e edição do usuário" width="80%">
</p>

### 3. Cadastro de Novos Usuários
Fluxo completo e interativo para a adição de um novo membro ao sistema, validando a seleção de níveis de acesso e escolha de avatar.

<p align="center">
  <img src="assets/cadastro.gif" alt="Animação do cadastro de usuário" width="80%">
</p>

---

## ?? Como visualizar

1. Acesse o protótipo interativo [clicando aqui](https://www.figma.com/proto/ghVXBoVmoq6QhVyOtfVRKY/Prot%C3%B3tipo-desktop?page-id=0%3A1&node-id=183-468&p=f&viewport=-182%2C145%2C0.32&t=HQYhEfQykxhXKrfJ-1&scaling=contain&content-scaling=fixed&starting-point-node-id=183%3A468&show-proto-sidebar=1).
2. Para explorar o arquivo fonte, componentes e variáveis, a permissão de visualização do editor está habilitada no mesmo link.

---
*Desenvolvido por Vinícius Ramos, Fernanda Anacleto e Livya Carneiro*