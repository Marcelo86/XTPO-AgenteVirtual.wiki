# Informações Arquitetura
### Recursos AWS
1. WAF - Será configurado com as regras de segurança padrão. 
2. Certificados - São 3 domínios que necessitam de certificado ssl - **xtop.com.br** **xpto.com** **agentevirtual.com.br**
3. S3 - Para para servir o front end do agentevirtual.com.br, o site é estático composto somente de javascript, css e imagens.
4. CDN - É necessário criar 3 distribuições do CloudFront (**xtop.com.br** **xpto.com** **agentevirtual.com.br**) somente o dominio agentevirtual.com.br deve ter a regra para **NÃO CACHEAR /clientes/creditos**
4. Aplicatioon Load balancer - para com três target groups /negocios /clientes /validacoes todos devem ser criados para o dominio agentevirtual.com.br.
5. Amazon EKS - Contém um cluster com 03 pools - O primeiro pool deve ser criado na zona-a, esse pool é o mais critico pois é onde tem a inteligência da aplicação e é onde os clientes adicionam dados, a aplicação é java e javascript além da aplicação existe mais 03 microserviços que são os workers de fila, processamento e reprocessamento para esses microserviços precisam provisionar os dados, desta forma foi necessário adicionar o EFS para que o kubernetes entenda os discos como endpoint. A aplicação é resiliente e tolerante a falhas, assim o autoscaling do nó de ec2 devem ser de **Instancias Spots**. Também é necessário a criação do Elasticache com Redis pois o mesmo tem a função para guardar a sessão do usuário. O banco de dados é o Aurora MySQL.
O segundo pool do kubernetes devem estar na zona-b esse pool é mais simples pois a aplicação que também é Java trabalaha somente validar score dos clientes, ela também é resiliente e tolerante a falhas, assim o autoscaling do nó de ec2 devem ser de **Instancias Spots**. Também é necessário a criação do banco de dados é o Aurora MySQL.
O terceiro pool também contém a aplicação em Java e deve ser criado na zona-c, ele tem uma diferença que ele se integra com o ambiente mobile. Os dados são armazenados no RDS MySQL
6. API Gateway - É o onde existem duas api's do domínio **xtop.com.br/codigo** e **xtop.com.br/validacao** a código dispara uma função lambda em Java onde ela cria o código do cliente e esse código é enviado via e-mail pelo SES e é gravado em uma tabela do DynamoDB. Api validação também é uma função lambda em Java que valida o código que foi criado essa valida faz a busca no DynamoDB validando o hash que foi criado, assim que essa etapa é feita outra função lambda normaliza esses dados e manda para o banco mysql que está no zona-c pois os microserviços tem a função de avaliar essas validações;
XPTO OK


# Deployment
1. A arquitetura ao lado foi feita com a automação com cloudformation pela solicitação do cliente.
2. Todo código está no repositório XTPO/XTPO-AgenteVirtual.
3. A parte que compete ao Api gateway, lambdas, SES e DynamoDB foi criado manualmente.
4. As instancias que estão no pool do Kubernetes já estão sendo com o agente do Dynatrace no código.
5. O único backup configurado é do RDS MySQL e do Aurora RDS

### Observação 
Caso seja necessário criar ou remover algum parâmetro do WAF basta aplicar um novo stack do cloudformation com o arquivo `aws-waf-security-automations` e alterar somente essa parte do código. 👇  

> `  AWS::CloudFormation::Interface:
>     ParameterGroups:
>       - Label:
>           default: Protection List
>         Parameters:
>           - ActivateSqlInjectionProtectionParam
>           - ActivateCrossSiteScriptingProtectionParam
>           - ActivateHttpFloodProtectionParam
>           - ActivateScannersProbesProtectionParam
>           - ActivateReputationListsProtectionParam
>           - ActivateBadBotProtectionParam`


# Operação Cloud

Conforme chamado _requisição-0012_ é necessário rodar o script no rds myslq todo o dia às 23:00. Caso haja necessidade de de aplicar o script fora do horário seguir o seguinte passos: 👇 

mysql -u root -p mysql
use databasexpto;
mysql truncate table log;
mysql truncate table contact_groups;
mysql truncate table contacts; 
mysql truncate table users;

Feito isso pode executar o script e ficar feliz 😄 




