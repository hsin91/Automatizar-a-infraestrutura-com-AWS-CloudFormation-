# Automatizar-a-infraestrutura-com-AWS-CloudFormation-
Automação de Infraestrutura com AWS CloudFormation

Para estudo, foca na automação de infraestrutura como código (IaC) usando o AWS CloudFormation. Ele serve como um guia prático para criar, gerenciar e entender o valor de seus stacks na AWS.

1. Implementando uma Infraestrutura Automatizada (IaC)
A implementação de IaC com CloudFormation envolve três etapas principais: modelagem, parametrização e automação do deploy.

B. Automação do Deploy
A verdadeira automação acontece quando você usa o AWS CLI ou ferramentas de CI/CD para gerenciar o ciclo de vida do Stack a partir do seu código-fonte (este repositório).

Benefícios do AWS CloudFormation
O CloudFormation não é apenas uma ferramenta de provisionamento, mas um pilar da governança em ambientes AWS.

Formatos para Criação de Modelos
O AWS CloudFormation suporta dois formatos para seus Templates (modelos): YAML e JSON. A escolha é principalmente uma questão de preferência de legibilidade.

YAML (YAML Ain't Markup Language)
Vantagem: Mais legível, suporta comentários (#), e usa indentação para hierarquia, resultando em templates mais limpos e menos verbosos.

Exemplo: (Ver templates/01-vpc.yaml)

JSON (JavaScript Object Notation)
Vantagem: Formato de dado universalmente compatível e exigido por algumas APIs mais antigas.

Desvantagem: É mais verboso, exige chaves e vírgulas estritas, e não suporta comentários.
