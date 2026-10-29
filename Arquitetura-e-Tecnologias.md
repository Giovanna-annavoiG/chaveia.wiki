# Arquitetura e Tecnologias

---

## Mapeamento da Stack Tecnológica

O projeto adota uma arquitetura descentralizada para garantir alta disponibilidade, baixo tempo de resposta e facilidade de manutenção.

| Camada | Tecnologia Selecionada | Função no Sistema |
| :--- | :--- | :--- |
| **Interface** | HTML5 | Estruturação semântica das páginas web. |
| **Estilização** | CSS3 | Implementação do Design Solar e responsividade técnica. |
| **Lógica do Cliente** | JavaScript | Manipulação dinâmica do DOM e comportamento PWA. |
| **Servidor / Regras** | Python | Processamento dos algoritmos de chaveamento. |
| **Persistência** | MySQL | Armazenamento de dados estruturados de torneios e vagas. |

---

## Padrões de Integração

1. **Comunicação Web:** Uso de requisições assíncronas para atualizar as chaves de jogos sem necessidade de recarregar a página.
2. **Redirecionamento Externo:** Utilização do protocolo `https://wa.me/` para abertura direta do aplicativo WhatsApp sem intermediação de servidores de chat próprios.