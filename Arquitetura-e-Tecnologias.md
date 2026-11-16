# Arquitetura e Tecnologias

---

## Mapeamento da Stack Tecnológica

O projeto adota uma arquitetura moderna e integrada para garantir alta disponibilidade, baixo tempo de resposta em dispositivos móveis e facilidade de manutenção.

| Camada | Tecnologia Selecionada | Função no Sistema |
| :--- | :--- | :--- |
| **Front-end / Interface** | React | Componentização dinâmica, aplicação do Design Solar e responsividade *Mobile-First*. |
| **Back-end / Regras** | Node.js | Processamento das regras de negócio, cadastros e algoritmos de geração de chaves. |
| **Banco de Dados e Auth** | Supabase (PostgreSQL) | Persistência relacional estruturada de atletas, torneios e placares, além de autenticação. |

---

## Justificativa Técnica e Evolução da Arquitetura

Para o desenvolvimento do website **CHAVEIA**, definiu-se a pilha tecnológica composta por **React** no *Front-end*, **Node.js** no *Back-end* e **Supabase** como banco de dados e autenticação. Priorizou-se a construção de uma interface responsiva, leve e de fácil manutenção, garantindo que atletas e organizadores consigam acessar e gerenciar chaves de torneios diretamente de dispositivos móveis na praia, por meio de um conjunto de tecnologias com curva de aprendizado eficiente e alto nível de integração.

A definição dessa arquitetura passou por um processo de amadurecimento técnico ao longo da concepção do sistema:

* **Camada de Apresentação (HTML/CSS $\rightarrow$ React):** Partiu-se inicialmente da estrutura tradicional com HTML e CSS puros, evoluindo para o **React** devido à necessidade de componentização e atualização dinâmica da tela — fatores essenciais para manipular os cards de confrontos, filtros por praias e chaves eliminatórias sem recarregar a página.
* **Camada de Servidor (Python/FastAPI $\rightarrow$ Node.js):** Embora tenha se considerado inicialmente o Python com FastAPI, optou-se pelo **Node.js** visando unificar o desenvolvimento em JavaScript entre cliente e servidor, o que simplificou a comunicação entre as camadas e a manutenção do código.
* **Camada de Persistência (MySQL $\rightarrow$ Firebase $\rightarrow$ Supabase):** Inicialmente cogitou-se o MySQL, que exigiria maior configuração manual de infraestrutura e servidor; em seguida avaliou-se o Firebase, descartado posteriormente por sua estrutura não relacional (NoSQL), menos aderente às relações estruturadas entre torneios, atletas e partidas. Por fim, consolidou-se a escolha pelo **Supabase**, que uniu a estrutura confiável de um banco relacional (PostgreSQL) com a praticidade de recursos prontos de autenticação e API integrada.

---

## Padrões de Integração

1. **Comunicação Web:** Uso de requisições assíncronas via API REST para atualizar as chaves de jogos e placares sem necessidade de recarregar a página.
2. **Redirecionamento Externo:** Utilização do protocolo `https://wa.me/` para abertura direta do aplicativo WhatsApp sem intermediação de servidores de chat próprios.