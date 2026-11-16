<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Fundamentação Teórica e Desk Research</h1>


<hr>
<p><a href="https://claude.ai/chat/Home">← Voltar para a Página Inicial</a></p></body></html><!--EndFragment-->
</body>
</html># Fundamentação Teórica e Desk Research

![[Etapa](https://img.shields.io/badge/Etapa-Descobrir-F5A623?style=for-the-badge)](https://img.shields.io/badge/Etapa-Descobrir-F5A623?style=for-the-badge)
![[Metodologia](https://img.shields.io/badge/Metodologia-Desk%20Research-1F6FEB?style=for-the-badge)](https://img.shields.io/badge/Metodologia-Desk%20Research-1F6FEB?style=for-the-badge)
![[Foco](https://img.shields.io/badge/Foco-IHC%20%7C%20Engenharia%20de%20Software%20%7C%20Sa%C3%BAde%20Coletiva-8250DF?style=for-the-badge)](https://img.shields.io/badge/Foco-IHC%20%7C%20Engenharia%20de%20Software%20%7C%20Sa%C3%BAde%20Coletiva-8250DF?style=for-the-badge)
![[Status](https://img.shields.io/badge/Status-Verificado%20em%2016%2F11%2F2026-2EA043?style=for-the-badge)](https://img.shields.io/badge/Status-Verificado%20em%2016%2F11%2F2026-2EA043?style=for-the-badge)

> Esta página reúne a pesquisa documental e o embasamento científico do CHAVEIA. Ela mostra de onde vem a demanda pelo projeto, qual problema ele resolve e em quais evidências cada decisão de interface e de arquitetura se apoia.

---

## Ficha da pesquisa

| Parâmetro | Detalhe |
| :--- | :--- |
| **Tema** | Baixo atrito na gestão de esportes de areia: diagnóstico da informalidade logística e proposição da aplicação web CHAVEIA |
| **Autora** | Giovanna De Campos Gomes Cardim |
| **Instituição** | Fatec Baixada Santista - Rubens Lara |
| **Curso** | Sistemas para Internet |
| **Tipo de pesquisa** | Exploratória, bibliográfica e documental (*desk research*) |
| **Áreas** | Engenharia de Software Web, Interação Humano-Computador (IHC) e saúde coletiva litorânea |
| **Última verificação das fontes** | 16/11/2026 |


---

## 1. Metodologia da pesquisa

O levantamento foi feito exclusivamente com **fontes secundárias**: relatórios oficiais, documentos de entidades esportivas, normas técnicas, artigos científicos e documentação de produtos. Não houve pesquisa de campo nem aplicação de questionários nesta etapa.

| Etapa | Descrição |
| :--- | :--- |
| **1. Delimitação** | Esportes de areia amadores e casuais em espaços públicos de Santos |
| **2. Levantamento** | Dados do esporte (CBT, ITF), da prefeitura de Santos, da saúde pública (Ministério da Saúde) e de usabilidade (NN/g, W3C) |
| **3. Triagem** | Cada dado numérico foi rastreado até a fonte de origem. Números sem origem verificável foram **excluídos** |
| **4. Síntese** | Os achados foram convertidos em decisões de projeto (seção 7) |


---

## 2. Contexto sociocultural: os esportes de areia

### 2.1 Expansão da prática no Brasil

Beach tennis, futevôlei, vôlei de praia, futebol de areia e tamboréu se firmaram como práticas de lazer ativo e convivência nas cidades litorâneas brasileiras. O beach tennis é a modalidade com dados quantitativos mais acessíveis.

| Indicador | Valor | Fonte e observação |
| :--- | :---: | :--- |
| Praticantes de beach tennis em 2021 | ~400 mil | Estimativa da CBT, divulgada pela imprensa |
| Praticantes após o salto | ~1,1 milhão (alta de 175%) | Estimativa da CBT. As reportagens divergem quanto ao ano (2022 ou 2023) e ao prazo (um ou dois anos). **Escrever "entre 2021 e 2023"** |
| Praticantes em 2024 | ~1,2 milhão | Documento institucional da CBT |
| Estimativa mais recente | mais de 1,5 milhão | Reportagens de junho de 2026 citam a CBT. **Confirmar no site da CBT antes de usar** |
| Parcela dos praticantes mundiais no Brasil | ~60% | Reportagem da FPT com base em BBC News Brasil e CBN |
| Peso do Brasil no circuito internacional | ~65% | **Fontes divergem:** a Máquina do Esporte (2023) fala em 65% da *premiação* paga em torneios no Brasil. A FPT fala em mais de 65% dos *torneios* oficiais da ITF. Citar só depois de conferir na ITF ou na CBT |


> Os números da CBT são **estimativas** da entidade e não censo.

### 2.2 A orla de Santos como infraestrutura esportiva

| Elemento | Dado | Fonte |
| :--- | :--- | :--- |
| **Jardim da orla** | Maior jardim frontal de praia do mundo, reconhecido pelo Guinness World Records, com 5.335 m de comprimento por 50 m de largura | Prefeitura e Turismo Santos |
| **Quebra-Mar** | Parque Roberto Mário Santini, com 42.766 m² avançando 400 m mar adentro | Prefeitura de Santos |
| **Plano Municipal do Esporte** | Plano 2026-2035 aprovado pela Lei nº 4.719, com sessão da Câmara em 09/12/2025 | Legislação Municipal de Santos |
| **Tamboréu** | Declarado patrimônio cultural imaterial de Santos pela Lei nº 4.489, de 23/05/2024 | Legislação Municipal de Santos |

[!NOTE]
A lei é a Lei nº 4.719, sancionada em 20/01/2026 (a Câmara aprovou em 09/12/2025). O plano vale por 10 anos (2026-2035)

A Lei nº 4.719, de 20/01/2026, instituiu o Plano Municipal do Esporte de Santos (PMES) para o decênio 2026-2035. O plano organiza a política esportiva do município em dez diretrizes, com metas, indicadores e ações.
 
Os trechos abaixo ajudam a situar o CHAVEIA no ambiente de política pública em que ele atua:
 
| Trecho | O que o plano estabelece |
| :--- | :--- |
| **Art. 2º, II** | O esporte é tratado como direito social |
| **Art. 3º, VII** | Um dos objetivos é combater o sedentarismo com o estímulo a comunidades e ambientes ativos |
| **Art. 3º, VIII** | Outro objetivo é otimizar o uso da infraestrutura esportiva existente no município |
| **Diretriz 2: desporto de participação** | Define o esporte praticado livremente, sem regras oficiais ou com regras construídas pelos próprios participantes, com a finalidade de promover saúde e integração social |
| **Diretriz 7: infraestrutura** | Inclui a praia entre os equipamentos esportivos do município e prevê mapear os espaços de prática (Ação 7.5) e regulamentar o uso dos espaços públicos para a prática esportiva (Ação 7.6) |
| **Art. 7º** | O acompanhamento das metas deve usar dados oficiais, locais, regionais e nacionais |
 
> [!IMPORTANT]
> **Este conteúdo é contexto, e não justificativa.** 

### 2.3 Regras para a faixa de areia

A regulamentação municipal organiza o uso esportivo da praia por **modalidade, época do ano, horário e distância dos canais**. A Prefeitura de Santos divulgou o resumo abaixo em dezembro de 2015, com atualização em setembro de 2020.

| Modalidade | Regra divulgada |
| :--- | :--- |
| **Vôlei, futevôlei, basquete e beach tennis** | Janeiro a dezembro, todos os dias, em toda a extensão da praia. O resumo menciona "entidades autorizadas". Nenhuma quadra a menos de 5 m do calçadão |
| **Futebol** | Dezembro a fevereiro: até 9h, a até 150 m de cada lado dos canais, e após as 18h em toda a extensão |
| **Tamboréu e minitênis** | Dezembro a fevereiro: até 11h e após as 16h, em toda a extensão da praia. Após as 16h, as quadras não podem atrapalhar os campos de futebol |
| **Frescobol** | Dezembro a março e julho: até 9h, a até 100 m de cada lado dos canais, e após as 17h em toda a extensão |

> [!WARNING]
> **Esta tabela é um resumo de notícia oficial, não o texto da lei.**

**O que a página pode afirmar com segurança:** a prática esportiva na praia de Santos é regulamentada por modalidade, horário e canal, e o frequentador se localiza pelos canais. Isso sustenta os filtros de vagas por canal da orla e por modalidade.

### 2.4 Outras modalidades: o que a literatura permite dizer

Para futevôlei, vôlei de praia e tamboréu não foram encontrados números confiáveis de praticantes amadores. O que há de utilizável é qualitativo:

| Modalidade | O que se pode afirmar | Qualidade da evidência |
| :--- | :--- | :--- |
| **Futevôlei** | Surgiu nas areias do Rio de Janeiro na década de 1960, tem confederação própria (CBFv), sediada em Goiânia, e é tema de estudos acadêmicos no Brasil | Média. |
| **Futevôlei (números)** | Uma pesquisa do Ibope Repucom de 2022 aparece em reportagens com 50 milhões de interessados e alta de 250% nos praticantes | **Fraca.** Só em reportagem. |
| **Vôlei de praia** | No Brasil começou a ser praticado nos anos 1940 como lazer na orla e entrou no cenário competitivo em 1991 | Média. Artigo da *Revista da Educação Física/UEM* (2010). |
| **Tamboréu** | Reconhecido por lei como patrimônio imaterial de Santos em 2024. A origem santista, em 1937, vem da imprensa local | Lei: forte. Data de origem: média, a confirmar |

---

## 3. Saúde coletiva e espaços públicos

### 3.1 Conceitos

A literatura distingue dois conceitos que não devem ser confundidos:

| Conceito | Definição |
| :--- | :--- |
| **Inatividade física** | Não atingir a recomendação de atividade física da OMS |
| **Comportamento sedentário** | Tempo prolongado sentado ou reclinado, como em frente a telas |

### 3.2 Indicadores brasileiros

Os dados abaixo vêm do **Vigitel 2025**, divulgado pelo Ministério da Saúde em 28/01/2026, com série de 2006 a 2024. O inquérito é telefônico e cobre adultos das capitais e do Distrito Federal.

| Indicador | Valor | Fonte |
| :--- | :---: | :--- |
| Adultos com pelo menos 150 min semanais de atividade moderada no tempo livre | 42,3% em 2024 (30,3% em 2009) | Nota do Ministério da Saúde confirma os 42,3%. O valor de 2009 vem de reportagens da Agência Brasil e do CFF |
| Atividade física no deslocamento | 17% em 2009 para 11,3% em 2024 | Nota do Ministério da Saúde |
| Diabetes em adultos | 5,5% em 2006 para 12,9% em 2024 (alta de 135%) | Nota do Ministério da Saúde |
| Obesidade em adultos | alta de 118% entre 2006 e 2024 | Nota do Ministério da Saúde |
| Meta do plano nacional de enfrentamento das DCNT | elevar em 30% a atividade física no lazer até 2030, o que levaria a 47,7% | Reportagem sobre a divulgação. **Localizar o plano original** |

> [!IMPORTANT]
> A atividade física no tempo livre **aumentou** na série, enquanto a de deslocamento **caiu** e as doenças crônicas **cresceram**. Há um público em crescimento que pratica esporte no lazer, e o poder público tem meta de ampliar essa prática, o que reforça a relevância de ferramentas que reduzam barreiras de organização e acesso.

### 3.3 Espaços públicos e acesso

Pesquisas sobre a cidade de Santos, incluindo produção vinculada à UNIFESP, indicam que a oferta de espaços públicos gratuitos e adequados é uma estratégia relevante de promoção da saúde, pois reduz barreiras de acesso e de distância à prática ativa.

**Relação com o CHAVEIA:** o projeto não cria espaço esportivo. Ele reduz a barreira logística para usar o espaço que já existe.

---

## 4. Diagnóstico do problema

O ecossistema de esportes de areia apresenta um paradoxo de maturidade digital. Torneios federados, clubes e arenas comerciais já usam sistemas de agendamento, ranking e cobrança. A prática comunitária e recreativa nas praias públicas continua analógica e com comunicação fragmentada.

| Dimensão | Manifestação na orla | Impacto |
| :--- | :--- | :--- |
| **Vulnerabilidade do meio físico** | Pranchetas, rascunhos e tabelas manuais expostos a vento, umidade e maresia | Rasuras, perda de placares, erros ao distribuir equipes isentas (*byes*) em chaves ímpares e consulta limitada à mesa do organizador |
| **Dispersão comunicacional** | Busca de substitutos em grupos genéricos de WhatsApp | Mensagens soterradas, falta de contexto de local e perda de oportunidade de completar a partida |
| **Barreira de entrada recreativa** | Aplicativos pesados, cadastro prévio ou vínculo com arenas pagas | Desestímulo ao praticante avulso que está na praia e quer jogar |

> [!NOTE]
> A existência de grupos de "Banco de Reservas" em plataformas esportivas como o Appito é uma evidência indireta de que a busca por jogadores substitutos é uma necessidade real do público.

---

## 5. Fundamentação em IHC

### 5.1 Baixo atrito: o que a pesquisa em usabilidade sustenta

A ideia de "fricção zero" do projeto **não** se baseia na regra dos "3 cliques". O Nielsen Norman Group descreve essa regra como mito sem base empírica: o que pesa na satisfação é a clareza da informação e o esforço cognitivo, não a contagem de cliques.

| Princípio | O que a pesquisa mostra | Como aparece no CHAVEIA |
| :--- | :--- | :--- |
| **Evitar paredes de login** | Exigir conta antes de entregar valor é uma das maiores causas de frustração e abandono (NN/g) | Atleta e torcedor veem mural e chaves sem conta. O organizador cria e compartilha uma chave sem login, que fica salva no dispositivo com aviso de expiração em x dias. O login é opcional e serve para guardar as chaves e publicar o campeonato no mural |
| **Divulgação progressiva** | Manter a tela inicial enxuta e revelar opções avançadas só sob demanda (NN/g) | No gerador, categoria, formato eliminatório e dados do mural ficam sob o botão "Mais opções (opcional)" |
| **Visibilidade do status do sistema** | Uma das 10 heurísticas de Nielsen: o sistema informa o que acontece | Prévia da chave em tempo real durante o preenchimento e selos de status nos cards de vagas |

### 5.2 Design Solar

"Design Solar" é o nome do padrão visual do projeto para uso de smartphone sob luz solar direta. Ele combina três bases.

**a) Tamanho dos alvos de toque (WCAG 2.2)**

| Critério | Nível | Exigência |
| :--- | :---: | :--- |
| **2.5.8 Target Size (Minimum)** | AA | Alvos interativos com pelo menos 24 × 24 pixels CSS, ou espaçamento equivalente |
| **2.5.5 Target Size (Enhanced)** | AAA | Alvos com pelo menos 44 × 44 pixels CSS |

O princípio por trás é a **Lei de Fitts**: alvos maiores reduzem o erro de toque e o tempo para acertá-los. Isso importa quando as mãos estão suadas ou com areia.

**b) Polaridade positiva**

A polaridade positiva é o uso de texto escuro sobre fundo claro. A evidência vem de uma linha de pesquisa do grupo de Cosima Piepenbrock, Susanne Mayr e Axel Buchner, da Universidade de Düsseldorf:

| Estudo | O que mostra |
| :--- | :--- |
| **Piepenbrock, Mayr, Mund e Buchner (2013)**. *Ergonomics*, v. 56, n. 7, p. 1116-1124 | Testes de acuidade visual e de revisão de texto mostraram vantagem da polaridade positiva em adultos jovens e idosos. Os autores recomendam a polaridade positiva para todas as idades |
| **Piepenbrock, Mayr e Buchner (2014)**. *Human Factors*, v. 56, n. 5, p. 942-951 | A vantagem é maior com caracteres pequenos |
| **Piepenbrock, Mayr e Buchner (2014)**. *Ergonomics*, v. 57, p. 1670-1677 | Pupila menor e melhor desempenho de leitura com polaridade positiva, o que sustenta a hipótese de que o brilho maior da tela explica a vantagem |

O trabalho que mais se aproxima do uso ao ar livre é o de **Dobres, Chahine e Reimer (2017)**, *Applied Ergonomics*, v. 60, p. 68-73, que testou polaridade, tamanho de letra e iluminação ambiente (quase escura e semelhante à luz do dia). 

**c) Contraste de cores**

Rótulos e textos secundários em amarelo ou laranja claro sobre fundo claro precisam de verificação de contraste conforme a WCAG antes de ir para o código.

### 5.3 Diretrizes de acessibilidade para mobile

A WCAG 2.2 é a versão recomendada pelo W3C e é retrocompatível com a 2.0 e a 2.1. O W3C também publica um guia de aplicação das WCAG a aplicações móveis, que serve de referência para o projeto.

---

## 6. Fundamentação em Engenharia de Software

### 6.1 Arquitetura adotada

| Camada | Tecnologia | Papel |
| :--- | :--- | :--- |
| **Interface** | React + Vite, em JavaScript | Telas prototipadas no Figma, filtros do mural, prévia da chave e compartilhamento por link e QR Code |
| **Lógica de chaveamento** | JavaScript, dentro do aplicativo | Cálculo da chave eliminatória e dos isentos, sem depender de servidor |
| **Persistência e autenticação** | Supabase (PostgreSQL) | Campeonatos, partidas, vagas do mural e contas de organizadores |
| **Contato entre jogadores** | Link `wa.me` | Redireciona ao WhatsApp do organizador, sem servidor de chat próprio |

A decisão pela stack está registrada no ADR 0001 do repositório (`docs/adr/0001-stack-choice.md`).

### 6.2 Algoritmo de chaveamento eliminatório

Para $N$ equipes (ou duplas) inscritas em eliminação simples, com $N \geq 2$:

| Grandeza | Fórmula |
| :--- | :--- |
| Número de rodadas | $R = \lceil \log_2 N \rceil$ |
| Tamanho da chave completa | $P = 2^{R}$ |
| Equipes isentas (*byes*) na 1ª rodada | $B = P - N$ |
| Total de jogos até o campeão | $N - 1$ |

Quando $N$ é potência de dois, $B = 0$. Caso contrário, os $B$ isentos avançam direto e as demais equipes disputam a primeira rodada, de modo que exatamente $P/2$ equipes chegam à segunda.

**Exemplos de conferência:**

| Equipes ($N$) | Rodadas ($R$) | Chave ($P$) | Isentos ($B$) | Jogos na 1ª rodada | Jogos totais |
| :---: | :---: | :---: | :---: | :---: | :---: |
| 6 | 3 | 8 | 2 | 2 | 5 |
| 8 | 3 | 8 | 0 | 4 | 7 |
| 10 | 4 | 16 | 6 | 2 | 9 |
| 13 | 4 | 16 | 3 | 5 | 12 |

> [!NOTE]
> Esse cálculo resolve o erro humano mais citado no diagnóstico: a alocação manual de isentos em chaves com número ímpar de participantes. 

### 6.3 Protocolo `wa.me` e privacidade (LGPD)

O link `https://wa.me/<numero>?text=<mensagem>` abre uma conversa no WhatsApp do destinatário com uma mensagem pré-preenchida. Isso dispensa servidor de chat no escopo do TCC.

O custo é de privacidade: **o link expõe o número de telefone de quem publica a vaga**.

| Risco | Medida |
| :--- | :--- |
| Exposição do telefone no mural público | Ciência e consentimento explícitos no formulário de publicação ("Mostrar contato no mural público") |
| Dados pessoais em geral | Coletar o mínimo necessário e informar a finalidade ao usuário |

---

## 7. Do fundamento à decisão de projeto

| Problema (seção 4) | Evidência (seções 2, 3, 5 e 6) | Decisão no CHAVEIA |
| :--- | :--- | :--- |
| Tabelas em papel degradam na orla | Condições litorâneas e erros manuais com isentos | Chave digital com cálculo automático de isentos |
| Vagas se perdem nos grupos de WhatsApp | Grupos de "Banco de Reservas" em plataformas esportivas | Mural público de vagas com filtro por **canal da orla**, **região da Baixada** e **modalidade** |
| Prática organizada por canal e modalidade em Santos | Regras municipais por modalidade, horário e canal (seção 2.3) | Canal como filtro central. **Modalidade também é filtro do mural** (decisão de 16/11/2026) |
| Barreira de cadastro e de aplicativo | Pesquisa do NN/g sobre paredes de login | Acesso sem conta e criação temporária de chaves |
| Leitura difícil sob sol | WCAG 2.2, Lei de Fitts e polaridade positiva | Design Solar: fundo claro, texto escuro e alvos de toque grandes |
| Comunicação com o organizador | Uso consolidado do WhatsApp pelos atletas | Redirecionamento por `wa.me` |
| Exposição de dados pessoais | LGPD | Consentimento explícito na publicação da vaga |

---

## 8. Limitações da pesquisa

- **Sem pesquisa de campo.** A demanda é sustentada por dados secundários.
- **Estimativas, não censos.** Os números da CBT são estimativas da entidade, e as reportagens divergem quanto ao ano do salto de praticantes.
- **Regras da praia em resumo de notícia.** O texto da lei municipal ainda precisa bem lido.

---


---

## 11. Registro de verificação

Resultado da checagem feita em 16/11/2026:

| Pendência | Resultado | Ação restante |
| :--- | :--- | :--- |
| Lei municipal de Santos | Localizado apenas o **resumo da Prefeitura** (2015, atualizado em 2020). O número da lei não foi encontrado, e outra fonte traz regras diferentes | Obter a norma vigente na Legislação Municipal ou na Semes |
| Dados de futevôlei, vôlei de praia e tamboréu | Sem números confiáveis. Há apoio qualitativo e uma lei do tamboréu | Decidir se haverá questionário próprio |
| Filtro por modalidade | **Decidido:** o mural terá filtro por modalidade |  |
---

## 11. Referências

### Esporte e contexto regional

| Fonte | Link | Acesso |
| :--- | :--- | :---: |
| CBT, Beach Tennis | https://cbt-tenis.com.br/beachtennis/home | |
| FPT, "O beach venceu" | https://fpt.com.br/Noticias/Info/3827/o-beach-venceu-brasil-vira-potencia-do-beach-tennis | |
| Máquina do Esporte, crescimento do beach tennis | https://maquinadoesporte.com.br/beach-tennis/beach-tennis-atrai-elite-ao-pais-e-ve-aumento-de-175-no-numero-de-praticantes-em-um-ano/ | |
| Prefeitura de Santos, regras da prática esportiva na orla (2015, atualizada em 2020) | https://www.santos.sp.gov.br/node/21832 | 16/11/2026 |
| Prefeitura de Santos, Novo Quebra-Mar | https://www.santos.sp.gov.br/?q=noticia/novo-quebra-mar-em-santos-reune-esporte-cultura-e-atividades-para-toda-a-familia | |
| Prefeitura de Santos, Jogos de Praia 2026 | https://www.santos.sp.gov.br/?q=noticia/jogos-de-praia-de-santos-reunem-440-atletas-no-novo-quebra-mar-veja-os-resultados | |
| Turismo Santos, Jardim da Orla | https://www.turismosantos.com.br/pt-br/content/jardim-da-orla | |
| Santos, Lei nº 4.489/2024 (tamboréu, patrimônio imaterial) | https://egov.santos.sp.gov.br/legis/documents/10702/view | |
| Santos, Lei nº 4.719/2025 (Plano Municipal do Esporte 2026-2035) | https://egov.santos.sp.gov.br/legis/documents/11789/view | |
| Teixeira Alves et al., "Lesões em atletas de futevôlei", *Rev. Bras. Ciênc. Esporte*, 2015 | https://www.redalyc.org/pdf/4013/401339565013.pdf | |
| Vôlei de praia no Brasil, *Rev. Educação Física/UEM*, v. 21, n. 1, 2010 | https://periodicos.uem.br/ojs/index.php/RevEducFis/article/download/8126/5711 | |

### Saúde coletiva

| Fonte | Link | Acesso |
| :--- | :--- | :---: |
| Ministério da Saúde, nota sobre o Vigitel 2025 (via Agência Gov, 28/01/2026) | https://agenciagov.ebc.com.br/noticias/202601/diabetes-cresce-135-no-brasil-em-18-anos-hipertensao-e-obesidade-tambem-avancam-saude-lanca-viva-mais-brasil-com-r-340-mi-para-a-promocao-da-saude | 16/11/2026 |
| UNIFESP, atividades físicas ao ar livre em Santos | https://repositorio.unifesp.br/items/2d0e96d3-f278-4b3c-84c6-36c9f7df3600 | |
| Impactos das atividades físicas ao ar livre em Santos | https://www.researchgate.net/publication/388744034_Impactos_das_atividades_fisicas_ao_ar_livre_sobre_a_saude_e_bem-estar_em_SantosBrasil | |

### IHC e acessibilidade

| Fonte | Link | Acesso |
| :--- | :--- | :---: |
| NN/g, Login walls | https://www.nngroup.com/articles/login-walls/ | |
| NN/g, Web UX study guide | https://www.nngroup.com/articles/web-ux-study-guide/ | |
| W3C, WCAG 2.2 (tradução) | https://www.w3.org/Translations/WCAG22-pt-BR/ | |
| W3C, WCAG 2.2 para aplicações móveis | https://www.w3.org/TR/wcag2mobile-22/ | |
| W3C, Target Size (Minimum) | https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html | |
| Piepenbrock et al. (2013), *Ergonomics* 56(7):1116-1124, DOI 10.1080/00140139.2013.790485 | https://pubmed.ncbi.nlm.nih.gov/23654206/ | |
| Dobres, Chahine e Reimer (2017), *Applied Ergonomics* 60:68-73, DOI 10.1016/j.apergo.2016.11.001 | https://doi.org/10.1016/j.apergo.2016.11.001 | |

---

[[← Voltar para a Página Inicial](https://claude.ai/chat/Home)](Home)