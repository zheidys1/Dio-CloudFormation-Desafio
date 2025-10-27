# Dio-CloudFormation-Desafio

Desafio DIO: Implementação da Primeira Stack com AWS CloudFormation

Objetivo do Projeto:

Este projeto tem como objetivo principal aplicar os conceitos de Infraestrutura como Código (IaC) utilizando o serviço AWS CloudFormation. O desafio consistiu em implementar, monitorar e excluir uma Stack simples na AWS, documentando o ciclo de vida completo do recurso.

O entregável final é este repositório, que serve como material de apoio e demonstração de compreensão do tema.
Recurso Implementado
O recurso escolhido para este primeiro template foi um serviço de armazenamento simples e fundamental:
    Recurso: Amazon S3 Bucket (Simple Storage Service)
    Finalidade: Descrever, criar e gerenciar um bucket S3 de forma declarativa.


    Passos da Implementação e Ciclo de Vida
    O processo foi dividido nas seguintes etapas, com foco na documentação do ciclo de vida da Stack:

   1. Criação e Upload do Template
    O arquivo meu-primeiro-bucket.yaml foi criado e validado localmente.
    O arquivo foi enviado para o console do AWS CloudFormation para iniciar a criação da Stack.
     Captura de Tela (Local: /images/): [Evidência de Sucesso](./screenshots/bucket-no-s3-stack-console.png)  
   
   2. Implantação da Stack (CREATE_IN_PROGRESS --> CREATE_COMPLETE)
    A Stack recebeu o nome PrimeiroBucketCloudFormation.
    Status da Stack (CloudFormation): CREATE_COMPLETE (Sucesso na criação)

    Captura de Tela (Local: /images/): [Evidência de Sucesso](./screenshots/criacao-stack-complete.png)  

    Evidência de Criação no S3: Após o status CREATE_COMPLETE, o recurso foi verificado diretamente no console do Amazon S3, onde o bucket estava listado.
    [Link para sua imagem do Bucket criado no console S3]     

    3. Limpeza e Exclusão (DELETE_IN_PROGRESS --> DELETE_COMPLETE) 
    Para garantir boas práticas de gerenciamento de custos e demonstrar a capacidade do CloudFormation de remover a infraestrutura, a Stack foi excluída.

    Status da Stack (CloudFormation): DELETE_COMPLETE (Sucesso na exclusão)
    Captura de Tela (Local: /images/): [Evidência de Sucesso](./screenshots/delete-stack-complete.png)

    Anotações e Insights Adquiridos:
    1. Natureza Declarativa do IaC:
     Aprendi que o CloudFormation é uma ferramenta declarativa. Eu descrevo o que eu quero (um Bucket S3), e não como criá-lo (os comandos de API). O serviço cuida da lógica e da orquestração.

    2. Unicidade Global do S3:
      O principal ponto de falha para iniciantes é o nome do Bucket. É crucial que o parâmetro BucketName seja único globalmente na AWS, caso contrário, a Stack falhará imediatamente.

    3. Rollback Automático:
     Em caso de falha (CREATE_FAILED), o CloudFormation automaticamente tenta reverter e excluir todos os recursos criados até aquele ponto. Isso é um recurso de segurança essencial para garantir a consistência do ambiente.

    4. Gerenciamento do Ciclo de Vida:
      O CloudFormation gerencia o ciclo de vida completo (criação, atualização e exclusão) de todos os recursos definidos no template como uma única unidade lógica, a Stack. Isso simplifica a gestão de infraestrutura complexa

##  Referências Úteis

* **Documentação Oficial AWS CloudFormation:** Guia de referência para todos os tipos de recursos da AWS.
    * [Referência de Tipos de Recursos](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-template-resource-type-ref.html)
    
* **Documentação do Recurso S3 (AWS::S3::Bucket):** Detalhes sobre as propriedades usadas no template.
    * [Referência do AWS::S3::Bucket](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-properties-s3-bucket.html)


