# CAMAAR
## Integrantes:
- Johnatan Sousa Ramos/**190089911**
- Lucas Cardoso Moreira/**221017103**
- Marcelo Vitor Meira de Lucena/**221030034**
- Vitor Guedes Frade/**221017130**

## Metodologia de Desenvolvimento

 Entre as metodologias para gerenciamento de equipe e projeto, foi escolhida a Scrum, na qual Marcelo Vitor e Johnatan Sousa desempenharam os papéis de Scrum Master e Product Owner, respectivamente.

### Sprint 1 
 Na Sprint 1, foram definidas as features do CAMAAR, assim como os requisitos de cada feature por meio de histórias de usuários, seguindo as técnicas do método BDD. Para a descrição das features, foi utilizado o modelo Cucumber com o auxílio de gems do Ruby, onde cada história foi construída em um arquivo com extensão .feature e se encontra na pasta 'camaar/features/' deste repositório.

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
15. Sistema de gerenciamento por departamento

#### Regras de Negócio para cada feature

##### 1. Cadastrar usuários do sistema

###### 1.1 Regra Geral 1: Permissões de Acesso
- **Descrição**: Apenas usuários com perfil de Administrador podem acessar a funcionalidade de importação de dados de novos usuários.  
- **Justificativa**: Garantir a segurança e integridade dos dados ao limitar a funcionalidade a usuários autorizados.

###### 1.2 Regra Geral 2: Formato do Arquivo
- **Descrição**: O arquivo de dados deve estar em formato JSON e seguir o template específico com os campos `code`, `classCode`, `semester`, e uma lista `dicente` que inclui os campos `nome`, `curso`, `matricula`, `usuario`, `formacao`, `ocupacao`, `email`.
- **Justificativa**: Padronizar a entrada de dados para facilitar a importação e validação.

###### 1.4 Regra de Validação 2: Campos Obrigatórios
- **Descrição**: Todos os campos obrigatórios devem estar preenchidos.  
- **Justificativa**: Garantir que não haja dados ausentes que possam impedir o cadastro correto dos usuários.

###### 1.5 Regra de Verificação 1: Usuário Existente
- **Descrição**: O sistema deve verificar se já existe um usuário cadastrado com o mesmo `Email` ou `Matrícula` antes de realizar a importação.  
- **Justificativa**: Evitar a criação de usuários duplicados no sistema.

###### 1.6 Regra de Validação 4: Verificação de Dados Inválidos
- **Descrição**: Se forem encontrados dados inválidos no arquivo, a importação deve ser cancelada.  
- **Justificativa**: Evitar a entrada de dados corrompidos ou incompletos no sistema.

###### 1.7 Regra de Verificação Inicial 1: Conectividade e Integridade do Sistema
- **Descrição**: Verificar a conectividade com o banco de dados e a integridade do sistema antes de iniciar a importação.  
- **Justificativa**: Prevenir falhas técnicas durante o processo de importação.

##### 2. Sistema de definição de senha

###### 1.8 Regra de Notificação 2: Mensagem de Erro Técnico
- **Descrição**: Exibir uma mensagem de erro ao Administrador indicando a natureza do problema técnico.  
- **Justificativa**: Informar ao Administrador sobre o problema técnico para que possam ser tomadas as medidas adequadas.

#### Política de Branching
##### Tipos de Branch:
1. Main: Branch que contem o sistema em produção com a versão estável mais atual.
2. sprint-n (Develop Branch):Usado para a integração de novas funcionalidades que estão/foram desenvolvidas na sprint-n, onde "n" identifica a sprint em questão em ordem crescente. 
 2.1 Feature Branches: Branch de nome arbitrário escolhido pelo desenvolvedor para criação de funcionalidades individuais. 
3. Hotfix Branches: Criadas a partir do main branch para correções urgentes em produção. Após a correção, são mesclados de volta ao main.

##### Criação de Branch:
Qualquer membro da equipe de desenvolvimento pode criar uma nova branch quando necessário, contanto que siga a convenção dos tipos de branches especificadas nesta política e comunique os demais membros da equipe sobre a criação.






