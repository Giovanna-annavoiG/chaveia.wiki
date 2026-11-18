[← Voltar para a Página Inicial](Home)

# Especificação de Requisitos de Software (ERS)

> Esta página reúne os **Requisitos Funcionais (RF)**, **Requisitos Não Funcionais (RNF)**, **Regras de Negócio (RN)**, premissas arquiteturais e pendências em aberto do **CHAVEIA**, servindo como contrato técnico para o desenvolvimento e a validação do MVP na orla de **Santos — SP**.

---

## Índice

1. [Visão Geral e Delimitação](#1-visão-geral-e-delimitação)
2. [Requisitos Funcionais (RF)](#2-requisitos-funcionais-rf)
3. [Requisitos Não Funcionais (RNF)](#3-requisitos-não-funcionais-rnf)
4. [Regras de Negócio (RN)](#4-regras-de-negócio-rn)
5. [Pendências em Aberto](#5-pendências-em-aberto)

---

## 1. Visão Geral e Delimitação

| Parâmetro | Especificação |
| :--- | :--- |
| **Projeto** | CHAVEIA — Aplicação Web Responsiva (PWA *Mobile-First*) |
| **Autora** | Giovanna De Campos Gomes Cardim |
| **Instituição / Curso** | Fatec Baixada Santista — Rubens Lara \| Tecnologia em Sistemas para Internet |
| **Stack Oficial** | **React** (Front-end) + **Node.js** (API REST e regras de negócio) + **Supabase** (PostgreSQL e Auth) |
| **Delimitação Geográfica** | Orla do município de **Santos — SP** (Canais da Orla, Postos e Parque Roberto Mário Santini — Quebra-Mar) |
| **Modalidades Abrangidas** | Futevôlei, Vôlei de Praia, Beach Tennis, Tamboréu e Futebol de Areia |
| **Recorte de Entrega** | Produto Mínimo Viável (MVP) |

---

## 2. Requisitos Funcionais (RF)

### Resumo Rápido

| ID | Requisito | Ator Principal | Prioridade |
| :---: | :--- | :--- | :---: |
| **RF01** | Criação rápida de chave eliminatória sem login obrigatório | Organizador (Anônimo ou Autenticado) | Alta (MVP) |
| **RF02** | Cálculo automático de chaveamento eliminatório e isentos (*byes*) | Sistema (Node.js) | Alta (MVP) |
| **RF03** | Configuração expandida por divulgação progressiva | Organizador | Alta (MVP) |
| **RF04** | Prévia em tempo real da árvore de confrontos | Organizador | Média |
| **RF05** | Gerenciamento interativo de chave, placares e configurações | Organizador | Alta (MVP) |
| **RF06** | Compartilhamento (Link, WhatsApp e QR Code) e consulta pública | Organizador / Atleta / Torcedor | Alta (MVP) |
| **RF07** | Consulta e filtragem do mural público de vagas em Santos | Atleta Avulso / Visitante | Alta (MVP) |
| **RF08** | Publicação de vagas no mural com consentimento explícito (LGPD) | Organizador Autenticado | Alta (MVP) |
| **RF09** | Redirecionamento WhatsApp (`wa.me`) e geolocalização (*Como chegar?*) | Atleta Avulso | Alta (MVP) |
| **RF10** | Autenticação opcional e painel *"Minhas Chaves Salvas"* | Organizador | Alta (MVP) |
| **RF11** | Rotina de exclusão automática de chaves anônimas expiradas | Sistema | Alta (MVP) |
| **RF12** | Exibição de indicador climático de Santos — SP | Visitante / Atleta / Organizador | Baixa (Plus) |

---

### Detalhamento e Critérios de Aceite

#### RF01 — Criação Rápida de Chave Eliminatória sem Autenticação Obrigatória
* **Descrição:** Permitir que o organizador crie uma tabela de torneio eliminatório simples diretamente pelo navegador, informando nome da competição, modalidade esportiva (Futevôlei, Vôlei de Praia, Beach Tennis, Tamboréu ou Futebol de Areia) e lista ou quantidade de equipes/duplas ($N \ge 2$), sem exigir cadastro ou login prévio.
* **Ator:** Organizador (Anônimo ou Autenticado).
* **Prioridade:** Alta (Essencial — MVP).
* **Critérios de Aceite:**
  1. O formulário bloqueia a geração e exibe validação objetiva sempre que o número de participantes for inferior a $N = 2$.
  2. O fluxo conclui a geração sem redirecionamento para tela de login.
  3. Quando criada sem autenticação, a chave é salva temporariamente com aviso visível de exclusão automática após $X$ dias (prazo exato a definir).

#### RF02 — Cálculo Automático de Chaveamento Eliminatório e Isentos (*Byes*)
* **Descrição:** Calcular automaticamente no back-end (**Node.js**) a estrutura da chave de eliminação simples para $N \ge 2$ participantes, determinando o número de rodadas ($R = \lceil \log_2 N \rceil$), o tamanho da chave completa ($P = 2^R$), a quantidade de equipes isentas na 1ª rodada ($B = P - N$) e o total de partidas ($N - 1$), avançando automaticamente os *byes* para a 2ª rodada.
* **Ator:** Sistema (acionado pelo Organizador).
* **Prioridade:** Alta (Essencial — MVP).
* **Critérios de Aceite:**
  1. Para $N$ potência de 2 (ex.: $N = 8$), gera exatamente $R = 3$ rodadas, $P = 8$ posições, $B = 0$ isentos e $7$ partidas totais.
  2. Para $N$ não potência de 2 (ex.: $N = 6$, $N = 10$ e $N = 13$), gera exatamente $B = 2$, $B = 6$ e $B = 3$ isentos na 1ª rodada, garantindo que exatamente $P / 2$ equipes avancem à 2ª rodada.
  3. O total de partidas disputadas até a definição do campeão é rigorosamente igual a $N - 1$.

#### RF03 — Configuração Expandida de Torneio por Divulgação Progressiva
* **Descrição:** Disponibilizar, sob o controle expansível *"Mais opções (opcional)"*, parâmetros avançados da competição: categoria de areia (Mista, A, B e C), formato eliminatório e visibilidade no mural público de vagas de Santos.
* **Ator:** Organizador.
* **Prioridade:** Alta (Essencial — MVP).
* **Critérios de Aceite:**
  1. A seção de configurações avançadas inicia recolhida por padrão ao abrir o gerador.
  2. Ao acionar *"Mais opções (opcional)"*, os controles são exibidos imediatamente na interface React, sem recarregamento de página.

#### RF04 — Prévia em Tempo Real da Árvore de Confrontos
* **Descrição:** Renderizar dinamicamente na interface React um painel de prévia visual da árvore de confrontos durante o preenchimento do formulário de criação, refletindo alterações de quantidade ou nomes de equipes em tempo real.
* **Ator:** Organizador.
* **Prioridade:** Média.
* **Critérios de Aceite:**
  1. Toda alteração no contador ou na lista de equipes recalcula e redesenha a árvore na tela sem submissão do formulário ou recarregamento.
  2. A prévia diferencia visualmente os confrontos regulares e as posições de isenção (*byes*).

#### RF05 — Gerenciamento Interativo de Chave, Placares e Configurações
* **Descrição:** Prover um painel de gestão da competição contendo a árvore eliminatória interativa (Fase 1, Semifinal e Final) para edição de equipes, registro de placares e avanço automático de vencedores via API REST (**Node.js**), além de painel lateral para editar ponto/canal em Santos, vagas e visibilidade.
* **Ator:** Organizador.
* **Prioridade:** Alta (Essencial — MVP).
* **Critérios de Aceite:**
  1. Ao registrar placar ou vencedor, a API persiste o resultado no **Supabase (PostgreSQL)** e promove automaticamente o vencedor para a fase seguinte sem recarregar a página.
  2. Alterações no painel lateral são salvas de forma assíncrona e refletidas imediatamente no cabeçalho do torneio e, se publicado, no mural público.

#### RF06 — Compartilhamento de Chave (Link Direto, WhatsApp e QR Code) e Consulta Pública
* **Descrição:** Gerar um link único compartilhável, atalho de envio pelo WhatsApp e QR Code para cada chave criada (autenticada ou temporária), permitindo consulta pública em modo somente leitura sem login.
* **Ator:** Organizador (compartilhamento); Atleta Avulso e Torcedor (consulta).
* **Prioridade:** Alta (Essencial — MVP).
* **Critérios de Aceite:**
  1. O acesso ao link único ou leitura do QR Code em sessão anônima exibe a chave atualizada sem parede de login.
  2. Usuários sem permissão de organizador visualizam a chave em modo estritamente de leitura, com bloqueio de edição no front-end e na API.
  3. Links de chaves anônimas já expiradas e removidas após $X$ dias exibem mensagem clara informando a expiração.

#### RF07 — Consulta e Filtragem do Mural Público de Vagas em Santos
* **Descrição:** Apresentar na página inicial um mural público de partidas e torneios com vagas abertas na orla de Santos (SP), exibindo selos de status, modalidade, horário e ponto de referência, com filtros combináveis por modalidade esportiva e canal/posto da orla de Santos, sem login.
* **Ator:** Atleta Avulso / Visitante.
* **Prioridade:** Alta (Essencial — MVP).
* **Critérios de Aceite:**
  1. Filtros individuais ou combinados (modalidade + canal/posto em Santos) atualizam os cards de forma assíncrona via API Node.js.
  2. Na ausência de vagas compatíveis, exibe estado vazio informativo com botão para limpar os filtros.
  3. Cada card apresenta contagem consistente de vagas abertas e tempo decorrido desde a publicação.

#### RF08 — Publicação de Vagas no Mural com Consentimento Explícito (LGPD)
* **Descrição:** Permitir que organizadores autenticados publiquem campeonatos ou vagas de desfalque no mural público de Santos, condicionando a exibição do número de WhatsApp à marcação obrigatória da opção de consentimento (*"Mostrar contato no mural público"*).
* **Ator:** Organizador Autenticado.
* **Prioridade:** Alta (Essencial — MVP).
* **Critérios de Aceite:**
  1. O envio do formulário é bloqueado no front-end e na API Node.js se o consentimento explícito não estiver marcado.
  2. A publicação persiste no Supabase (PostgreSQL) o indicador booleano de consentimento e o `timestamp` exato da autorização.

#### RF09 — Redirecionamento para WhatsApp (*Solicitar Vaga*) e Geolocalização (*Como Chegar?*)
* **Descrição:** Disponibilizar em cada card de vaga aberta o botão *"Solicitar Vaga"* — que redireciona ao WhatsApp do organizador via `https://wa.me/<numero>?text=<mensagem>` com texto pré-preenchido — e o atalho *"Como chegar?"* direcionando ao ponto/canal da orla de Santos cadastrado.
* **Ator:** Atleta Avulso.
* **Prioridade:** Alta (Essencial — MVP).
* **Critérios de Aceite:**
  1. Acionar *"Solicitar Vaga"* abre `https://wa.me/` com código de país, DDD e número válidos, mais mensagem codificada em URL identificando modalidade, local em Santos e interesse na vaga.
  2. Acionar *"Como chegar?"* abre o serviço de mapas com as coordenadas ou referência do ponto da orla de Santos vinculado à partida.

#### RF10 — Autenticação Opcional de Organizadores e Painel *"Minhas Chaves Salvas"*
* **Descrição:** Oferecer autenticação opcional via **Supabase Auth**, liberando a área logada *"Minhas Chaves Salvas"* com listagem permanente das competições criadas pelo organizador (status, vagas, horário e ações de abrir ou excluir).
* **Ator:** Organizador.
* **Prioridade:** Alta (Essencial — MVP).
* **Critérios de Aceite:**
  1. Após login válido, lista apenas as chaves pertencentes ao organizador autenticado, sem aplicação da exclusão automática de $X$ dias.
  2. A exclusão solicita confirmação explícita, remove o registro do Supabase e retira imediatamente a vaga do mural público, caso publicada.

#### RF11 — Rotina de Exclusão Automática de Chaves Anônimas Expiradas
* **Descrição:** Executar rotina automatizada no back-end (**Node.js**) ou no banco (**Supabase/PostgreSQL**) para apagar definitivamente chaves criadas sem autenticação cujo tempo decorrido ultrapasse $X$ dias (prazo a definir).
* **Ator:** Sistema.
* **Prioridade:** Alta (Essencial — MVP).
* **Critérios de Aceite:**
  1. Toda chave anônima recebe na criação o campo `expires_at` igual à data de criação somada a $X$ dias.
  2. Após atingir `expires_at`, a chave e suas partidas vinculadas são removidas automaticamente da base e deixam de ser servidas pela API (status HTTP `404` ou `410`).
  3. Chaves pertencentes a organizadores autenticados nunca são atingidas pela rotina de limpeza.

#### RF12 — Exibição de Indicador Climático de Santos — SP *(Complementar)*
* **Descrição:** Exibir na página inicial um indicador climático resumido com temperatura atual e rótulo *"Santos — SP"*.
* **Ator:** Visitante / Atleta Avulso / Organizador.
* **Prioridade:** Baixa (Complementar — condicionado ao cronograma).
* **Critérios de Aceite:**
  1. Em caso de resposta bem-sucedida da API meteorológica, exibe a temperatura em graus Celsius identificada como *"Santos — SP"*.
  2. Em caso de erro, cota excedida ou *timeout*, falha silenciosamente sem bloquear o carregamento do mural ou do gerador.

---

## 3. Requisitos Não Funcionais (RNF)

| ID | Categoria | Descrição do Requisito | Métrica Mensurável e Critério de Verificação |
| :---: | :--- | :--- | :--- |
| **RNF01** | Desempenho | Pacote inicial leve em React e totalmente isento de scripts de anúncios ou rastreadores de terceiros. | Tamanho do Initial Payload transferidos e requisições HTTP, auditados via Chrome DevTools. |
| **RNF02** | Desempenho | Carregamento inicial e chamadas assíncronas à API REST em Node.js com baixa latência em redes móveis 4G da orla de Santos. | Tempo de carregamento inicial pequeno sob simulação de rede 4G; tempo de resposta das requisições de filtragem do mural e atualização de placares |
| **RNF03** | Desempenho | Cálculo do algoritmo de chaveamento em Node.js e renderização da prévia no React sem travamento da interface móvel. | Tempo de resposta da geração da chave |
| **RNF04** | Segurança (LGPD) | 100% das vagas publicadas vinculadas a registro persistido de consentimento explícito com timestamp no Supabase; coleta de 0 dados pessoais sensíveis ou desnecessários (como CPF, RG ou endereço residencial) |
| **RNF05** | Segurança (LGPD) | Descarte determinístico de chaves anônimas temporárias, revogação rápida de contatos públicos e transparência de privacidade. | Exclusão automática de 100% das chaves anônimas após exatamente X dias (prazo a definir); remoção do telefone do mural público em até 5 segundos após despublicação ou exclusão pelo organizador; link funcional para Política de Privacidade/LGPD no rodapé de 100% das páginas. |
| **RNF06** | Segurança | Criptografia em trânsito e proteção contra modificações não autorizadas e vulnerabilidades web comuns entre React, Node.js e Supabase. | 100% do tráfego sob HTTPS (TLS 1.2 ou superior) |
| **RNF07** | Disponibilidade | Operação contínua em nuvem e resiliência básica em arquitetura PWA frente à instabilidade de sinal na praia. | cache via Service Worker assegurando leitura offline de 100% dos confrontos da última chave carregada no dispositivo.|
| **RNF08** | Usabilidade | Padrão **Design Solar** com polaridade positiva (texto escuro sobre fundo claro) e alto contraste sob luz solar direta (WCAG 2.2). | Razão de contraste mínima de 4,5:1 para textos normais e 3,0:1 para textos grandes e elementos gráficos (WCAG 2.2 Nível AA), incluindo verificação de rótulos amarelos ou laranjas sobre fundo claro; pontuação mínima de 90/100 em Acessibilidade |
| **RNF09** | Usabilidade | Controles interativos *Mobile-First* orientados pela Lei de Fitts para mitigar erros de toque com mãos suadas ou com areia (WCAG 2.2). | 100% dos botões primários e controles de placar com área mínima de toque de 44 × 44 px CSS (WCAG 2.2 critério 2.5.5 — Nível AAA) e 0 elementos interativos abaixo de 24 × 24 px CSS (WCAG 2.2 critério 2.5.8 — Nível AA); 0 px de rolagem horizontal indesejada em viewports entre 360 px e 1440 px. |
| **RNF10** | Usabilidade | Fluxo de baixo atrito operável sem treinamento prévio, comprovado em validação empírica do TCC. | Taxa de conclusão de tarefa maior ou igual a 90% em testes de usabilidade com usuários-alvo para criação de chave e solicitação de vaga, e pontuação média maior ou igual a 75 pontos no questionário System Usability Scale (SUS).|

---

## 4. Regras de Negócio (RN)

* **RN01 — Acesso Fricção Zero:** Visitantes, atletas avulsos e torcedores não podem enfrentar parede de login para consultar o mural de vagas de Santos, filtrar partidas, visualizar chaves compartilhadas ou acionar o WhatsApp do organizador.
* **RN02 — Chaves Anônimas vs. Autenticadas:** Chaves criadas sem login possuem validade temporária e são excluídas automaticamente após $X$ dias (prazo a definir). A persistência permanente em *"Minhas Chaves Salvas"* e a publicação de vagas no mural público exigem autenticação via Supabase Auth.
* **RN03 — Invariante Matemática da Eliminação Simples:** Um torneio exige $N \ge 2$ participantes. O tamanho da chave assume sempre $P = 2^{\lceil \log_2 N \rceil}$, com todos os $B = P - N$ isentos alocados exclusivamente na 1ª rodada e total de $N - 1$ jogos até o campeão.
* **RN04 — Recorte Esportivo e Geográfico (Santos — SP):** O mural público contempla exclusivamente as cinco modalidades definidas (Futevôlei, Vôlei de Praia, Beach Tennis, Tamboréu e Futebol de Areia) e pontos da orla de Santos (Canais, Postos e Parque Roberto Mário Santini — Quebra-Mar).
* **RN05 — Comunicação Descentralizada (*Peer-to-Peer*):** O sistema não possui chat interno; toda comunicação sobre vagas ocorre diretamente no WhatsApp via `wa.me`.
* **RN06 — Condicionante Legal de Publicidade:** Nenhum número de WhatsApp pode ser exibido no mural público sem o registro prévio do consentimento explícito do organizador.
* **RN07 — Isenção de Anúncios:** A aplicação no MVP é totalmente livre de banners publicitários e scripts de monetização de terceiros.

---

## 5. Pendências em Aberto


### Pendências para Fechamento antes do Banco de Dados

**Definir o valor exato de $X$ dias** para exclusão automática das chaves anônimas (ex.: 3 dias como no protótipo ou 7 dias) e se haverá token/link secreto de edição para o criador anônimo.
**Fechar a lista oficial de pontos da orla de Santos** nos filtros do mural (Canais 1 a 5 vs. Canais 1 a 7 + Parque Roberto Mário Santini — Quebra-Mar).
 **Definir ciclo de vida e moderação das vagas no mural** (expiração automática após o horário da partida, encerramento manual ao preencher e prevenção contra cadastro abusivo de números de terceiros).
 **Confirmar limite máximo de equipes por chave** suportado no MVP (ex.: $N \le 32$ ou $N \le 64$).

---

[← Voltar para a Página Inicial](Home)