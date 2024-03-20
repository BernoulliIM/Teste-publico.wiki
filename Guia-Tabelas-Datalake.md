# GUIA Banco de dados CRM

## Nomenclatura das tabelas:
> '_estatica' Tabelas sem geração de historico  
> '_crm' Tabelas de origem do Dynamics CRM   
> '_rm' Tabelas com origem do RM  
> '_operacoes' Tabelas com destino ao time de operações  
> 'VW_' Destinado a distinção de views e tabelas  

## Tabelas de Gestão e Análise de Dados no CRM Bernoulli

### Auditoria CRM (`auditoria_crm`):
Esta tabela é essencial para o monitoramento e controle de atividades dentro do sistema CRM, registrando todas as interações e alterações feitas pelos usuários. Serve como uma ferramenta de auditoria para garantir a integridade dos dados e facilitar a revisão de atuações específicas dentro do CRM, contribuindo para a segurança e conformidade das informações.

### Base de Alunos BH (`Base_Alunos_BH_estatico`):
Desenvolvida para armazenar dados estratégicos sobre alunos em Belo Horizonte, esta base é utilizada para análises e pesquisas de mercado regionais. Com atualizações manuais, proporciona insights valiosos para a elaboração de estratégias de expansão e oferta 
educacional adequadas às necessidades da região.


### Catálogo de Dados (`catalogodedados`):
Atua como um repositório de metadados, descrevendo outras tabelas, seus campos e tipos de dados no banco de dados. Facilita o entendimento da estrutura e organização do banco, promovendo uma navegação mais eficiente e compreensão ampla das informações disponíveis.

### CEPs de Escolas em Regiões Emergentes (`CepsSsa_estatico`, `CepsSPBq_estatico`, `Cep60kmBh_estatico`):
Coleção de tabelas com o objetivo de mapear os CEPs de escolas em áreas com potencial de crescimento, visando identificar locais estratégicos para novas parcerias ou expansão da rede Bernoulli. Estas bases são atualizadas manualmente e são cruciais para o planejamento estratégico e análises de mercado.

### Churn Escolar (`churn_estatico`):
Compila dados relevantes do CRM e RM para identificar escolas em processo de churn ou em risco de desligamento. Essa tabela é fundamental para estratégias de retenção, permitindo intervenções proativas para manter parcerias valiosas.

### Coluna de Nome Chave CRM (`coluna_nome_chave_crm`):
Campo específico para controle interno e identificação de dados via API do CRM, não sendo relevante para análises gerais e devendo ser desconsiderado em consultas externas.

### Concorrência (`Concorencia_crm`):
Armazena detalhes sobre concorrências identificadas pelo sistema CRM, incluindo informações sobre o tipo de material envolvido, valor, duração do contrato, entre outros. Esta tabela é uma ferramenta vital para entender o ambiente competitivo e aprimorar estratégias de mercado.

### Contratos (`contrato_crm`):
Registra todos os contratos firmados através do CRM, fornecendo um histórico completo e detalhado das parcerias estabelecidas, termos, valores e prazos. É uma fonte de informação chave para a gestão de relações e acompanhamento de compromissos.

### Empresas Educacionais (`empresa_crm`):
Detalha escolas e instituições educacionais cadastradas na base de dados, incluindo informações como nome, localização, contato e status de oportunidade. Esta tabela é essencial para o mapeamento de potenciais negócios e fortalecimento da rede de parceiros.

### Escola Privada (`EscolaPrivada_estatica`):
Centraliza informações sobre escolas privadas dentro do escopo da Bernoulli, facilitando o acesso a dados cruciais para análises de mercado e estratégias de atuação específicas para este segmento.

### Funcionários (`funcionarios_crm`):
Cadastra todos os funcionários ativos no sistema CRM, incluindo seus dados de contato, função e informações adicionais pertinentes. Esta base é importante para a gestão interna e comunicação eficaz entre as equipes.

### Clientes do Gustavo (`gustavo_clientes_estatico`):
Base de dados personalizada para consulta pelo Vinicius e equipe de IM, contendo um filtro específico de clientes para facilitar análises e estratégias direcionadas.

### Localização (`localizacao_crm`):
Consolida informações de localização de todas as escolas cadastradas no CRM, oferecendo uma visão completa e detalhada dos endereços, facilitando planejamentos logísticos e estratégicos.

### Log de Python (`log_python`):
Registra as atividades do ETL realizadas pelo time de IM, permitindo um acompanhamento detalhado do histórico de consultas e manipulações de dados, essencial para a auditoria e otimização dos processos de tratamento de dados.

### Oportunidades (`oportunidades_crm`):
Apresenta um registro abrangente de todas as oportunidades de negócio abertas no CRM, incluindo detalhes como a data de abertura, estado da negociação, e outros dados vitais para entender o status atual e potencial de cada oportunidade.

### Parceiros BSE (`parceiro_bse_operacoes`):
Fornece informações detalhadas sobre os parceiros para a equipe de operações, essencial para avaliações de potencial de compras e gestão de estoque, visando uma operacionalização eficiente e estratégica.

### Passaporte (`passaporte_estatico`):
Reúne dados de várias consultas no CRM para identificar escolas elegíveis para certos critérios ou programas específicos, contendo informações como endereço e status atual com a Bernoulli, facilitando o acesso a dados segmentados para ações específicas.

### Preço dos Concorrentes (`PrecoConcorrentesFinal_estatico`):
Avalia a competitividade do mercado educacional, registrando dados sobre a relação dos concorrentes com as escolas, incluindo aspectos como contratos e nível de satisfação, o que é crucial para estratégias de precificação e posicionamento.

### Preços Bernoulli (`PrecosBernoulli_estatico`):
Lista os preços dos materiais e serviços oferecidos pela Bernoulli, essencial para a equipe comercial na elaboração de propostas e negociações, garantindo a consistência e competitividade da oferta.

### Solicitações Comerciais (`solicitacoes_crm`):
Agrupa solicitações feitas ao time de IM, incluindo pedidos de análises de mercado e outros dados relevantes para o suporte às decisões estratégicas e operacionais da equipe comercial.

### Unidades Bernoulli (`UnidadesBernoulli_estatico`):
Contém informações detalhadas sobre a localização e características das unidades Bernoulli, apoiando estratégias de marketing, expansão e pesquisa de mercado com base na distribuição geográfica das escolas.

### Visitas (`visitas_crm`):
Documenta visitas realizadas a escolas parceiras ou potenciais, incluindo dados como a data da visita, participantes, contato na escola e observações críticas, fornecendo uma base de conhecimento valiosa para o fortalecimento das relações e entendimento das necessidades dos parceiros.

<img width="7800" alt="Diagrama MER CRM" src="https://github.com/BernoulliIM/Teste-publico/assets/162749338/d195a978-7270-4c27-a127-ca7cb11573eb">