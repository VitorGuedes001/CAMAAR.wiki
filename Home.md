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
9. Edição e deleção de templates
10. Criação de formulário para docentes ou discentes
11. Visualização de formulários para responder 
12. Responder formulário
13. Visualização de resultados dos formulários
14. Atualizar base de dados com os dados do SIGAA
15. Gerar relatório do administrador
16. Sistema de gerenciamento por departamento

#### Política de Branching
##### Tipos de Branch:
1. Main: Branch que contem o sistema em produção com a versão estável mais atual.
2. sprint-n (Develop Branch):Usado para a integração de novas funcionalidades que estão/foram desenvolvidas na sprint-n, onde "n" identifica a sprint em questão em ordem crescente. 
 2.1 Feature Branches: Branch de nome arbitrário escolhido pelo desenvolvedor para criação de funcionalidades individuais. 
3. Hotfix Branches: Criadas a partir do main branch para correções urgentes em produção. Após a correção, são mesclados de volta ao main.

##### Criação de Branch:
Qualquer membro da equipe de desenvolvimento pode criar uma nova branch quando necessário, contanto que siga a convenção dos tipos de branches especificadas nesta política e comunique os demais membros da equipe sobre a criação.






