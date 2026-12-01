# Pós Disciplina 12 - Carreira e Entrevistas para Engenheiros de IA Aplicada

## Introdução

Este repositório contém os materiais, conceitos e exercícios desenvolvidos durante a disciplina **Carreira e Entrevistas para Engenheiros de IA Aplicada**, abordando desde o posicionamento no LinkedIn e a construção de currículos compatíveis com automações até a condução de entrevistas de RH, avaliações técnicas e negociação salarial.

Cada módulo foi estruturado para demonstrar na prática como o processo seletivo funciona do ponto de vista de quem recruta, de quem avalia tecnicamente e de quem negocia propostas. O repositório explora desde o funcionamento interno do LinkedIn Recruiter, filtros de busca, configuração do Open to Work e estruturação de currículos com o método STAR e validação em ATS (ResumeGo), passando pelo script completo de screening de RH e negociação de ofertas, até os formatos da etapa técnica — live coding com método de seis passos, system design de IA com RAG, e decisões entre prompt, fine-tuning, workflows e agentes — finalizando com o processo seletivo tratado como venda (marketing pessoal, pipeline de aplicações, comunicação, follow-up, valor percebido e BATNA), utilizando JavaScript e TypeScript (Node.js 18+) e diagramas no Excalidraw como base para as atividades práticas do repositório oficial da disciplina.

## Módulos

### Módulo 01: LinkedIn

#### **Tema:** LinkedIn Recruiter, Ranqueamento, Construção de Perfil e Abordagem a Recrutadores

**Referências e Ferramentas:**
- **LinkedIn Recruiter (Talent Solutions)** - Ferramenta principal utilizada por recrutadores para buscas, filtros e gestão de pipelines
- **ZoomInfo** - Ferramenta externa utilizada por recrutadores para sourcing e obtenção de contatos alternativos
- **Sales Navigator** - Plataforma do LinkedIn vinculada ao acompanhamento do índice de relevância (SSI)
- **BairesDev e Turing** - Exemplos de empresas de outsourcing de tecnologia para acompanhamento e networking
- **Calendly** - Ferramenta opcional para facilitar o agendamento de entrevistas no perfil

**Conceitos abordados:**
- **LinkedIn como Ferramenta Principal:** É o canal central de recrutamento para vagas nacionais e internacionais, remotas ou presenciais; sites de aplicação são opções secundárias. Convites de conexão com nota na interface comum têm baixa taxa de leitura pelos recrutadores e limite diário sem assinatura Premium.
- **Funcionamento do LinkedIn Recruiter:** O recrutador parte de uma job description e refina a busca por filtros: títulos de cargo (agrupados automaticamente por similaridade), localização (evitando filtro por cidade em vagas remotas), skills (cadastradas nas experiências), keywords (em qualquer texto do perfil) e busca avançada.
- **Diferença entre Skills e Keywords:** *Keywords* localizam o termo em qualquer seção do perfil (headline, About, experiências), enquanto o filtro de *skills* exige que o termo esteja cadastrado na lista de competências vinculadas às experiências. Ambos devem ser preenchidos dentro do mesmo ecossistema tecnológico.
- **Funil e Urgência no Recrutamento (*Time kills all deals*):** Em uma vaga típica, o recrutador salva cerca de 1.000 perfis, metade responde e cerca de 100 avançam para screenings e entrevistas. Responder rapidamente às abordagens aumenta drasticamente as chances de contratação.
- **Configuração Estratégica do Open to Work:** Critério de relevância que nunca sai dos filtros do Recruiter. Deve ser ativado via *Jobs > Preferências > Open to Work* com visibilidade *Recruiters only* (sem selo verde), até 5 títulos pertinentes, localização incluindo Brasil ou América Latina, início imediato e tipos de contrato *Full-time* (CLT) e *Contract* (PJ). Para reativar visibilidade, pode-se excluir as preferências, aguardar 48 horas e configurar novamente (*Recently Open to Work*).
- **Conexões e Relevância Algorítmica:** Conexões de 1º e 2º grau com recrutadores e profissionais da área elevam o posicionamento nas buscas. Seguir empresas de outsourcing e recrutamento ativa o filtro *Interested in Your Company*.
- **Anatomia e Otimização do Perfil:**
  - **Headline:** Cartão de visita e fator de ranqueamento; deve unir palavras-chave coerentes e uma métrica de impacto.
  - **About:** Narrativa profissional com resumo de tecnologias por área, indústrias de atuação (ex: *healthcare*, *construction*, *real estate*, *oil and gas*), métricas estimadas e frases de impacto.
  - **Experiências:** Informar o tempo total de experiência; omitir o termo "júnior" dos títulos; concentrar detalhes, métricas e cerca de 15 skills na experiência atual e nas duas anteriores (devido à validade percebida das tecnologias), mantendo experiências antigas mais enxutas sem apagá-las. Projetos de transição para IA podem ser registrados com nome de empresa própria e vínculo *contract*.
  - **Seções e Configurações:** Indústria definida como *Software Development*, URL personalizada, visibilidade pública ativa, dados liberados para terceiros (ZoomInfo), idioma inglês como principal para vagas de fora, cerca de 70 a 80 skills coerentes (sem estourar o limite de 100), recomendações (preferencialmente em inglês), além das seções de Projetos, Idiomas e Certificações. Links devem ficar apenas nos campos próprios (evitando shadowban) e contatos alternativos (e-mail dedicado e telefone) devem estar visíveis.
- **Limpeza de Currículos no LinkedIn:** Apagar currículos antigos armazenados em *Jobs > Preferências > Qualificações > Resumes* e subir um novo arquivo em formato DOC alinhado ao perfil.
- **Busca de Recrutadores, Vagas e Abordagem Direta:** Buscar recrutadores por títulos como *Talent Acquisition Specialist*, *recruiter* e *IT recruiter* na indústria *Staffing and Recruiting*, filtrando Brasil para vagas nacionais e América Latina, Índia e Filipinas para vagas remotas internacionais (evitando focar inicialmente nos EUA). Buscar vagas com localização no Brasil ou América Latina para não ser bloqueado por filtros de país e extrair palavras-chave das job descriptions recentes. Abordagens devem ser curtas, diretas, ligadas a uma vaga específica (encontrada via aba Premium ou *Meet the Hiring Team*) e afirmando o *match*.

**Aplicação prática:**
Na disciplina, os conceitos são aplicados por meio da simulação real de buscas para *AI Engineer* no LinkedIn Recruiter, auditoria de perfis reais (analisando pontos positivos e falhas como progressão de júnior, troca recente de emprego e currículos antigos), reestruturação completa do perfil exemplo (Sami), limpeza de arquivos anexados e formulação de mensagens diretas de abordagem a recrutadores responsáveis por vagas abertas.

### Módulo 02: Currículo

#### **Tema:** Construção de Currículo, Método STAR, Automação (ATS), Engajamento e Resposta a Abordagens

**Referências e Ferramentas:**
- **ResumeGo (Resume Checker)** - Simulador gratuito de leitura de currículos por ATS
- **Claude / ChatGPT** - Ferramentas de IA para revisão textual, remoção de pronomes pessoais e apoio na criação de posts
- **Connect Genie** - Extensão do navegador para geração assistida de comentários no LinkedIn
- **Applicant Site BairesDev** - Portal de cadastro de candidatos utilizado como exemplo de banco de talentos direto

**Conceitos abordados:**
- **Formatação para Automações (ATS):** Na triagem inicial, 99% das leituras são feitas por automações antes da avaliação humana. O arquivo deve ser salvo em **DOC** (mais bem lido que PDF), sem designs elaborados (sem Canva), sem foto, sem marcadores gráficos exóticos e com tamanho de arquivo enxuto.
- **Estrutura Seção por Seção:**
  - **Cabeçalho:** Nome com um único sobrenome, título profissional desejado, cidade e país (sem endereço, CEP, idade ou documentos), telefone no formato `+55` sem parênteses, e-mail dedicado, URL personalizada do LinkedIn e GitHub.
  - **Resumo e Skills:** Resumo curto com título, tempo total de experiência e impacto principal; skills agrupadas por tema (ex: *AI and LLMs*, *Backend and Data*, *Cloud and Platform*), priorizando tecnologias atuais de IA sem excluir tecnologias legadas relevantes.
  - **Experiências e Método STAR:** Descrição estruturada em **Situation** (contexto breve), **Task** (responsabilidade específica), **Action** (passos individuais tomados, evitando falar apenas em "nós") e **Results** (desfecho com números e métricas de impacto). Experiências mais antigas são resumidas para comprovar o tempo total de carreira.
  - **Projetos, Formação e Idiomas:** Projetos pessoais complementam a narrativa (mas não substituem experiência profissional); formação enxuta sem excesso de cursos livres; idiomas classificados de A1 a C2 (usando *intermediate* quando estiver entre B1 e B2).
  - **Extensão:** Idealmente **2 a 3 páginas** para comportar palavras-chave necessárias às automações sem perda de objetividade.
- **Validação no ATS (ResumeGo):** Uso do *Resume Checker* para verificar conformidade com ATS, captura correta de contatos, datas, experiências e métricas. Ajustes incluem remover pronomes pessoais (*I*, *I am*), substituir números por extenso por dígitos numéricos e ignorar alertas irrelevantes para tecnologia (como *soft skills* genéricas, nível de vocabulário ou alerta de 3 páginas).
- **Engajamento Diário no LinkedIn:** Interagir diariamente no feed por meio de reações e comentários (com apoio de ferramentas como *Connect Genie*) e publicar posts que construam autoridade (em inglês para vagas internacionais), utilizando IA para estruturar o texto mas ajustando o tom para parecer humano, neutro, sem marcas óbvias de geração automática e aproveitando certificações concluídas.
- **Gestão de Abordagens, Pipeline do Recrutador e Vagas Fake:** Responder o mais rápido possível às abordagens (pois quem responde primeiro avança primeiro), compreendendo que a demora do recrutador decorre de disparos em massa e alto volume de respostas. Aceitar conversar mesmo em vagas com match parcial ou *vagas fake* (usadas para manter o banco ativo) insere o candidato na *pipeline* do recrutador para oportunidades futuras. Não exigir 100% dos requisitos da job description e cadastrar o currículo diretamente nos portais de empresas-alvo.

**Aplicação prática:**
Os conceitos são aplicados na construção e revisão do currículo do Sami, na submissão e análise de diagnóstico no *Resume Checker* do ResumeGo (atingindo score 88 e corrigindo pronomes e dígitos), na automação de comentários e publicações no LinkedIn com Connect Genie e Claude, e no fluxo prático de resposta a abordagens e cadastro no portal de candidatos da BairesDev.

### Módulo 03: Entrevista de RH

#### **Tema:** Preparação para Entrevistas, Script de Screening e Negociação da Oferta

**Referências e Ferramentas:**
- **Claude / ChatGPT** - Apoio na análise de job descriptions, simulação de perguntas técnicas de triagem e leitura crítica de contratos de oferta
- **Glassdoor** - Base de pesquisa de referências salariais para alinhamento de expectativas

**Conceitos abordados:**
- **Preparação Pré-Entrevista:** Pesquisar o site da empresa para identificar o modelo de contratação (**Outsourcing/Consultoria**, que retém margem sobre o valor pago pelo cliente mas pode oferecer realocação em pool, versus **Contratação Direta**, que tende a pagar mais) e a indústria de atuação. Analisar a job description com IA para identificar o ritmo operacional (ex: ambiente *fast-paced* de startup) e treinar perguntas.
- **O Recrutador como Aliado:** Durante o *screening*, o recrutador avalia fit, comunicação e idioma; após a aprovação nessa etapa, torna-se um aliado direto interessado na contratação e na comissão, podendo fornecer dicas estratégicas sobre o cliente.
- **Script de Screening — Perguntas Iniciais e Apresentação:**
  - *Where are you based?:* Critério eliminatório ligado à elegibilidade contratual e faixa salarial geográfica.
  - *Are you currently employed?:* Se empregado, apresentar motivo sólido para saída; se desempregado, demonstrar período curto de inatividade ou atuação em projetos.
  - *Tell me a little bit more about yourself:* Apresentação ensaiada de até **2 minutos** em quatro partes: (1) identidade profissional e tempo total de experiência (sem começar com *"Hi, my name is"* ou citar idade); (2) especificidades em IA; (3) stack ampliada de engenharia; (4) fechamento com feito de impacto.
  - *Uso de ferramentas de IA e perguntas técnicas:* Demonstrar uso de ferramentas como Claude Code e Cursor para produtividade. Recrutadores utilizam IA sobre job descriptions e currículos para formular perguntas técnicas e gerar *write-ups* a partir da transcrição da call.
- **Script de Screening — Projetos, Motivação, Concorrência e Logística:**
  - *Projeto de maior orgulho:* Estruturar com método STAR, focado na stack da vaga e com ênfase nos resultados.
  - *Liderança e Soft Skills:* Entender que liderança fora do Brasil funciona como bifurcação de carreira; destacar autonomia (não precisar de *much hand-holding*) e postura colaborativa (*collaborative* e *supportive*).
  - *Motivo da saída:* Explicar que os projetos atuais entraram em fase de manutenção e buscar novos desafios (em vagas de fora, mencionar ganho financeiro é aceito junto ao motivo técnico).
  - *Outros processos seletivos:* Informar participação em cerca de **dois processos** na etapa técnica (sem oferta fechada ainda), gerando senso de urgência e prioridade junto ao recrutador.
  - *Logística e Remuneração:* Conhecer fusos horários (EST, CST, Mountain Time, PST); declarar disponibilidade *full-time*; perguntar o budget da vaga e responder *gross* (bruto) em vagas internacionais; informar aviso prévio de **duas semanas** em vagas de fora (compatível com o período de *onboarding*); responder *não* a planos imediatos de férias na triagem.
- **Recebimento e Negociação da Oferta:** Uma oferta formal não é retirada por solicitar tempo de análise ou negociar melhorias antes da assinatura. Deve-se ler a oferta como um contrato (com apoio jurídico ou de IA), questionar cláusulas abusivas (como multas restritivas) e negociar benefícios e condições (como aumento de dias de férias) antes de assinar.

**Aplicação prática:**
A unidade aplica a análise do site de empresas (como a Factspan) para distinguir contratação direta de outsourcing, a extração de pistas culturais de job descriptions via IA, a montagem da apresentação pessoal de quatro blocos, a condução completa do script real de perguntas de screening e casos reais de negociação de cláusulas contratuais e dias de férias antes da assinatura da oferta.

### Módulo 04: Entrevista Técnica (Live Coding e System Design de IA)

#### **Projeto:** [Live Coding — Números Repetidos (`live-coding-duplicates`)](module-04)

**Tecnologias utilizadas:**
- **JavaScript / TypeScript** - Linguagem utilizada para resolução do problema algorítmico
- **Node.js 18+** - Ambiente de execução dos scripts e testes
- **CodeSandbox / CodePen / CodeSignal** - Plataformas comuns de avaliação ao vivo
- **TDD (Test-Driven Development)** - Escrita de casos de teste antes da implementação

**Conceitos abordados:**
- Método de seis passos para live coding: ler e perguntar → definir testes → explicar plano → implementar simples → validar *edge cases* → otimizar
- Comunicação contínua do raciocínio em voz alta durante a resolução
- Cobertura de *happy path* e *edge cases* (listas vazias, sem repetições, múltiplos elementos repetidos, valores negativos)
- Análise de complexidade computacional (Big O) e trade-offs entre tempo e espaço (`Set` vs. ordenação vs. loops aninhados)

**Aplicação prática:**
A partir do enunciado para encontrar números repetidos em uma lista, aplicam-se perguntas de esclarecimento antes de codar, escrevem-se testes de entrada/saída esperada, implementa-se a versão funcional direta utilizando estrutura de conjunto (`Set`) para rastreamento e validam-se cenários de borda.

**Comandos executados:**
```bash
cd module-04
npm install
npm test
node index.js
```
> **Entrada:** `lista de números inteiros (ex: [1, 2, 3, 2, 4, 1])` · **Gera:** `coleção de elementos duplicados e execução dos casos de teste`

**Arquitetura:**
```
Enunciado Vago (encontrar duplicados)
    ↓
1. Perguntas de Esclarecimento (tipos, limites, ordem de retorno)
    ↓
2. Casos de Teste (TDD: happy path + edge cases)
    ↓
3. Implementação Simples (varredura linear + Set de vistos/duplicados)
    ↓
4. Validação e Análise Big O (O(n) tempo / O(n) espaço)
```

#### **Projeto:** [Live Coding Estruturado — Jogo Set (`set-game`)](module-04-a)

**Tecnologias utilizadas:**
- **TypeScript** - Tipagem estática, enums/uniões de tipos e validação genérica
- **Node.js 18+** - Ambiente de execução e validação dos níveis do exercício
- **POO (Programação Orientada a Objetos)** - Modelagem de entidades de domínio (`Card`, `Deck`, `Board`)
- **Análise Algorítmica** - Redução de complexidade combinatória ($O(n^3) \rightarrow O(n^2)$)

**Conceitos abordados:**
- Resolução incremental dividida em níveis de complexidade (Nível 1 a Nível 4)
- Modelagem de carta (`Card`) com quatro atributos (número, forma, cor e preenchimento), função genérica de validação de propriedades e método `toString`
- Regra de formação de *Set* (`formsSetWith`): para cada um dos quatro atributos, os valores das três cartas devem ser todos iguais ou todos diferentes (nunca dois iguais e um diferente)
- Gerenciamento de estado e aleatoriedade controlada no baralho (`Deck`) e na mesa (`Board`)
- Otimização de busca de sets na mesa: evolução da força bruta com três loops aninhados ($O(n^3)$) para cálculo determinístico da terceira carta complementar com consulta em tabela hash ($O(n^2)$)

**Aplicação prática:**
Implementação guiada em níveis do jogo de cartas *Set*, iniciando pela criação e validação da classe `Card`, avançando para a lógica de verificação de trincas (`formsSetWith`), manipulação do baralho (`Deck`) e busca de conjuntos válidos no tabuleiro (`Board`), justificando decisões de estrutura de dados e complexidade.

**Comandos executados:**
```bash
cd module-04-a
npm install
npm test
npx ts-node src/index.ts
```
> **Entrada:** `atributos de cartas e estado do tabuleiro (Board)` · **Gera:** `validação de cartas, identificação de sets válidos e testes automatizados`

**Arquitetura:**
```
Nível 1: Card (4 atributos + validação genérica + toString)
    ↓
Nível 2: formsSetWith (regra: todos iguais OU todos diferentes por atributo)
    ↓
Nível 3: Deck (criação das 81 cartas + embaralhamento e compra)
    ↓
Nível 4: Board (busca de sets: O(n³) força bruta → O(n²) complemento + hash)
```

#### **Projeto:** [System Design de IA — Assistente de Atendimento com RAG](module-04-b)

**Tecnologias utilizadas:**
- **Excalidraw** - Diagramação da arquitetura ponta a ponta e fluxo de dados
- **PostgreSQL + pgvector** - Persistência relacional de conversas/metadados e busca vetorial
- **Redis** - Cache em memória para sessões e respostas frequentes
- **LLMs + Reranker** - Geração de respostas fundamentadas, *model routing* e reordenação de trechos
- **Guardrails & Observabilidade** - Mascaramento de PII (LGPD), métricas de latência, tokens e fallbacks

**Conceitos abordados:**
- Método de seis etapas para System Design de IA: (1) Requisitos → (2) Dados → (3) Arquitetura → (4) Avaliação → (5) Custo e Latência → (6) Riscos
- Levantamento de requisitos funcionais (base documental, citação de fonte, *handoff* humano, histórico, feedback) e não funcionais (TTFT de 2s, latência total de 8s com streaming, disponibilidade 99,9%, conformidade LGPD)
- Estimativas de capacidade (requisições/segundo, consumo de tokens, dimensionamento de chunks e armazenamento vetorial)
- Pipeline de RAG com busca híbrida (vetorial + lexical), *re-ranking*, cache semântico/exato e ingestão assíncrona offline
- Resiliência, governança e decisões técnicas: *timeout*, *retry com backoff*, *fallback* para atendente humano, escolha estruturada entre *Prompt*, *RAG* e *Fine-Tuning*, e critérios entre *Workflows fixos* e *Agentes* (evitando *excessive agency*)

**Aplicação prática:**
A partir de um enunciado aberto para construir um assistente virtual de atendimento ao cliente baseado em documentos internos, conduzem-se perguntas de alinhamento, estimativas de escala e o desenho completo no Excalidraw cobrindo ingestão de documentos, consulta em tempo real com citações, otimização de custos e mitigação de alucinações.

**Comandos executados:**
```bash
cd module-04-b
# Visualização e edição dos diagramas de arquitetura e exercícios:
# Abrir arquivos .excalidraw em https://excalidraw.com
ls -la
```
> **Entrada:** `enunciado aberto + requisitos funcionais/não funcionais + base documental` · **Gera:** `diagrama de arquitetura RAG (.excalidraw), estimativas de capacidade e matriz de trade-offs`

**Arquitetura:**
```
Usuário ──→ API Gateway / Load Balancer ──→ Serviço de Conversa
                                                ├─ Cache (Redis)
                                                ├─ Histórico / Metadados (PostgreSQL)
                                                ├─ Busca Híbrida + Rerank (pgvector)
                                                ├─ LLM Gateway (Guardrails + Routing)
                                                └─ Fallback / Handoff Humano

Pipeline Offline: Documentos ──→ Chunking + Embeddings ──→ Base Vetorial (pgvector)
```

### Módulo 05: Vendas, Marketing Pessoal e Negociação Salarial

#### **Tema:** Processo Comercial, Marketing Pessoal, Pipeline de Aplicações, Comunicação e Negociação

**Referências e Ferramentas:**
- **Glassdoor** - Consulta de faixas salariais e referências de remuneração de mercado
- **Toastmasters** - Comunidade de prática citada para desenvolvimento de oratória e comunicação
- **Trello / Notion / Papel** - Ferramentas para gestão visual e registro de métricas do pipeline de aplicações

**Conceitos abordados:**
- **O Processo Seletivo como Processo Comercial:** Vender é unir quem tem uma necessidade (empresa) a quem tem a solução (profissional). Ser excelente tecnicamente resolve apenas 10% do desafio; os outros 90% dependem de ser descoberto e comunicar valor. Venda não é talento nato, mas habilidade adquirida pelo ciclo *aprender $\rightarrow$ treinar $\rightarrow$ melhorar $\rightarrow$ iterar*, onde um produto técnico sólido combinado a uma técnica de venda mediana gera alta conversão.
- **Marketing Pessoal (Pré-Venda):**
  - **Marketing Externo:** Construir autoridade antes da entrevista (artigos, palestras, reconhecimentos, presença digital) para chegar às calls como referência e elevar o valor hora/salário.
  - **Marketing Interno:** Alinhar critérios de promoção com a liderança, executar o plano, comunicar avanços e soluções de problemas nas *dailies*, enviar resumos periódicos ao gestor e consolidar conquistas para negociar promoções.
- **Pipeline de Aplicações e Métricas de Conversão:** Estruturar o funil em etapas claras (*Geração de oportunidade $\rightarrow$ Call de RH $\rightarrow$ Prova técnica $\rightarrow$ Call de gestor $\rightarrow$ Negociação/Fechamento*). Medir as taxas de conversão entre etapas permite identificar os gargalos reais e gerar múltiplas ofertas simultâneas.
- **Relação com a Rede, Comunicação e Follow-Up:** Ampliar a entrada do pipeline combinando estratégias passivas e ativas, cultivando relacionamento cordial com recrutadores (especialmente *recrutadores estrelas* com vagas exclusivas) e com desenvolvedores que geram indicações (*leads quentes*). Nas entrevistas, priorizar clareza, oratória treinada (gravando e revendo calls), postura confiante (*fake it until you make it*) e perguntas específicas para descobrir as dores técnicas da empresa. Realizar *follow-up* sistemático (a cada dois meses) sobre *nãos quentes* (recusas após etapa técnica) para reabrir oportunidades.
- **Estratégia de Negociação, Valor Percebido e BATNA:** Negociação é preparação e estratégia, não truque. Envolve pesquisar a empresa e suas faixas salariais, aplicar fator de redução quando cabível (ex: 20% sobre salários locais dos EUA para trabalho remoto), alinhar o discurso à job description e às tecnologias usadas pelos desenvolvedores da empresa no LinkedIn, e sustentar a pedida com argumentos lógicos (nunca "eu quero"). O preço final reflete o *valor percebido* (autoridade + resolução das dores da empresa). Ter um **BATNA** (*Best Alternative to a Negotiated Agreement* — segunda opção real, objeções mapeadas e limite mínimo aceitável) elimina o desespero e permite sustentar o salário-alvo ou recusar propostas abaixo do mínimo.
- **Gestão Operacional de Dezenas de Aplicações:** Manter um quadro atualizado registrando título, link, empresa/site, salário discutido, contatos, datas e anotações de cada etapa para orientar follow-ups e otimizar conversões.

**Aplicação prática:**
A unidade aplica a construção de um funil numérico de candidaturas (convertendo oportunidades em múltiplas ofertas), o cálculo de salário-alvo com fator de redução sobre dados de mercado, a pesquisa prévia de stacks de colaboradores da empresa no LinkedIn para direcionar argumentos na mesa de negociação, a aplicação de BATNA para sustentar propostas maiores e o modelo de card para rastreamento operacional de processos seletivos.
