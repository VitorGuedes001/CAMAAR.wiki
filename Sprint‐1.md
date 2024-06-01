### Sprint 1 
 Na Sprint 1, foram definidas as features do CAMAAR, assim como os requisitos de cada feature por meio de histórias de usuários, seguindo as técnicas do método BDD. Para a descrição das features, foi utilizado o modelo Cucumber com o auxílio de gems do Ruby, onde cada história foi construída em um arquivo com extensão .feature e se encontra na pasta 'camaar/features/' deste repositório. Baseado nas features, foram definidas tambem as regras de negocio e os responsaveis por cada feature com suas respectivas pontuações para o calculo da métrica velocity, e a política de branching utilizada pela equipe. 

#### Features
 Para cada feature a seguir, foi definida uma história de usuário com diferentes cenários, sendo eles felizes ou tristes, para serem usados como base para os testes de aceitação do programa implementado no sistema:

1. Cadastrar usuários do sistema 
2. Sistema de definição de senha 
3. Sistema de Login 
4. Importar dados do SIGAA
5. Criar template de formulário
6. Visualização dos templates criados 
7. Edição e deleção de templates
8. Criar formulário de avaliação
9. Criação de formulário para docentes ou discentes
10. Visualização de formulários para responder 
11. Responder formulário
12. Visualização de resultados dos formulários
13. Atualizar base de dados com os dados do SIGAA
14. Gerar relatório do administrador

#### Responsáveis por cada feature:
- Vitor Guedes: 4,6,9
- Johnatan Sousa: 8,11,13
- Lucas Cardoso: 3,5,12,14
- Marcelo Vitor: 1,2,7,10

#### Métricas de velocidade por feature (Pontos):
1. Cadastrar usuários do sistema: '1 pontos'
2. Sistema de definição de senha: '3 pontos'
3. Sistema de Login: '2 pontos'
4. Importar dados do SIGAA: '2 pontos'
5. Criar template de formulário: '1 pontos'
6. Visualização dos templates criados: '3 pontos' 
7. Edição e deleção de templates: '5 pontos'
8. Criar formulário de avaliação: '3 pontos'
9. Criação de formulário para docentes ou discentes: '5 pontos'
10. Visualização de formulários para responder: '1 pontos'
11. Responder formulário: '2 pontos'
12. Visualização de resultados dos formulários: '2 pontos'
13. Atualizar base de dados com os dados do SIGAA: '5 pontos'
14. Gerar relatório do administrador: '5 pontos'

#### Política de Branching
##### Tipos de Branch:
1. Main: Branch que contem o sistema em produção com a versão estável mais atual.
2. sprint-n (Develop Branch):Usado para a integração de novas funcionalidades que estão/foram desenvolvidas na sprint-n, onde "n" identifica a sprint em questão em ordem crescente. 
 2.1 Feature Branches: Branch de nome arbitrário escolhido pelo desenvolvedor para criação de funcionalidades individuais. 
3. Hotfix Branches: Criadas a partir do main branch para correções urgentes em produção. Após a correção, são mesclados de volta ao main.

##### Criação de Branch:
Qualquer membro da equipe de desenvolvimento pode criar uma nova branch quando necessário, contanto que siga a convenção dos tipos de branches especificadas nesta política e comunique os demais membros da equipe sobre a criação.

#### Regras de Negócio para cada feature

##### 1. Cadastrar usuários do sistema

###### 1.1 Regra Geral 1: Permissões de Acesso
- **Descrição**: Apenas usuários com perfil de Administrador podem acessar a funcionalidade de importação de dados de novos usuários.  
- **Justificativa**: Garantir a segurança e integridade dos dados ao limitar a funcionalidade a usuários autorizados.

###### 1.2 Regra Geral 2: Formato do Arquivo
- **Descrição**: O arquivo de dados deve estar em formato JSON e seguir o template específico com os campos `code`, `classCode`, `semester`, e uma lista `discente` que inclui os campos `nome`, `curso`, `matricula`, `usuario`, `formacao`, `ocupacao`, `email`.
- **Justificativa**: Padronizar a entrada de dados para facilitar a importação e validação.

###### 1.3 Regra de Validação 2: Campos Obrigatórios
- **Descrição**: Todos os campos obrigatórios devem estar preenchidos.  
- **Justificativa**: Garantir que não haja dados ausentes que possam impedir o cadastro correto dos usuários.

###### 1.4 Regra de Verificação 1: Usuário Existente
- **Descrição**: O sistema deve verificar se já existe um usuário cadastrado com o mesmo `Email` ou `Matrícula` antes de realizar a importação.  
- **Justificativa**: Evitar a criação de usuários duplicados no sistema.

###### 1.5 Regra de Validação 4: Verificação de Dados Inválidos
- **Descrição**: Se forem encontrados dados inválidos no arquivo, a importação deve ser cancelada.  
- **Justificativa**: Evitar a entrada de dados corrompidos ou incompletos no sistema.

###### 1.6 Regra de Verificação Inicial 1: Conectividade e Integridade do Sistema
- **Descrição**: Verificar a conectividade com o banco de dados e a integridade do sistema antes de iniciar a importação.  
- **Justificativa**: Prevenir falhas técnicas durante o processo de importação.

##### 2. Sistema de definição de senha

###### 2.1 Regra Geral 1: Link de Definição de Senha
- **Descrição**: O link para definir a senha deve ser enviado para o e-mail do usuário após a solicitação de cadastro.
- **Justificativa**: Garantir que apenas usuários autorizados possam definir suas senhas.

###### 2.2 Regra de Validação 1: Entrada de Senha Válida
- **Descrição**: A senha deve atender aos critérios de segurança estabelecidos (mínimo de 8 caracteres, contendo caracteres numéricos).
- **Justificativa**: Garantir a segurança da senha do usuário.

###### 2.3 Regra de Validação 2: Confirmação de Senha
- **Descrição**: A confirmação de senha deve coincidir exatamente com a senha inserida.
- **Justificativa**: Evitar erros de digitação e garantir que o usuário saiba a senha que definiu.

###### 2.4 Regra de Processamento 1: Definição de Senha
- **Descrição**: Após a validação, a nova senha deve ser armazenada de forma segura (hashing) no banco de dados.
- **Justificativa**: Garantir a segurança das informações armazenadas.

###### 2.5 Regra de Confirmação 1: Mensagem de Sucesso
- **Descrição**: Exibir uma mensagem de confirmação ao usuário após a definição bem-sucedida da senha.
- **Justificativa**: Informar ao usuário que o processo foi concluído com sucesso.

##### 3. Sistema de Login
###### 3.1 Campo e-mail e senha são obrigatórios
- **Descrição**: Os campos de e-mail e senha devem ser preenchidos para permitir a submissão do formulário de login.
- **Justificativa**: Garantir que o usuário forneça as informações necessárias para autenticação.

###### 3.2 Somente é aceito e-mails já cadastrados no sistema
- **Descrição**: O sistema deve verificar se o e-mail inserido está cadastrado no sistema antes de prosseguir com a autenticação.
- **Justificativa**: Garantir que apenas usuários registrados possam acessar o sistema.

###### 3.3 Correspondência de e-mail e senha
- **Descrição**: O sistema deve verificar se a senha inserida corresponde à senha do e-mail cadastrado no sistema.
- **Justificativa**: Garantir que apenas usuários autenticados com credenciais válidas possam acessar o sistema.

###### 3.4 Redirecionamento após login bem-sucedido
- **Descrição**: Caso o e-mail e senha correspondam a um usuário cadastrado no sistema, redirecionar o usuário para a página principal (página de avaliações do sistema CAMAAR).
- **Justificativa**: Fornecer acesso ao conteúdo relevante do sistema após autenticação bem-sucedida.

###### 3.5 Mensagem de erro para e-mail não cadastrado
- **Descrição**: Caso o e-mail inserido não esteja cadastrado no sistema, exibir uma mensagem de erro informando que o e-mail não está cadastrado.
- **Justificativa**: Informar ao usuário que o e-mail inserido não está registrado no sistema, prevenindo tentativas de login inválidas.

###### 3.6 Mensagem de erro para senha incorreta
- **Descrição**: Caso a senha inserida não corresponda à senha do e-mail cadastrado, exibir uma mensagem de erro informando que a senha está incorreta.
- **Justificativa**: Informar ao usuário que a senha inserida não é válida para o e-mail fornecido.

###### 3.7 Redirecionamento ao tentar acessar página sem estar logado
- **Descrição**: Caso o usuário tente acessar uma página protegida sem estar logado, redirecioná-lo para a página de login e exibir uma mensagem informando que o login é necessário.
- **Justificativa**: Garantir que apenas usuários autenticados possam acessar páginas protegidas do sistema.

##### 4. Importação de dados do SIGAA

###### 4.1 Regra Geral 1: Permissões de Acesso
- **Descrição**: Apenas usuários com perfil de Administrador podem acessar a funcionalidade de importação de dados.
- **Justificativa**: Garantir a segurança e integridade dos dados ao limitar a funcionalidade a usuários autorizados.

###### 4.2 Regra Geral 2: Formato do Arquivo
- **Descrição**: O arquivo de dados deve estar em formato JSON e seguir o template específico com os campos `code`, `classCode`, `semester`, e uma lista `discente` que inclui os campos `nome`, `curso`, `matricula`, `usuario`, `formacao`, `ocupacao`, `email` para dados dos alunos, e no formato 'code','name','class','class','code','semester','time' para dados de turmas.
- **Justificativa**: Padronizar a entrada de dados para facilitar a importação e validação.

###### 4.3 Regra de Processamento 1: Atualização da Base de Dados
- **Descrição**: Importar os dados do arquivo JSON popular a base de dados do sistema CAMAAR.
- **Justificativa**: Manter a base de dados populada com as informações mais recentes do SIGAA.

###### 4.4 Regra de Confirmação 1: Mensagem de Sucesso
- **Descrição**: Exibir uma mensagem de confirmação ao Administrador após a conclusão bem-sucedida da importação.
- **Justificativa**: Informar ao Administrador que a importação foi concluída com sucesso.

###### 4.5 Regra de Notificação 1: Mensagem de Erro de Formato
- **Descrição**: Exibir uma mensagem de erro se o formato do arquivo JSON for inválido.
- **Justificativa**: Informar ao Administrador sobre o problema para que possa corrigir o arquivo.

###### 4.6 Regra de Ação 1: Cancelamento da Importação
- **Descrição**: A importação não deve ser realizada se o formato do arquivo JSON for inválido.
- **Justificativa**: Garantir a integridade da base de dados do sistema.

###### 4.7 Regra de Validação 1: Tipo de Arquivo
- **Descrição**: Verificar se o arquivo selecionado é um arquivo JSON válido.
- **Justificativa**: Garantir que somente arquivos no formato correto sejam importados.

###### 4.8 Regra de Notificação 2: Mensagem de Erro de Tipo de Arquivo
- **Descrição**: Exibir uma mensagem de erro se o arquivo selecionado não for um arquivo JSON válido (por exemplo, arquivo de texto ou CSV).
- **Justificativa**: Informar ao Administrador sobre a seleção incorreta de arquivo para que possa selecionar o arquivo correto.

###### 4.9 Regra de Ação 2: Cancelamento da Importação
- **Descrição**: A importação não deve ser realizada se o arquivo selecionado não for um arquivo JSON válido.
- **Justificativa**: Garantir a integridade da base de dados do sistema.

##### 5. Criar template de formulário

###### 5.1 Regra Geral 1: Permissões de Acesso
- **Descrição**: Apenas usuários com perfil de Administrador podem acessar a funcionalidade de criação de templates de formulários.
- **Justificativa**: Garantir que apenas usuários autorizados possam criar e gerenciar templates de formulários.

###### 5.2 Regra Geral 2: Modelo de Formulário
- **Descrição**: O sistema deve oferecer opções de modelos de formulários para seleção durante a criação do template.
- **Justificativa**: Facilitar o processo de criação fornecendo modelos pré-definidos.

###### 5.3 Regra de Validação 1: Configuração de Perguntas
- **Descrição**: O Administrador deve configurar as perguntas e opções desejadas no template de formulário.
- **Justificativa**: Personalizar o formulário de acordo com as necessidades específicas de avaliação.

###### 5.4 Regra de Processamento 1: Salvamento do Template
- **Descrição**: Após a configuração das perguntas e opções, o Administrador deve salvar o template.
- **Justificativa**: Preservar as configurações feitas e permitir o uso futuro do template.

###### 5.5 Regra de Confirmação 1: Mensagem de Sucesso
- **Descrição**: Exibir uma mensagem de confirmação ao Administrador após a criação bem-sucedida do template.
- **Justificativa**: Informar ao Administrador que o template foi criado com sucesso.

###### 5.6 Regra de Validação 2: Adição de Itens
- **Descrição**: É obrigatório adicionar pelo menos um item (pergunta) ao template antes de salvá-lo.
- **Justificativa**: Garantir que o template tenha conteúdo significativo para avaliação.

###### 5.7 Regra de Notificação 1: Mensagem de Erro
- **Descrição**: Exibir uma mensagem de erro se o Administrador tentar salvar o template sem adicionar nenhum item.
- **Justificativa**: Alertar o Administrador sobre a necessidade de adicionar itens ao template.

##### 6. Visualização dos templates criados

###### 6.1 Regra Geral 1: Permissões de Acesso
- **Descrição**: Apenas usuários com perfil de Administrador podem acessar a funcionalidade de visualização de templates.
- **Justificativa**: Garantir que apenas usuários autorizados possam visualizar os templates criados.

###### 6.2 Regra de Exibição 1: Listagem de Templates
- **Descrição**: O sistema deve exibir uma lista de todos os templates criados, mostrando o nome, a descrição e as opções de editar ou deletar.
- **Justificativa**: Facilitar a identificação e o acesso aos templates disponíveis para uso ou edição.

###### 6.3 Regra de Exibição 2: Detalhes do Template
- **Descrição**: Ao selecionar um template específico da lista, o sistema deve exibir os detalhes completos do template, incluindo todos os itens e configurações.
- **Justificativa**: Permitir uma visualização detalhada para facilitar a edição ou revisão do template.

###### 6.4 Regra de Exibição 3: Mensagem de Ausência de Templates
- **Descrição**: Se não houver nenhum template criado no sistema, o sistema deve exibir uma mensagem informando que não há templates disponíveis e mostrar a opção de criar um novo template.
- **Justificativa**: Orientar o usuário sobre as próximas ações a serem tomadas na ausência de templates.

##### 7. Edição e deleção de templates

###### 7.1 Regra Geral 1: Permissões de Acesso
- **Descrição**: Apenas usuários com perfil de Administrador podem acessar a funcionalidade de edição e deleção de templates.
- **Justificativa**: Garantir que apenas usuários autorizados possam gerenciar os templates.

###### 7.2 Regra de Processamento 1: Alterações nos Itens e Configurações
- **Descrição**: O Administrador deve ser capaz de fazer alterações nos itens e configurações do template.
- **Justificativa**: Permitir a personalização do template de acordo com as necessidades específicas.

###### 7.3 Regra de Confirmação 1: Atualização do Template
- **Descrição**: Após fazer as alterações desejadas, o Administrador deve salvar as alterações.
- **Justificativa**: Garantir que as mudanças sejam aplicadas e o template seja atualizado com sucesso.

###### 7.4 Regra de Processamento 2: Confirmação de Deleção
- **Descrição**: O sistema deve solicitar uma confirmação antes de deletar um template.
- **Justificativa**: Evitar a deleção acidental de templates importantes.

###### 7.6 Regra de Validação 1: Verificação de Alterações
- **Descrição**: Antes de salvar as alterações, o sistema deve verificar se as alterações feitas são válidas.
- **Justificativa**: Garantir a integridade e consistência dos templates.

###### 7.7 Regra de Notificação 1: Mensagem de Erro
- **Descrição**: Se houver problemas com as alterações feitas, o sistema deve exibir uma mensagem de erro.
- **Justificativa**: Alertar o Administrador sobre problemas de validação e impedir a atualização do template.

##### 8. Criar formulário de avaliação

###### 8.1 Regra Geral 1: Permissões de Acesso
- **Descrição**: Apenas usuários com perfil de Administrador podem acessar a funcionalidade de criação de formulários de avaliação.
- **Justificativa**: Garantir que apenas usuários autorizados possam criar formulários de avaliação.

###### 8.2 Regra de Processamento 1: Seleção de Template
- **Descrição**: O Administrador deve selecionar um template existente para criar um novo formulário de avaliação.
- **Justificativa**: Garantir que o formulário de avaliação seja baseado em um modelo padronizado.

###### 8.3 Regra de Processamento 2: Especificação de Turmas e Semestre
- **Descrição**: O Administrador deve especificar as turmas e o semestre atual para o novo formulário.
- **Justificativa**: Associar o formulário de avaliação a turmas e semestres específicos para facilitar a análise de desempenho.

###### 8.4 Regra de Confirmação 1: Criação do Formulário
- **Descrição**: Após selecionar o template e especificar as turmas e o semestre, o Administrador deve salvar o novo formulário.
- **Justificativa**: Garantir que o formulário de avaliação seja criado e armazenado no sistema.

###### 8.5 Regra de Validação 1: Verificação de Template
- **Descrição**: O sistema deve verificar se um template foi selecionado antes de permitir a criação do formulário.
- **Justificativa**: Evitar a criação de formulários sem um modelo definido.

###### 8.6 Regra de Notificação 2: Mensagem de Erro por Campos Não Preenchidos
- **Descrição**: Se o Administrador tentar salvar o formulário sem preencher todos os campos obrigatórios, o sistema deve exibir uma mensagem de erro.
- **Justificativa**: Informar ao Administrador que todos os campos obrigatórios devem ser preenchidos para a criação do formulário.

##### 9. Criação de formulário para docentes ou discentes
###### 9.1 Regra Geral 1: Permissões de Acesso
- **Descrição**: Apenas usuários com perfil de Administrador podem acessar a funcionalidade de criação de formulários para docentes ou discentes.
- **Justificativa**: Garantir que apenas usuários autorizados possam criar formulários de avaliação.

###### 9.2 Regra Geral 2: Seleção de Tipo de Destinatário
- **Descrição**: O Administrador deve selecionar se o formulário é destinado a docentes, discentes ou ambos antes de criar o formulário.
- **Justificativa**: Garantir a clareza e a precisão no direcionamento das avaliações.

###### 9.3 Regra Geral 3: Seleção de Template
- **Descrição**: O Administrador deve selecionar um template existente para criar um novo formulário de avaliação.
- **Justificativa**: Padronizar os formulários de avaliação para garantir a consistência dos dados coletados.

###### 9.4 Regra Geral 4: Especificação de Turma
- **Descrição**: O Administrador deve especificar a turma a ser avaliada para o novo formulário.
- **Justificativa**: Associar o formulário de avaliação a turmas para facilitar a análise de desempenho.

###### 9.5 Regra de Validação 1: Verificação de Tipo de Destinatário
- **Descrição**: O sistema deve verificar se o tipo de destinatário (docentes, discentes ou ambos) foi selecionado antes de permitir a criação do formulário.
- **Justificativa**: Evitar a criação de formulários sem um destinatário definido.

###### 9.6 Regra de Notificação 1: Mensagem de Erro por Falta de Tipo de Destinatário
- **Descrição**: Se o Administrador tentar salvar o formulário sem escolher o tipo de destinatário, o sistema deve exibir uma mensagem de erro.
- **Justificativa**: Informar ao Administrador que a seleção de um tipo de destinatário é obrigatória para a criação do formulário.

###### 9.7 Regra de Validação 2: Verificação de Campos Obrigatórios
- **Descrição**: O sistema deve verificar se todos os campos obrigatórios (template, turma e matéria) foram preenchidos antes de permitir a criação do formulário.
- **Justificativa**: Garantir que todas as informações necessárias estejam presentes para a criação do formulário.

###### 9.8 Regra de Notificação 2: Mensagem de Erro por Campos Não Preenchidos
- **Descrição**: Se o Administrador tentar salvar o formulário sem preencher todos os campos obrigatórios, o sistema deve exibir uma mensagem de erro.
- **Justificativa**: Informar ao Administrador que todos os campos obrigatórios devem ser preenchidos para a criação do formulário.

##### 11. Responder formulário
###### 11.1 Regra Geral 1: Acesso ao Formulário
- **Descrição**: Apenas usuários logados e matriculados em turmas podem acessar e responder os formulários de avaliação.
- **Justificativa**: Garantir que apenas alunos inscritos possam avaliar as turmas relevantes.

###### 11.2 Regra Geral 2: Visualização de Formulários
- **Descrição**: O usuário deve visualizar apenas os formulários das turmas em que está matriculado.
- **Justificativa**: Assegurar que os alunos avaliem apenas as turmas pertinentes ao seu registro acadêmico.

###### 11.3 Regra Geral 3: Preencher todos os campos obrigatórios
- **Descrição**: O sistema deve exigir que todas as perguntas obrigatórias do questionário sejam respondidas antes de permitir a submissão.
- **Justificativa**: Garantir que o formulário tenha o mínimo de perguntas respondidas para ser submetido, proporcionando feedback completo.

###### 11.4 Regra Geral 5: Mensagem de Confirmação
- **Descrição**: Após a submissão bem-sucedida do questionário, o sistema deve exibir uma mensagem de confirmação.
- **Justificativa**: Informar o usuário de que suas respostas foram registradas com sucesso.

# Visualização de Resultados dos Formulários

##### 12. Regras de Negócio

###### 12.1 Regra Geral 1: Permissões de Acesso
- **Descrição**: A visualização de resultados dos formulários está disponível apenas para administradores autenticados.
- **Justificativa**: Garantir que apenas usuários autorizados possam acessar os resultados dos formulários.

###### 12.2 Regra Geral 2: Acesso à Página de Avaliação
- **Descrição**: O acesso à página de avaliação é necessário para visualizar os resultados dos formulários.
- **Justificativa**: Permitir ao administrador acessar as informações relevantes para a geração de relatórios.

###### 12.3 Regra Geral 3: Opção de Resultados dos Formulários
- **Descrição**: A opção para visualizar os resultados dos formulários deve estar disponível na página de avaliação.
- **Justificativa**: Facilitar o acesso do administrador aos resultados dos formulários para análise.

###### 12.4 Regra Geral 4: Visualização da Lista de Turmas e Formulários
- **Descrição**: O sistema deve exibir uma lista de turmas e seus respectivos formulários na página de resultados.
- **Justificativa**: Permitir ao administrador identificar facilmente os formulários disponíveis para análise.

###### 12.5 Regra Geral 5: Visualização de Formulários Respondidos com Sucesso
- **Descrição**: Apenas os formulários que foram respondidos com sucesso devem ser exibidos na lista de resultados.
- **Justificativa**: Fornecer ao administrador informações relevantes para a análise do desempenho das turmas.

###### 12.6 Regra Geral 6: Tratamento de Erro ao Carregar Lista de Resultados
- **Descrição**: O sistema deve lidar adequadamente com possíveis erros ao carregar a lista de resultados dos formulários, exibindo uma mensagem de erro e orientando o administrador a tentar novamente mais tarde.
- **Justificativa**: Garantir uma experiência consistente para o administrador, mesmo em condições adversas.

###### 12.7 Regra Geral 7: Visualização de Resultados dos Formulários Vazia
- **Descrição**: Caso não haja resultados disponíveis para os formulários, o sistema deve exibir uma lista vazia e uma mensagem de aviso indicando que é necessário esperar que os formulários sejam respondidos.
- **Justificativa**: Informar ao administrador sobre a falta de dados disponíveis para análise e orientá-lo sobre as próximas etapas.


##### 13. Atualizar a Base de Dados
###### 13.1 Regra Geral 1: Permissões de Acesso
- **Descrição**: Apenas usuários com perfil de Administrador podem acessar a funcionalidade de importação e atualização de dados.
- **Justificativa**: Garantir a segurança e a integridade dos dados ao limitar a funcionalidade a usuários autorizados.

###### 13.2 Regra Geral 2: Acesso à Página de Importação
- **Descrição**: A página de importação de dados deve estar acessível somente para administradores autenticados.
- **Justificativa**: Restringir o acesso a funcionalidades sensíveis para evitar alterações não autorizadas.

###### 13.3 Regra Geral 3: Seleção do Arquivo de Dados
- **Descrição**: O sistema deve permitir a seleção de um arquivo contendo os dados atuais do SIGAA para atualização.
- **Justificativa**: Facilitar o processo de atualização de dados com base nos arquivos fornecidos.

###### 13.4 Regra Geral 4: Validação do Formato do Arquivo
- **Descrição**: O sistema deve validar o formato do arquivo selecionado antes de prosseguir com a atualização.
- **Justificativa**: Garantir que apenas arquivos válidos e no formato esperado sejam processados.

###### 13.5 Regra Geral 5: Confirmação de Atualização
- **Descrição**: O administrador deve confirmar a intenção de atualizar a base de dados após selecionar o arquivo.
- **Justificativa**: Evitar atualizações acidentais ou não intencionais da base de dados.

###### 13.6 Regra Geral 6: Mensagem de Confirmação de Sucesso
- **Descrição**: O sistema deve exibir uma mensagem de confirmação caso a atualização seja realizada com sucesso.
- **Justificativa**: Informar o administrador sobre o sucesso da operação.

###### 13.7 Regra Geral 7: Mensagem de Erro para Arquivo Inválido
- **Descrição**: O sistema deve exibir uma mensagem de erro caso o formato do arquivo seja inválido.
- **Justificativa**: Informar o administrador sobre a falha na validação do arquivo, orientando sobre a necessidade de um arquivo válido.

###### 13.8 Regra Geral 8: Mensagem de Erro para Arquivo Corrompido
- **Descrição**: O sistema deve exibir uma mensagem de erro caso o arquivo esteja corrompido ou não possa ser lido corretamente.
- **Justificativa**: Garantir que dados corrompidos não sejam importados, preservando a integridade da base de dados.

###### 13.9 Regra Geral 9: Mensagem de Erro para Problemas na Base de Dados
- **Descrição**: O sistema deve exibir uma mensagem de erro caso haja problemas na base de dados que impeçam a atualização.
- **Justificativa**: Informar o administrador sobre problemas técnicos que precisam ser resolvidos antes da atualização.

##### 14. Geração de Relatório em CSV
###### 14.1 Regra Geral 1: Permissões de Acesso
- **Descrição**: A funcionalidade de geração de relatório em CSV está disponível apenas para administradores autenticados.
- **Justificativa**: Garantir que apenas usuários autorizados possam acessar e baixar os relatórios.

###### 14.2 Regra Geral 2: Acesso à Página de Resultados dos Formulários
- **Descrição**: O acesso à página de resultados dos formulários é necessário para selecionar os dados a serem incluídos no relatório em CSV.
- **Justificativa**: Permitir ao administrador escolher os resultados específicos que deseja avaliar.

###### 14.3 Regra Geral 3: Seleção de Formulário
- **Descrição**: O administrador deve selecionar um formulário específico na página de resultados antes de gerar o relatório em CSV.
- **Justificativa**: Garantir que os dados relevantes sejam incluídos no relatório.

###### 14.4 Regra Geral 4: Geração do Relatório
- **Descrição**: Ao selecionar um formulário e clicar na opção para gerar o relatório em CSV, o sistema deve criar o arquivo correspondente.
- **Justificativa**: Fornecer ao administrador uma forma de avaliar o desempenho das turmas cadastradas no sistema.

###### 14.5 Regra Geral 5: Disponibilização para Download
- **Descrição**: Após a geração do relatório em CSV, o arquivo deve ser disponibilizado para download.
- **Justificativa**: Permitir que o administrador tenha acesso fácil aos dados para análise posterior.

###### 14.6 Regra Geral 6: Aviso ao não Selecionar um Formulário
- **Descrição**: Caso o administrador tente gerar o relatório em CSV sem selecionar um formulário, um aviso deve ser exibido.
- **Justificativa**: Orientar o administrador sobre a necessidade de selecionar um formulário antes de prosseguir.

