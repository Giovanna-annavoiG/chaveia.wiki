<div align="center">

<img width="540" alt="Logo CHAVEIA" src="https://github.com/user-attachments/assets/565c2e2e-31fa-43ef-9cf4-a888f4517235" />

# Prototipação e Design — CHAVEIA

![Status](https://img.shields.io/badge/Prot%C3%B3tipo-Desktop%20%26%20Mobile%20Prontos-16A34A?style=flat-square)
![Ferramentas](https://img.shields.io/badge/Ferramentas-Figma%20%2B%20Google%20Stitch-0050CC?style=flat-square)
![Conceito](https://img.shields.io/badge/Design-Solar%20%7C%20Mobile--First-F59E0B?style=flat-square)
![Acessibilidade](https://img.shields.io/badge/Contraste-WCAG%20AAA-0F172A?style=flat-square)

[Diretrizes](#-1-diretrizes-de-design) ·
[Processo e Ferramentas](#-2-identidade-visual-e-processo-de-prototipação) ·
[Navegação e Responsividade](#-3-arquitetura-de-navegação-e-responsividade) ·
[Telas do Protótipo](#-4-telas-do-protótipo-desktop--mobile) ·
[Handoff](#-5-próximos-passos-handoff)

</div>

##  1. Design

O layout do **CHAVEIA** foi pensado para quem usa o celular na areia: incidência direta de sol na tela, navegação com uma mão só e internet móvel instável. Por isso, o projeto segue a abordagem **Mobile-First** junto ao conceito de **Design Solar** (superfícies claras com alto contraste de texto, reduzindo o efeito de reflexo em telas externas).

| Critério | Aplicação no CHAVEIA | Motivo |
| :--- | :--- | :--- |
| **Design Solar (WCAG AAA)** | Fundo claro com cards brancos bem delimitados e tipografia escura de alto contraste. | Mantém a leitura legível sob sol forte sem precisar forçar o brilho ou dar zoom. |
| **Fricção Zero** | Geração de chave e pedido de vaga sem login obrigatório; chaves anônimas ficam salvas por 3 dias. | Evita que jogadores e organizadores casuais desistam em telas de cadastro. |
| **Separação de Fluxos** | Home focada no Mural de Vagas e roteamento; gerador isolado em uma tela própria. | Reduz distração e deixa claro onde criar um torneio e onde buscar jogo. |
| **Feedback Imediato** | Prévia ao vivo da chave durante a criação, indicador *Sincronizado* e status de jogo (*Agora / A seguir*). | Dá segurança ao organizador e evita erro na montagem dos confrontos. |
| **Ergonomia Mobile** | Barra inferior fixa (*Bottom Navigation*) e botões largos em toda a tela. | Facilita o uso com o polegar e reduz toques acidentais à beira da quadra. |

---

##  2. Identidade Visual 

### Marca e Sistema Visual
A identidade do **CHAVEIA** inclui logotipo construído em grid geométrico (com referência à rede de praia na tipografia) e **Manual de Identidade Visual** contendo tipografia, paleta oficial, versões monocromáticas, margem de segurança e restrições de aplicação.

| Elemento | Padrão Adotado | Uso na Interface |
| :--- | :--- | :--- |
| **Superfícies** | Gradiente suave (céu/areia) ao fundo e cards brancos com borda sutil. | Mantém a identidade praiana sem prejudicar o contraste do conteúdo. |
| **Ação Principal** | Laranja institucional em botões primários e abas ativas. | Destaca ações centrais (*Criar Chave*, *Abrir Tabela*, fase selecionada). |
| **Contato Externo** | Verde usado apenas em botões ligados ao WhatsApp (`wa.me`). | Associa a cor diretamente ao redirecionamento para conversa externa. |
| **Badges e Status** | Etiquetas para *Publicado*, *Privado*, *Sincronizado*, *Modo Espectador* e horários. | Comunica permissão de edição e situação da partida de forma rápida. |
| **Tipografia** | Fonte display nos títulos principais e sans-serif limpa nos formulários e cards. | Combina visual esportivo com leitura rápida em telas pequenas. |

### Ferramentas e Linha do Tempo
O protótipo foi desenvolvido em duas frentes complementares, mantendo todas as decisões de fluxo, usabilidade e validação sob responsabilidade autoral:

1. **Figma (início em 28/10/2026):** Base principal do trabalho. Foram criados no Figma a identidade visual, a arquitetura de informação, os wireframes, os fluxos de navegação e a maior parte das telas de alta fidelidade.
2. **Google Stitch (estudo e uso a partir de 15/11/2026):** Ferramenta de apoio incorporada na reta final para acelerar o refinamento visual e fechar a adaptação responsiva entre os viewports desktop e mobile. Todo o resultado gerado foi revisado, ajustado e validado manualmente conforme as regras de negócio do projeto.

---

## 3. Arquitetura de Navegação

### 3.1 Fluxograma de Navegação

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/1d3eed8c-63e3-4aee-8ffe-bb64b4fd8062" />

### 3.2 Adaptação Desktop vs. Mobile

A versão mobile reorganiza os componentes mais densos para evitar rolagem horizontal excessiva e manter os controles principais na zona de alcance do polegar:

| Componente | Desktop (`1440px`) | Mobile (`390px`) |
| :--- | :--- | :--- |
| **Navegação** | Barra superior (*Top Navbar*) com links horizontais, clima e botão *Entrar*. | Topo compacto (logo, clima e perfil) + *Bottom Navigation Bar* com 4 itens (*Vagas*, *Criar Chave*, *Minhas Chaves*, *Sobre*). |
| **Chave Eliminatória** | Árvore completa visível de uma vez (*Fase 1 → Semifinal → Final*). | Abas por fase (*Fase 1* \| *Semifinal* \| *Final*) focadas nos jogos da rodada ativa. |
| **Colunas Auxiliares** | Duas colunas (chave à esquerda; *Configuração*, *Próxima Partida* ou *Compartilhar* à direita). | Blocos empilhados na vertical, priorizando o confronto atual e o mapa da quadra no topo. |
| **Métricas e Listas** | 4 cards de KPI em linha e listagens em grade de 3 colunas. | KPIs em grade `2×2` e cards de jogos/torneios em coluna única com botão em largura total. |

---

## 4. Telas do Protótipo 

Os protótipos cobrem as 6 telas principais do MVP, separando a visão de quem cria e gerencia o torneio da visão de quem entra apenas para acompanhar os jogos ou pedir vaga.

### 4.1 Home e Mural Público de Vagas Abertas
Tela inicial sem exigência de cadastro. Traz a chamada principal (*"Monte sua chave em segundos — Gerou. Compartilhou. Jogou."*) com atalhos para *Criar Chave* e *Ver Vagas Abertas*. Logo abaixo, o mural permite filtrar partidas abertas por **modalidade** (Futevôlei, Vôlei, Beach Tennis, Tamboréu e Futebol) e por **canal da orla** (Canais 1 a 5). Cada card exibe horário, local, vagas restantes, link de rota (*Como chegar?*) e botão direto para o WhatsApp (*Solicitar Vaga*).

<table>
  <tr>
    <th width="58%">Desktop</th>
    <th width="42%">Mobile</th>
  </tr>
  <tr>
    <td align="center" valign="top">
      <img width="100%" alt="HOME" src="https://github.com/user-attachments/assets/84982a5e-8e08-4178-b7c0-88695f5fdfb5" />
    </td>
    <td align="center" valign="top">
      
<img width="100%" alt="MOBILE-HOME" src="https://github.com/user-attachments/assets/38900860-7dbd-484b-87b0-25699aa7519c" />


    </td>
  </tr>
</table>

---

### 4.2 Gerador de Chaves
Fluxo dividido em duas áreas: formulário de configuração à esquerda e **Prévia em Tempo Real** à direita. O usuário preenche nome do campeonato, esporte (incluindo Futebol de Areia), número de equipes e opções extras (Categoria, Formato, Cidade, Local/Canal e Data/Horário). A tela avisa visitantes sem login sobre a expiração em 3 dias e exige local e horário quando a opção de exibir no mural público é marcada.

<table>
  <tr>
    <th width="58%">Desktop</th>
    <th width="42%">Mobile</th>
  </tr>
  <tr>
    <td align="center" valign="top">
      
<img width="100%"
 alt="CRIAR-CHAVE" src="https://github.com/user-attachments/assets/4ceeee7b-62fd-4a35-a444-737cf12db1e9" />
    </td>
    <td align="center" valign="top">
      
<img height="35%" alt="MOBILE-CRIAR-CHAVES" src="https://github.com/user-attachments/assets/1557f3c7-dd97-4903-8511-c50d9740d66f" />

    </td>
  </tr>
</table>

---

### 4.3 Chaveamento — Modo Organizador
Área de gerenciamento da tabela criada (no protótipo: *Campeonato Concha*, Futevôlei, 8 equipes, Eliminatória Simples). Permite renomear duplas direto no card, clicar para avançar vencedores de fase, conferir o status de salvamento (*Sincronizado*), abrir a localização da quadra no mapa, ajustar configurações (nome, cidade, visibilidade, vagas e exclusão) e compartilhar o torneio por link curto, WhatsApp ou **QR Code**. No celular, as rodadas ficam organizadas em abas (*Fase 1*, *Semifinal*, *Final*).

<table>
  <tr>
    <th width="58%">Desktop</th>
    <th width="42%">Mobile</th>
  </tr>
  <tr>
    <td align="center" valign="top">
<img width="100%" height="973" alt="CHAVEAMENTO" src="https://github.com/user-attachments/assets/6cfafef8-bac3-414f-9d5f-d96b11f8958c" />

    </td>
    <td align="center" valign="top">
<img height="100%" height="706" alt="MOBILE-CHAVEAMENTO" src="https://github.com/user-attachments/assets/47d3b1ee-8bca-4026-a2e0-9fb12798d071" />

    </td>
  </tr>
</table>

---

### 4.4 Chave Compartilhada — Modo Espectador
Versão somente leitura aberta por atletas e público via link ou QR Code, sem precisar de conta. Remove os botões de edição, exibe o selo *Modo Espectador* e troca o painel de configurações pelos blocos **Próxima Partida** (com etiquetas *AGORA*, *A SEGUIR* e *AMANHÃ*) e **Resultados**, mantendo o mapa do local e as opções de compartilhamento.

<table>
  <tr>
    <th width="58%">Desktop</th>
    <th width="42%">Mobile</th>
  </tr>
  <tr>
    <td align="center" valign="top">
      
<img width="100%" alt="CHAVEAMENTO-LEITOR" src="https://github.com/user-attachments/assets/42edfa89-c586-4245-8d0f-316e8fb32994" />

    </td>
    <td align="center" valign="top">
    
<img height="100%" alt="MOBILE-CHAVEMENTO-LEITOR" src="https://github.com/user-attachments/assets/4d667bb1-2b62-4699-b279-f38a5ef0ade4" />

    </td>
  </tr>
</table>

---

### 4.5 Minhas Chaves Salvas
Painel da conta autenticada para gerenciar vários torneios. Exibe no topo 4 indicadores rápidos (*Chaves Ativas*, *No Mural*, *Vagas Abertas* e clima/vento em Santos) e lista as competições criadas com modalidade, data/hora, canal da orla, status (*Publicado* com total de vagas ou *Privado*), atalho para abrir a tabela e opção de exclusão.

<table>
  <tr>
    <th width="58%">Desktop</th>
    <th width="42%">Mobile</th>
  </tr>
  <tr>
    <td align="center" valign="top">
<img width="100%" alt="MINHAS-CHAVES" src="https://github.com/user-attachments/assets/9c3b067e-37b1-4941-9b54-1292d53b5ca7" />

    </td>
    <td align="center" valign="top">
 
<img height="100%"  alt="MOBILE-MINHAS-CHAVES" src="https://github.com/user-attachments/assets/d6db0bd6-c905-462c-a691-f97c9f44ab46" />

    </td>
  </tr>
</table>

---

### 4.6 Sobre Nós e Contato
Apresenta o contexto do **CHAVEIA** como TCC na **Fatec Rubens Lara**, resume os pilares do projeto (*Zero Fricção*, *Design Solar WCAG AAA*, *Feito para Santos*), explica o funcionamento em 3 passos e disponibiliza um formulário de contato para dúvidas, sugestões e parcerias, junto aos links de *Termos de Uso* e *Privacidade* no rodapé.

<table>
  <tr>
    <th width="58%">Desktop</th>
    <th width="42%">Mobile</th>
  </tr>
  <tr>
    <td align="center" valign="top">
<img width="100%"  alt="SOBRE-NOS" src="https://github.com/user-attachments/assets/dfc65c9d-49b9-4188-98ca-695e28e24580" />

    </td>
    <td align="center" valign="top">
<img height="100%"  alt="MOBILE-SOBRENOS" src="https://github.com/user-attachments/assets/01d383d5-3041-466d-b632-ca11083d042b" />

    </td>
  </tr>
</table>

---

## 5. Próximos Passos (Handoff)

Checklist da transição entre prototipação e desenvolvimento na stack do projeto (**React + Node.js + Supabase**):

- [x] Identidade visual e Manual de Marca finalizados.
- [x] Protótipo navegável Desktop finalizado (6 fluxos principais).
- [x] Protótipo navegável Mobile finalizado (*Bottom Navigation* e chaveamento por abas).
- [x] Regras de visualização mapeadas por perfil (Visitante anônimo 3 dias, Modo Espectador e Organizador logado).
- [ ] Componentizar as telas responsivas em React seguindo os tokens do Design Solar.