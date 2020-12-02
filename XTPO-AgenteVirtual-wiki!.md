# Informações Arquitetura
### Recursos AWS
1. WAF - Será configurado com as regras de segurança padrão. 
2. Certificados - São 3 domínios que necessitam de certificado ssl - **xtop.com.br** **xpto.com** **agentevirtual.com.br**
3. S3 - Para para servir o front end do agentevirtual.com.br, o site é estático composto somente de javascript, css e imagens.
4. CDN - É necessário criar 3 distribuições do CloudFront (**xtop.com.br** **xpto.com** **agentevirtual.com.br**) somente o dominio agentevirtual.com.br deve ter a regra para **NÃO CACHEAR /clientes/creditos**
4. Aplicatioon Load balancer - para com três target groups /negocios /clientes /validacoes todos devem ser criados para o dominio agentevirtual.com.br.
5. Amazon EKS - Contém um cluster com 03 pools - O primeiro pool deve ser criado na zona-a, esse pool é o mais critico pois é onde tem a inteligência da aplicação e é onde os clientes adicionam dados, a aplicação é java e javascript além da aplicação existe mais 03 microserviços que são os workers de fila, processamento e reprocessamento para esses microserviços precisam provisionar os dados, desta forma foi necessário adicionar o EFS para que o kubernetes entenda os discos como endpoint. A aplicação e resiliente e tolerante a falhas, assim o autoscaling do nó de ec2 devem ser de **Instancias Spots**. O segundo pool do kubernetes devem estar na zona-b esse pool é mais simples pois a aplicação que também é Java trabalaha somente validar score dos clientes, ela também é resiliente e tolerante a falhas, assim o autoscaling do nó de ec2 devem ser de **Instancias Spots**.

Também é necessário a criação do Elasticache com Redis pois o mesmo tem a função para guardar a sessão do usuário.

