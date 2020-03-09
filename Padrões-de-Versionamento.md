**João Vitor Viegas Rêgo**

Todo projeto do Fastfeet (tanto aplicativo mobile, gestor web ou APIs) devem ter três branches:

1. **master**  - branch principal do projeto e somente ela poderá ser realizada o deploy tanto para o back-end quanto para front-end. Em hipótese alguma, deverá ser desenvolvido em cima dessa branch, e sim, somente realizar pull da branch de homologação. Essa branch deverá ser utilizada apenas em ambientes de produção.
2. **homologacao** - branch intermediária do projeto. Essa branch deverá ser basicamente uma cópia da master, com o fim de realização de testes de cenários que ainda estão sendo validados (ex: testes em lojas, testes com o cliente).
3. **desenvolvimento** - branch responsável por ser a união dos branches locais de desenvolvimento do programador e por realização de testes locais (do front-end). 
4. **branch local do desenvolvedor** (feature/descrição da feature) - branch para desenvolvimento dos programadores. Essa branch é justamente para os programadores realizarem o desenvolvimento da feature em si. Nela pode ser realizada qualquer tipo de mudança, é onde será feita a evolução da feature.

### Nomeclatura das branches**:**

As branches principais são a **master**, **homologação** e **desenvolvimento.** Nas branches locais do desenvolvedor o padrão que deverá ser seguido para os nomes das branches de evolução deve ser:

    							git checkout -b feature/nome_da_feature

Em caso de realização de correções rápidas no app, o padrão de nomeclatura da branch deve ser:

    							git checkout -b hotfix/nome_da_feature

### Padrões do conteúdo dos commits**:**

**Correção de Erros:**

    				git commit -am "F - local que foi corrigido - o que foi corrigido."

**Desenvolvimento de novas features:**

    				git commit -am "D - local onde foi criado - o que foi criado."

**Conflito:**

    				git commit -am "C - onde foi o conflito - qual foi o conflito"

**Modificação:**

    				git commit -am "M - onde foi a mudanca - qual foi o alteracao"

**Modificação de Estilos:**

    				git commit -am "ME - onde foi a mudanca - qual foi o alteracao"

### **Fluxo de merge das branches:**

Assim que o desenvolvimento da feature estiver finalizado na **branch** **local**, o mesmo deverá commitar suas alterações, realizar o push e fazer checkout para a branch de desenvolvimento. Na branch de desenvolvimento, o mesmo deverá fazer o pull da sua **branch local** e realizar o push na **branch de desenvolvimento**. Assim que isso for realizado, o desenvolvedor poderá realizar os testes necessários.

Após essa etapa, com os testes realizados na **branch de desenvolvimento** e tudo completo, deverá ser realizado o merge da **branch local** com a **branch de homologação**, afim de realizar testes com o cliente. Após essa etapa, o desenvolvedor deverá eliminar a sua **branch local.**

Após a validação completa da feature, tanto com a equipe quanto com o cliente, o desenvolvedor deverá realizar o pull da **branch de homologação** na **branch master** e ****realizar o push na mesma.

Segue o fluxo detalhado abaixo:

1. **Criação para branch de homologação**:

    														**git checkout homologacao**

2.  **Recuperar mudanças realizadas na homologação:**

    														**git pull origin homologacao**

3.  **Criação da branch local:**

    **git checkout -b feature/nome_da_feature** ou **git checkout -b hotfix/nome_da_feature**

4.  **Após realizadas alterações na branch local:**

    						**git commit -am "D - Arquivo alterado - descrição da alteração"**

    **git push origin feature/nome_da_feature ou git push origin hotfix/nome_da feature**

5.  **Realizar checkout para a branch de desenvolvimento:** 

    													**git checkout desenvolvimento**

6.  **Migrando as alterações da branch local para a branch de desenvolvimento:** 

    **git pull origin feature/nome_da_feature ou git pull origin hotfix/nome_da feature**

7.  **Persistindo as mudanças na branch de desenvolvimento:** 

    												**git push origin desenvolvimento**

8.  **Após os testes de implementação devidamente realizados na branch de desenvolvimento, mude para branch de homologação:** 

    												   **git checkout homologação**

9.  **Faça pull da homologação para verificar se existe algum alteração:** 

    														**git pull origin homologacao**

9.  **Faça pull apenas da sua branch local na homologação (de forma que apenas suas alterações sejam enviadas para homologação):** 

    **git pull origin feature/nome_da_feature ou git pull origin hotfix/nome_da feature**

10.  **Persista suas alterações na homologação:** 

    														**git push origin homologacao**

11.  **Após realizados os testes com cliente, em homologação, o último passo é migrar as alterações para a master, faça:** 

    																**git checkout master**

12.  **Faça pull da homologação na branch master:** 

    															**git pull origin homologacao** 

13. **Persista suas alterações na master:** 

    																**git push origin master**


> Créditos Victor Mesquita