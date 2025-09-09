# Criação de Banco de Dados SQL no Microsoft Azure

Este guia apresenta o processo completo para criar e configurar um Banco de Dados SQL no Microsoft Azure, incluindo configurações de performance, custos e melhores práticas de segurança.

## Pré-requisitos

- Conta ativa do Microsoft Azure com créditos ou método de pagamento configurado
- Acesso ao Portal do Azure com permissões adequadas
- Conhecimento básico sobre bancos de dados relacionais
- Planejamento de capacidade e requisitos de performance

## 1. Acessando o Portal do Azure

### 1.1 Navegação Inicial

1. Acesse o [Portal do Azure](https://portal.azure.com)
2. Faça login com suas credenciais corporativas ou pessoais
3. No menu principal ou barra de pesquisa, localize **"Bancos de dados SQL"**
4. Clique no serviço para acessar o painel de gerenciamento

> **Dica**: Você também pode acessar através de "Todos os serviços" → "Bancos de dados" → "Bancos de dados SQL"

### 1.2 Interface do Serviço

O painel de Bancos de dados SQL apresenta:
- Lista de bancos existentes (se houver)
- Opções de filtro e pesquisa
- Métricas de uso e performance
- Botão **"Criar"** para novos recursos

## 2. Iniciando a Criação do Banco de Dados

### 2.1 Processo de Criação

1. No painel principal de **Bancos de dados SQL**, clique em **"Criar"**
2. Selecione **"Banco de dados SQL"** nas opções disponíveis
3. O assistente de criação será iniciado com a aba **"Básico"** selecionada

### 2.2 Tipos de Implantação

O Azure oferece três opções principais:
- **Banco de dados individual**: Ideal para aplicações específicas
- **Pool elástico**: Para múltiplos bancos com uso variável
- **Instância gerenciada**: Compatibilidade máxima com SQL Server

> **Recomendação**: Para projetos iniciais, escolha "Banco de dados individual"

## 3. Configuração Básica do Projeto

### 3.1 Informações do Projeto

Complete os seguintes campos obrigatórios:

| Campo                 | Valor Exemplo        | Descrição                                     |
| --------------------- | -------------------- | --------------------------------------------- |
| **Assinatura**        | Azure subscription 1 | Assinatura onde o recurso será cobrado        |
| **Grupo de recursos** | DBAzure              | Container lógico para organização de recursos |

#### 3.1.1 Criação de Grupo de Recursos

Se o grupo "DBAzure" não existir:
1. Clique em **"Criar novo"**
2. Digite o nome: `DBAzure`
3. Confirme a criação

### 3.2 Detalhes do Banco de Dados

| Campo             | Valor Exemplo | Descrição                           |
| ----------------- | ------------- | ----------------------------------- |
| **Nome do banco** | db-azure-dio  | Nome único para identificação       |
| **Servidor**      | db-azure-dio  | Servidor SQL Database (será criado) |

#### 3.2.1 Configuração do Servidor

Como o servidor não existe, será necessário criar:

1. Clique em **"Criar novo"** ao lado do campo Servidor
2. Complete as informações do servidor:

| Campo                      | Valor Sugerido   | Observações                              |
| -------------------------- | ---------------- | ---------------------------------------- |
| **Nome do servidor**       | db-azure-dio     | Deve ser globalmente único               |
| **Região**                 | West US 2        | Escolha baseada em latência e compliance |
| **Método de autenticação** | Autenticação SQL | Mais simples para início                 |
| **Login do administrador** | sqladmin         | Usuário master do servidor               |
| **Senha**                  | [Senha Segura]   | Mínimo 8 caracteres, complexa            |

> **Segurança**: Use senhas fortes com combinação de maiúsculas, minúsculas, números e símbolos

## 4. Configurações de Performance e Preço

### 4.1 Modelo de Computação

O Azure oferece diferentes modelos de precificação:

#### 4.1.1 Modelo GP_S_Gen5_1 (Configuração Exemplo)
- **Tier**: General Purpose
- **Tipo**: Serverless (S)
- **Geração**: Gen5
- **vCores**: 1 vCore
- **Armazenamento**: 41.6 GB

### 4.2 Estimativa de Custos

Com base na configuração GP_S_Gen5_1:

| Componente        | Custo Mensal Estimado      | Detalhes                     |
| ----------------- | -------------------------- | ---------------------------- |
| **Armazenamento** | USD 4.78/mês               | 41.6 GB de armazenamento SSD |
| **Computação**    | USD 0.000145/vCore/segundo | Cobrança por uso efetivo     |
| **Backup**        | Incluído                   | Até 100% do tamanho do DB    |

#### 4.2.1 Cálculo de Computação

```
Custo por hora = 0.000145 × 3600 = USD 0.522/hora
Custo mensal máximo = 0.522 × 24 × 30 = USD 375.84
```

> **Importante**: O modelo Serverless cobra apenas quando o banco está em uso, podendo pausar automaticamente durante inatividade

### 4.3 Configurações Avançadas

#### 4.3.1 Armazenamento
- **Tipo**: SSD Premium para melhor performance
- **Tamanho inicial**: 41.6 GB (expansível automaticamente)
- **Backup**: Retenção de 7 dias (padrão)

#### 4.3.2 Rede
- **Conectividade**: Endpoint público com firewall configurável
- **TLS**: Versão 1.2 obrigatória
- **Criptografia**: Transparent Data Encryption (TDE) habilitada

## 5. Revisão e Validação

### 5.1 Termos e Condições

Antes de finalizar:
1. Revise todas as configurações na aba **"Revisar + criar"**
2. Leia e aceite os **Termos de Uso** da Microsoft
3. Aceite a **Política de Privacidade** do Azure

### 5.2 Validação Final

O Azure executará validação automática verificando:
- ✅ Disponibilidade do nome do servidor
- ✅ Cotas de recursos na assinatura
- ✅ Permissões necessárias
- ✅ Configurações de rede

### 5.3 Estimativa de Custos Final

Confirme os custos antes de prosseguir:
- **Setup único**: Gratuito
- **Custo mensal base**: ~USD 4.78 (armazenamento)
- **Custo variável**: Baseado em uso de computação
- **Custos adicionais**: Transferência de dados, backups extras

## 6. Implantação do Banco de Dados

### 6.1 Processo de Criação

1. Após validação bem-sucedida, clique em **"Criar"**
2. O Azure iniciará o provisionamento dos recursos
3. Tempo estimado: 5-10 minutos

### 6.2 Monitoramento da Implantação

Durante a criação, você pode:
- Acompanhar o progresso na página de implantação
- Ver logs detalhados de cada etapa
- Receber notificações no portal

### 6.3 Recursos Criados

A implantação criará automaticamente:
- Servidor de Banco de Dados SQL Azure
- Banco de dados com nome especificado
- Regras de firewall padrão
- Configurações de segurança básicas

## 7. Configurações Pós-Implantação

### 7.1 Configuração de Firewall

Para permitir conexões:
1. Acesse o servidor criado
2. Vá em **"Firewalls e redes virtuais"**
3. Adicione seu IP atual ou ranges específicos
4. Para desenvolvimento, considere "Permitir serviços do Azure"

### 7.2 String de Conexão

Localize as strings de conexão em:
- **Configurações** → **Cadeias de conexão**
- Copie a string apropriada para sua aplicação (ADO.NET, JDBC, etc.)

### 7.3 Primeira Conexão

Teste a conexão usando:
- **Azure Data Studio** (recomendado)
- **SQL Server Management Studio** (SSMS)
- **Portal do Azure** (Editor de consultas integrado)

## 8. Monitoramento e Otimização

### 8.1 Métricas Importantes

Monitore regularmente:
- **DTU/vCore utilization**: Performance da CPU
- **Armazenamento usado**: Crescimento dos dados
- **Conexões ativas**: Uso simultâneo
- **Tempo de resposta**: Latência das consultas

### 8.2 Alertas Recomendados

Configure alertas para:
- Uso de DTU acima de 80%
- Armazenamento acima de 90%
- Conexões falhadas
- Bloqueios prolongados

### 8.3 Otimização de Custos

Estratégias para reduzir custos:
- Use modelo **Serverless** para cargas variáveis
- Implemente **Auto-pause** durante inatividade
- Monitore e ajuste o **tier de performance**
- Configure **políticas de retenção** de backup adequadas

## 9. Segurança e Compliance

### 9.1 Configurações de Segurança

Implemente as seguintes práticas:
- **Azure AD Authentication** para usuários
- **Transparent Data Encryption** (habilitado por padrão)
- **Advanced Threat Protection** para detecção de anomalias
- **Auditoria** para compliance e forense

### 9.2 Backup e Recuperação

O Azure SQL Database oferece:
- **Backup automático**: Point-in-time recovery até 35 dias
- **Backup geo-redundante**: Proteção contra desastres regionais
- **Restore**: Restauração para qualquer momento no período de retenção

## 10. Próximos Passos

### 10.1 Desenvolvimento

1. **Conecte sua aplicação** usando a string de conexão
2. **Execute scripts DDL** para criar tabelas e estruturas
3. **Configure usuários** e permissões específicas
4. **Implemente monitoramento** personalizado

### 10.2 Produção

Para ambientes produtivos:
- Considere **pool elástico** para múltiplos bancos
- Configure **replicação geo-ativa** para alta disponibilidade
- Implemente **estratégia de backup** customizada
- Configure **rede virtual** para isolamento

## Recursos Adicionais

### Documentação Oficial
- [Azure SQL Database Documentation](https://docs.microsoft.com/azure/azure-sql/database/)
- [Performance Tuning Guide](https://docs.microsoft.com/azure/azure-sql/database/performance-guidance)
- [Security Best Practices](https://docs.microsoft.com/azure/azure-sql/database/security-best-practice)

### Ferramentas Úteis
- [Calculadora de Preços do Azure](https://azure.microsoft.com/pricing/calculator/)
- [Azure SQL Database DTU Calculator](https://dtucalculator.azurewebsites.net/)
- [Query Performance Insight](https://docs.microsoft.com/azure/azure-sql/database/query-performance-insight-use)

### Suporte e Comunidade
- [Microsoft Q&A - Azure SQL](https://docs.microsoft.com/answers/topics/azure-sql-database.html)
- [Azure SQL Database Feedback](https://feedback.azure.com/forums/217321-sql-database)
- [Stack Overflow - Azure SQL](https://stackoverflow.com/questions/tagged/azure-sql-database)

---

> **Nota Importante**: Os custos podem variar baseados na região, uso efetivo e configurações específicas. Sempre consulte a calculadora de preços oficial para estimativas precisas.
