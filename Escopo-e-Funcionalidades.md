# Escopo e Funcionalidades do MVP

---
## Objetivo Geral
Desenvolver uma aplicação web responsiva denominada **CHAVEIA**, acessível diretamente pelo navegador sem necessidade de instalação, voltada à automação de chaveamentos, gestão de inscrições e conexão entre praticantes de esportes de areia em Santos.

## Objetivos Específicos
Para atingir o objetivo geral, estabelecem-se os seguintes objetivos específicos:
* **Projetar** uma interface *Mobile-First* acolhedora e de alto contraste, com fluxo simplificado (baixo atrito), visando incentivar a adesão de novos praticantes e garantir legibilidade sob luz solar;
* **Implementar** a camada de apresentação dinâmica em **React** integrada a uma API em **Node.js**, automatizando a geração de chaves, o emparelhamento de competidores e a atualização instantânea dos placares;
* **Estruturar** a persistência de dados e a autenticação de usuários por meio da plataforma **Supabase**, assegurando a integridade dos registros de atletas, torneios e resultados;
* **Validar** a usabilidade, a responsividade e a estabilidade do sistema por meio de cenários simulados de torneios esportivos em dispositivos móveis.

---

## A Solução CHAVEIA

O CHAVEIA foi projetado sob a premissa de fricção zero, eliminando etapas burocráticas para garantir que o usuário consiga visualizar chaves ou encontrar partidas em poucos segundos.

---

## Funcionalidades Principais do MVP

1. **Algoritmo de Chaveamento Reativo:** Geração automatizada de tabelas e cruzamento de confrontos. A visualização das chaves atualizadas, sem necessidade de cadastro prévio.

2. **Mural Público de Desfalques Geolocalizado:** A relação de partidas que necessitam de jogadores avulsos no momento.

3. **Conexão Nativa Peer-to-Peer:** Ao selecionar uma vaga disponível no mural de desfalques, o atleta avulso é redirecionado diretamente para uma conversa privada no WhatsApp do organizador da partida.

---

## Diretrizes de Design e Acessibilidade

| Pilar de Design | Aplicação Prática |
| :--- | :--- |
| **Fricção Zero** | Conclusão das tarefas principais em poucos cliques, sem obrigatoriedade de login. |
| **Design Solar** | Paleta de cores de alto contraste e tipografia dimensionada para leitura perfeita sob a luz do sol. |
| **Arquitetura PWA** | Carregamento rápido e consumo mínimo de dados móveis em celulares. |