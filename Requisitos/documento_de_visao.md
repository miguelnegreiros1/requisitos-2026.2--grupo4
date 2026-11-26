
# Visão da Demanda (VD)

## Histórico de Versões

| Data       | Versão | Descrição                                                        | Autor        |
| ---------- | ------ | ---------------------------------------------------------------- | ------------ |
| 03/11/2026 | 1.0    | Criação inicial do documento de visão para a plataforma HORIZON | Miguel Rodrigues |
| 10/11/2026 | 1.1    | Restrição de escopo e público-alvo focados exclusivamente nos estudantes de graduação da UNIFOR e adição/organização de requisitos | Miguel Rodrigues |
| 17/11/2026 | 1.2   | Adição definitiva dos requisitos funcionais e correção de duplicidades no escopo | Miguel Rodrigues |

## 1. Objetivo

Definir a proposta de valor e o escopo da **Plataforma de Gestão de Oportunidades Acadêmicas Internacionais "HORIZON"** , detalhando as necessidades dos estudantes de graduação da **UNIFOR** e da Diretoria de Relações Internacionais (DRI), considerando também o papel das universidades estrangeiras parceiras como instituições responsáveis pela disponibilização de oportunidades e definição de seus requisitos específicos.
<p align="center">
  <img width="773" height="210" alt="New Project(1)" src="https://github.com/user-attachments/assets/b1d2ae4e-8a33-4c5a-8b1f-a9e88e5799aa" />
</p>

## 2. Proposta de Valor

O sistema permitirá modernizar, organizar e dar maior visibilidade aos editais, bolsas e oportunidades de mobilidade internacional promovidos pela UNIFOR. Inspirada em redes sociais profissionais, a plataforma tornará a busca intuitiva e engajadora para os alunos da instituição, centralizando a divulgação das oportunidades sob responsabilidade da DRI, automatizando a validação de requisitos institucionais e o acompanhamento de manifestações de interesse, o que reduz burocracias e amplia a transparência para toda a comunidade acadêmica da UNIFOR.

## 3. Descrição da Demanda

A demanda consiste no desenvolvimento de uma plataforma digital para centralizar a divulgação e apoiar a gestão de oportunidades acadêmicas internacionais no âmbito da UNIFOR. O sistema apoiará a DRI no cadastro, edição e gerenciamento de editais e vagas, utilizando informações fornecidas pelas universidades estrangeiras parceiras, como disponibilidade de vagas e critérios acadêmicos e linguísticos específicos.

A responsabilidade pelo gerenciamento e pela inserção das informações na plataforma será exclusivamente da DRI. As universidades estrangeiras atuarão como stakeholders externos, fornecendo as informações necessárias à DRI por meio dos canais institucionais de comunicação já estabelecidos, sem possuir acesso direto ou realizar operações dentro do HORIZON.

O processo incluirá feed de oportunidades, filtros de busca, checagem automatizada de elegibilidade e acompanhamento das manifestações de interesse dos estudantes.

Na versão atual, o HORIZON será desenvolvido exclusivamente como uma aplicação web reponsiva, acessível por meio de navegadores.

## 4. Partes Interessadas

| Nome                         | Papel           | Responsabilidades                                   | Representante           |
|------------------------------|-----------------|-----------------------------------------------------|-------------------------|
| Diretoria de Relações Internacionais (DRI) | Cliente / Gestor | Receber informações das universidades parceiras, cadastrar e gerenciar editais e oportunidades, administrar prazos e estabelecer diretrizes de mobilidade internacional. | Dra. Gina Pompeu           |
| Estudantes de Graduação da UNIFOR | Usuário Final   | Buscar oportunidades, verificar elegibilidade, submeter documentação e acompanhar status. | -                       |
| Universidades Estrangeiras Parceiras | Stakeholder Externo | Disponibilizar vagas, definir requisitos linguísticos e acadêmicos e receber os estudantes selecionados. | Instituições Parceiras  |
| Coordenadores de Curso       | Stakeholder Indireto | Acompanhar alunos em mobilidade e apoiar equivalências de disciplinas | -                       |
| Administrador do Sistema | Usuário Administrativo | Gerenciar contas de usuários administrativos, configurar permissões e controlar os acessos à plataforma. | A definir         |
| Equipe de TI / Desenvolvimento | Desenvolvimento | Desenvolver, implantar e manter a infraestrutura técnica do sistema | Miguel Rodrigues         |

## 5. Personas

### 5.1. Estudante de Graduação da UNIFOR (Ex: João, 5º semestre)
- **Descrição:** Aluno regularmente matriculado na UNIFOR, elegível (com 30% a 70% do curso concluído, média global $\ge 7,0$ e sem reprovações) que sonha em fazer intercâmbio, mas acha difícil acompanhar os editais espalhados em portais institucionais.
- **Objetivo:** Encontrar oportunidades alinhadas ao seu perfil em um feed dinâmico, validar sua elegibilidade de forma rápida e candidatar-se sem fricção.

### 5.2. Gestor do Núcleo de Estratégias Internacionais (Ex: Maria do DRI)
- **Descrição:** Servidora responsável por gerenciar as parcerias internacionais e divulgar os editais de bolsas da UNIFOR.
- **Objetivo:** Cadastrar editais de forma centralizada, acompanhar o volume de manifestações de interesse e otimizar a comunicação com os alunos candidatos.

### 5.3. Administrador da Plataforma (Ex: Carlos, responsável pela TI)
- **Descrição:** Profissional designado pela UNIFOR para administrar os acessos e as configurações administrativas da plataforma HORIZON.
- **Objetivo:** Garantir que os usuários administrativos tenham acesso adequado às funcionalidades do sistema, mantendo o controle sobre as permissões e contas cadastradas.

---

## 6. Regras de Negócio (RN)

- **RN01 - Controle de Acesso por Perfil:** O acesso às funcionalidades destinadas aos estudantes é restrito exclusivamente a alunos de graduação regularmente matriculados na UNIFOR. Usuários administrativos autorizados possuem acesso às funcionalidades de gestão da plataforma, conforme suas respectivas permissões.
- **RN02 - Critério de Elegibilidade Acadêmica:** O aluno só é elegível a candidatar-se caso possua entre 30% e 70% da carga horária concluída, média geral/IRA $\ge 7,0$ e zero reprovações em seu histórico acadêmico.
- **RN03 - Imutabilidade de Dados Oficiais:** O aluno não pode editar manualmente suas notas, percentual de curso concluído ou histórico de reprovações; esses dados devem ser oriundos exclusivamente do sistema acadêmico oficial da UNIFOR.
- **RN04 - Limite de Inscrições Ativas:** Um estudante só pode ter no máximo **3** manifestações de interesse/candidaturas ativas simultaneamente em editais abertos.
- **RN05 - Prazo Limite para Submissão:** Candidaturas e envios de documentação enviados após às 23h59 (horário de Brasília) da data de encerramento do edital devem ser rejeitados automaticamente pelo sistema.

## 7. Necessidades e Funcionalidades

### Necessidade 1: Divulgação e Descoberta de Oportunidades (Estilo Rede Social)

#### F1.1 Feed Dinâmico de Oportunidades
- **Descrição:** Exibe um feed personalizado na página inicial com postagens recentes, editais em destaque e recomendações com base no curso e histórico do aluno da UNIFOR.
- **Atores:** Estudantes de Graduação da UNIFOR
- **Frequência:** Alta
- **Valor:** Alto

#### F1.2 Filtros de Busca Avançada
- **Descrição:** Permite buscar oportunidades filtrando por país, universidade parceira, área de conhecimento, tipo de bolsa e prazo de inscrição.
- **Atores:** Estudantes de Graduação da UNIFOR
- **Frequência:** Alta
- **Valor:** Alto

### F1.3 – Salvar oportunidades como favoritas
- **Descrição:** Permite ao estudante salvar oportunidades de interesse para consultá-las posteriormente em uma área específica de seu perfil.
- **Atores:** Sistema, Estudantes de Graduação da UNIFOR
- **Frequência:** Baixa
- **Valor:** Médio

#### F1.4 – Visualização detalhada de oportunidades
- - **Descrição:** Permite ao estudante acessar uma página individual de cada oportunidade, contendo sua descrição, universidade de destino, benefícios, requisitos acadêmicos, requisitos linguísticos, documentação exigida, quantidade de vagas e prazos.
- **Atores:** Sistema, Estudantes de Graduação da UNIFOR
- **Frequência:** Média
- **Valor:** Médio


---

### Necessidade 2: Gestão Institucional de Editais e Vagas

#### F2.1 Cadastro e Edição de Editais
- **Descrição:** Permite à DRI cadastrar novos editais e editar aqueles previamente registrados na plataforma, especificando informações gerais do processo seletivo, prazos, requisitos institucionais e documentação exigida.
- **Atores:** DRI
- **Frequência:** Média
- **Valor:** Alto

#### F2.2 Registro de Informações das Universidades Parceiras
- **Descrição:** Permite à DRI registrar as instituições parceiras e suas informações relevantes, incluindo requisitos acadêmicos e linguísticos específicos, quando aplicável.
- **Atores:** DRI
- **Frequência:** Baixa
- **Valor:** Médio

#### F2.3 – Publicação e gerenciamento do ciclo de vida dos editais
- **Descrição:** Permite à DRI controlar a situação de um edital, podendo mantê-lo como rascunho, publicá-lo, suspendê-lo, encerrá-lo ou arquivá-lo. Editais em rascunho não devem aparecer para os estudantes.
- **Atores:** DRI
- **Frequência:** Baixa
- **Valor:** Médio

#### F2.4 – Gestão de vagas por edital
- **Descrição** Permite à DRI cadastrar, editar e gerenciar individualmente as vagas disponibilizadas em cada edital, especificando universidade de destino, curso ou área de conhecimento, quantidade de vagas, modalidade e demais condições específicas.
- **Atores:** DRI
- **Frequência:** Baixa
- **Valor:** Médio

---

### Necessidade 3: Validação de Elegibilidade e Submissão

#### F3.1 Cadastro e Gestão de Perfil do Estudante
- **Descrição:** Permite ao estudante da UNIFOR gerenciar seu perfil na plataforma. O sistema importa automaticamente os dados oficiais do sistema acadêmico da UNIFOR e permite complementar o perfil com foto, resumo/biografia, proficiência em idiomas e áreas de interesse.
- **Atores:** Estudante da UNIFOR, Sistema Acadêmico da UNIFOR
- **Frequência:** Alta
- **Valor:** Alto

#### F3.2 Verificação Automática de Elegibilidade
- **Descrição:** Permite ao sistema comparar automaticamente os dados acadêmicos do estudante com os requisitos estabelecidos no edital, conforme a RN02, identificando se ele atende aos critérios institucionais de elegibilidade.
- **Atores:** Sistema, Estudantes de Graduação da UNIFOR
- **Frequência:** Alta
- **Valor:** Alto

#### F3.3 Manifestação de Interesse e Acompanhamento
- **Descrição:** Permite ao estudante manifestar interesse em uma oportunidade mediante o envio das informações e documentos exigidos, além de acompanhar o andamento de sua candidatura na plataforma, respeitando a restrição de limite de candidaturas ativas.
- **Atores:** Estudantes de Graduação da UNIFOR, DRI
- **Frequência:** Alta
- **Valor:** Alto

#### F3.4 Detalhamento do Resultado de Elegibilidade
- **Descrição:** Permite ao estudante visualizar detalhadamente o resultado da verificação de elegibilidade para cada oportunidade, identificando individualmente quais critérios foram atendidos, não atendidos ou permanecem pendentes, acompanhados de suas respectivas justificativas quando aplicável.
- **Atores:** Estudantes de Graduação da UNIFOR
- **Frequência:** Alta
- **Valor:** Alto

#### F3.5 Cancelamento de Manifestação de Interesse
- **Descrição:** Permite ao estudante cancelar uma manifestação de interesse previamente submetida, respeitando as regras e os prazos estabelecidos para o processo seletivo.
- **Atores:** Estudantes de Graduação da UNIFOR
- **Frequência:** Média
- **Valor:** Médio 

#### F3.6 Consulta ao Histórico de Candidaturas
- **Descrição:** Permite ao estudante consultar o histórico de suas manifestações de interesse, incluindo informações sobre oportunidades, datas de submissão e resultados dos respectivos processos seletivos.
- **Atores:** Estudantes de Graduação da UNIFOR
- **Frequência:** Baixa
- **Valor:** Médio 

---

### Necessidade 4: Gestão e Análise de Candidaturas

#### F4.1 Gerenciamento de Candidaturas Recebidas
- **Descrição:** Permite à DRI consultar e organizar as manifestações de interesse submetidas pelos estudantes, acessando suas informações acadêmicas, dados de perfil e documentos enviados.
- **Atores:** DRI
- **Frequência:** Alta
- **Valor:** Alto

#### F4.2 Análise e Atualização de Candidaturas
- **Descrição:** Permite à DRI analisar as manifestações de interesse recebidas e atualizar seus respectivos status, registrando o andamento e o resultado da análise de cada candidatura.
- **Atores:** DRI
- **Frequência:** Alta
- **Valor:** Alto

---

### Necessidade 5: Administração e Acompanhamento Institucional

#### F5.1 Painel de Acompanhamento da DRI
- **Descrição:** Permite à DRI visualizar indicadores gerais da plataforma, como quantidade de editais publicados, manifestações de interesse recebidas e distribuição de candidaturas por status, facilitando o acompanhamento dos processos de mobilidade internacional.
- **Atores:** DRI
- **Frequência:** Média
- **Valor:** Alto

---

### Necessidade 6: Comunicação e Notificações

#### F6.1 Sistema de Notificações
- **Descrição:** Permite ao sistema enviar notificações automáticas aos estudantes sobre a publicação de novos editais, proximidade de prazos, alterações em oportunidades e atualizações no status de suas candidaturas.
- **Atores:** Estudantes de Graduação da UNIFOR
- **Frequência:** Alta
- **Valor:** Médio

#### F6.2 Central de Notificações
- **Descrição:** Permite ao estudante visualizar e consultar as notificações recebidas na plataforma, identificando quais foram lidas ou permanecem pendentes de leitura e acessando diretamente as oportunidades ou candidaturas relacionadas.
- **Atores:** Estudantes de Graduação da UNIFOR
- **Frequência:** Alta
- **Valor:** Médio

#### F6.3 Envio de Mensagens à DRI
- **Descrição:** Permite ao estudante enviar dúvidas e solicitações diretamente à Diretoria de Relações Internacionais (DRI) por meio de um formulário integrado à plataforma, possibilitando associar a mensagem a uma oportunidade ou candidatura específica.
- **Atores:** Estudante de Graduação da UNIFOR
- **Frequência:** Média
- **Valor:** Médio

 #### F6.3 Envio de Mensagens à DRI
- **Descrição:** Permite à DRI consultar e responder às mensagens enviadas pelos estudantes por meio da plataforma, mantendo o histórico das interações.
- **Atores:** DRI
- **Frequência:** Média
- **Valor:** Médio

---

## 8. Limites do Escopo

O HORIZON não contemplará o acesso direto das universidades estrangeiras parceiras à plataforma. O cadastro, a edição, a publicação e o gerenciamento das oportunidades serão realizados exclusivamente pela DRI, com base nas informações fornecidas pelas instituições parceiras por canais externos ao sistema.

Dessa forma, não fazem parte do escopo desta versão o desenvolvimento de perfis ou módulos administrativos destinados às universidades estrangeiras, nem a disponibilização de funcionalidades para que essas instituições cadastrem ou gerenciem diretamente suas vagas na plataforma.

