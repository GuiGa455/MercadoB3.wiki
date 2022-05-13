# **Diagrama de casos de uso Mercado de Ações** # 

![](https://cdn.discordapp.com/attachments/885689965147746335/973945060137791538/unknown.png)

# **Processos dos Atores** #  

## Empresas ## 
* Detentora das ações
* Disponibiliza as ações para bolsa de valores

## Bolsa de valores ## 
* Recebe as ações da empresa
* Disponibiliza as ações para corretoras
* Recebe e pode executar ordens de compra e venda
* Gerencia o valor das ações no mercado

## Corretora ## 
* Recebe as ações da bolsa de valores 

## Cliente ## 
* Visualiza e realiza a compra das ações pelo mercado da corretora 

# Especificação | UC001 Colocar ações na bolsa de valores #
## Identificação ## 
> UC001 - Colocar ações na bolsa de valores
## Função ##  
> Empresa coloca suas ações dentro da bolsa de valores
## Atores ## 
> Empresa
## Pré-condição ## 
> Ter ações para colocar na bolsa
## Pós-condição ## 
>  As ações entram na bolsa de valores 
## Fluxo Principal
> 
## Extensões ## 
> Nenhuma
## Inclusões ## 

***

# Especificação | UC002 - Recebe as ações das empresas #
## Identificação ## 
> UC002 - Recebe as ações das empresas
## Função ##
> Receber as ações das empresas
## Atores ## 
> Bolsa de valores(B3)
## Pré-condição ## 
> Empresa registrar as ações na bolsa de valores
## Pós-condição ## 
1. Ações registra com sucesso
2. Ações disponíveis para compra 
## Fluxo Principal
1. Sistema recebe as ações
2. Sistema cadastra as ações
3. Ações disponíveis para compra e venda  
## Extensões ## 
> Nenhuma
## Inclusões ## 
> Nenhuma

***

# Especificação | UC003 - Coloca as cotas de ações disponíveis para corretora #
## Identificação ## 
> UC003 - Coloca as cotas de ações disponíveis para corretora
## Função ##
> Colocar as ações nas corretora para venda
## Atores ## 
> Bolsa de valores(B3)
> Corretoras
## Pré-condição ## 
> As ações estarem cadastradas na bolsa de valores
## Pós-condição ## 
1. Ações estarem disponíveis para compra
2. Ações entram no marketplace da corretora 
## Fluxo Principal
1. Bolsa de valores disponibiliza as ações paras corretoras
2. Corretoras recebem as ações 
3. Corretoras colocam as ações disponíveis para seus clientes em seu marketplace
## Extensões ## 
> Nenhuma
## Inclusões ## 
> Nenhuma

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
