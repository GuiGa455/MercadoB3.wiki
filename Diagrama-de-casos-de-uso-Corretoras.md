# **Diagrama de casos de uso Corretoras** # 
![](https://cdn.discordapp.com/attachments/885689965147746335/975903746326425650/unknown.png)

# **Processos dos Atores** #  

## Bolsa de valores ## 
* Recebe as ações da empresa
* Distribui as ações para as corretoras
* Recebe e pode executar ordens de compra e venda
* Gerencia o valor das ações no mercado

## Corretora ## 
* Recebe as ações da bolsa de valores 
* Mediador entre a bolsa de valores e os clientes
* Disponibiliza as ações para os clientes

## Cliente ## 
* Visualiza e realiza a compra das ações pelo mercado da corretora 

# Especificação | UC001 Disponibiliza as ações para as corretoras #
## Identificação ## 
> UC001 - Disponibiliza as ações para as corretoras
## Função ##  
> Disponibilizar as ações das empresas para as corretoras colocarem em seu marketplace
## Atores ## 
> Bolsa de valores
> Corretora
## Pré-condição ## 
> Receber as ações das empresas
## Pós-condição ## 
>  As corretoras colocam as ações para compra e venda em seu marketplace
## Fluxo Principal
> Bolsa de valores disponibiliza as ações para corretoras
> Corretoras recebem e colocam as ações no marketplace
## Extensões ## 
> Nenhuma
## Inclusões ## 
> Nenhuma
***

# Especificação | UC002 - Recebe as ações da bolsa de valores #
## Identificação ## 
> UC002 - Recebe as ações da bolsa de valores
## Função ##
> Receber as ações da bolsa de valores
## Atores ## 
> Corretora
## Pré-condição ## 
> Bolsa de valores ter disponibilizado as ações 
## Pós-condição ## 
1. Ações são colocadas no marketplace
2. Ações disponíveis para compra 
## Fluxo Principal
1. Sistema recebe as ações
2. Sistema cadastra as ações
3. Ações disponíveis para compra e venda  
## Extensões ## 
> Nenhuma
## Inclusões ## 
> C001 Disponibiliza as ações para as corretoras
***

# Especificação | UC003 - Disponibiliza as ações para compra e venda dos clientes #
## Identificação ## 
> UC003 - Disponibiliza as ações para compra e venda dos clientes
## Função ##
> Disponibilizar as ações para compra e venda para os clientes
## Atores ## 
> Corretoras
> Clientes
> Bolsa de valores
## Pré-condição ## 
> Corretoras receberem as ações da bolsa de valores
## Pós-condição ## 
1. Ações ficam disponíveis no marketplace
## Fluxo Principal
1. Corretoras disponibilizam as ações para os clientes
## Extensões ## 
> Nenhuma
## Inclusões ## 


***

# Especificação | UC004 - Cria ordem de compra e venda #
## Identificação ## 
> UC004 - Cria ordem de compra e venda
## Função ##
> Criar ordem de compra e venda
## Atores ## 
> Corretoras
> Clientes
> Bolsa de valores
## Pré-condição ## 
> Ações estarem disponíveis para compra e venda
## Pós-condição ## 
1. Após ser comprada ou vendida, gera uma ordem para ser executada pela bolsa de valores
2. Corretora envia essa ordem para bolsa de valores
## Fluxo Principal
1. Cliente seleciona uma ação para ser comprada ou vendida
2. Corretora gera e envia a ordem de compra e venda para bolsa de valores
## Extensões ## 
> Nenhuma
## Inclusões ## 
> UC005 - Envia as ordens para bolsa de valores
> UC006 - Compra e vende as ações 

***

# Especificação | UC004 - Recebe ordem de compra e venda #
## Identificação ## 
> UC004 - Recebe ordem de compra e venda
## Função ##
> Receber ordens de compra e venda
## Atores ## 
> Bolsa de valores(B3)
> Corretoras
> Clientes
## Pré-condição ## 
> Cliente criar uma ordem de compra e venda
> Corretora enviar a ordem para bolsa
## Pós-condição ## 
1. Os clientes criam uma ordem de compra ou venda
2. A corretora envia a ordem para bolsa de valores
3. A bolsa de valores recebe a ordem
4. A bolsa de valores executa ou não a ordem
## Fluxo Principal
1. Cliente cria a ordem 
2. Corretora recebe e envia a ordem para bolsa
3. Bolsa recebe a ordem
4. Bolsa pode executa ou não a ordem
## Extensões ## 
> Nenhuma
## Inclusões ## 
> Nenhuma

***

# Especificação | UC005 - Executa ordem de compra e venda #
## Identificação ## 
> UC005 - Executa ordem de compra e venda 
## Função ##
> Executar ou não ordens de compra e venda
## Atores ## 
> Bolsa de valores(B3)
## Pré-condição ## 
> Receber uma ordem
## Pós-condição ## 
1. Bolsa de valores recebe a ordem de compra e venda
2. Bolsa de valores pode ou não executar a ordem de compra e venda
## Extensões ## 
> Nenhuma
## Inclusões ## 
> Nenhuma
