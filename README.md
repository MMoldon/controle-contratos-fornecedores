# 📊 Sistema de Controle de Contratos e Fornecedores

Este projeto consiste em uma ferramenta inteligente desenvolvida em Excel para consolidação, mapeamento e auditoria de contratos corporativos e fornecedores. Desenvolvido como parte do meu portfólio prático de Tecnologia em Banco de Dados na Gran Faculdade.

## 🎯 Objetivo do Projeto
Centralizar o fluxo de dados de prestadores de serviços, automatizar a verificação de vigência das cláusulas contratuais (`ATIVO` vs. `VENCIDO`) e fornecer métricas instantâneas para tomada de decisão em gestão de suprimentos e compliance.

## 💾 Estrutura dos Dados (Modelagem Relacional)
Embora desenvolvido em planilha, o projeto segue regras estritas de integridade de dados baseadas em fundamentos de Banco de Dados:
* **ID_Fornecedor:** Chave primária de identificação do prestador.
* **Nome_Fornecedor:** Razão social / Nome fantasia.
* **ID_Contrato:** Código identificador único do contrato.
* **Data_Inicio / Data_Fim:** Período de vigência da parceria.
* **Status:** Campo calculado / monitorado que define a situação real da parceria (`ATIVO` ou `VENCIDO`).
* **Valor_Contrato:** Valor financeiro alocado no ativo.

## 📈 Indicadores Gerenciais (Dashboard de Controle)
O sistema calcula e exibe em tempo real o sumário analítico da base de dados:
* **Total de Contratos Analisados:** 100 bases registradas.
* **Contratos Ativos:** 8 contratos operacionais vigentes.
* **Contratos Vencidos:** 92 registros para renegociação ou arquivamento.

## 🚀 Competências Demonstradas
* Modelagem e estruturação de dados relacionais.
* Garantia de integridade referencial.
* Criação de indicadores de performance de dados (KPIs).
