# **Diagrama de casos de uso - Corretoras** # 
![](https://cdn.discordapp.com/attachments/882023342004133919/981671414228738088/Caso_uso_corretora.drawio.png)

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

# Especificação | UC005 - Envia ordem de compra e venda #
## Identificação ## 
> UC004 - Envia ordem de compra e venda
## Função ##
> Enviar as ordens de compra e venda para bolsa de valores 
## Atores ## 
> Bolsa de valores(B3)
> Corretoras

## Pré-condição ## 
> Cliente comprar ou vender uma ação 
## Pós-condição ## 
1. Criar a ordem de compra e venda
2. Envia a ordem para bolsa de valores
## Fluxo Principal
1. Envia a ordem para bolsa de valores
## Extensões ## 
> Nenhuma
## Inclusões ## 
> UC004 Cria ordem de compra e venda

***

# Especificação | UC006 - Compra e vende as ações pela corretora #
## Identificação ## 
> UC006 - Compra e vende as ações pela corretora
## Função ##
> Compra e vender a ações 
## Atores ## 
> Clientes
## Pré-condição ## 
> Ter ações disponíveis no marketplaceda da corretora
## Pós-condição ## 
1. Cliente compra ou vende uma ação
2. Gera a ordem de compra e venda
## Extensões ## 
> Nenhuma
## Inclusões ## 
> UC004 - Cria ordem de compra e venda 

***

# Especificação | UC007 - Visualizar as ações da corretora #
## Identificação ## 
> UC007 - Visualizar as ações da corretora
## Função ##
> Visualizar as ações disponibilizadas pela corretora
## Atores ## 
> Clientes
## Pré-condição ## 
> Ter ações disponíveis no marketplaceda da corretora
## Pós-condição ## 
1. Cliente entra no marketplaceda para ver as ações disponíveis  
## Extensões ## 
> Nenhuma
## Inclusões ## 
> Nenhuma
