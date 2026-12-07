# CoordRelayWeb

Ferramenta computacional para coordenar dispositivos de proteção para reduzir falhas de operação e garantir um sistema elétrico de potência mais confiável. O trabalho foi desenvolvido na linguagem *python*. A principal biblioteca para o nosso estudo é o *pandapower* desenvolvida por pesquisadores alemães da Universidade de Kassel, para calcular fluxo de potência e curto-circuito com alto grau de automação. Sua modelagem elétrica permite incluir linhas, *ZIP-loads*, chaves, *shunts* e transformadores, sendo relativamente rápido. O *pandapower* é instalado dentro do Ambiente de Desenvolvimento Integrado, sem a necessidade de usar qualquer *plugin* ou arquivo *DLL*. Um algoritmo para cálculo de curto-circuito intermediário foi desenvolvido pelos autores, uma vez que originalmente apenas falhas aplicadas nos barramento são realizadas pelo *pandapower*. A ferramenta em questão foi criada pela graduanda [Michele Rosa Guedes](https://busca-cv-lattes.cnpq.br/curriculo/8008223470445241), durante o projeto de Iniciação Científica, sob orientação do Prof. Dr. [Wellington Maycon Santos Bernardes](https://busca-cv-lattes.cnpq.br/curriculo/8631549983581675) (Universidade Federal de Uberlândia).

                        
## Descrição dos parâmetros da planilha sistema elétrico

A seguir, são apresentados os parâmetros utilizados para a modelagem dos componentes do sistema elétrico, juntamente com suas respectivas descrições.

### 1. Gerador – *Slack*

| Parâmetro | Descrição |
|---|---|
| `bus` | Número da barra onde o gerador *slack* está conectado. |
| `vm_pu` | Tensão do gerador em pu. |
| `va_degree` | Ângulo da tensão em graus. |
| `s_sc_max_mva` | Potência aparente máxima de curto-circuito para calcular a impedância interna do gerador *slack* nos cálculos de curto-circuito. |
| `s_sc_min_mva` | Potência aparente mínima de curto-circuito para calcular a impedância interna do gerador *slack* nos cálculos de curto-circuito. |
| `rx_max` | Relação R/X máxima para calcular a impedância interna do gerador *slack*. |
| `rx_min` | Relação R/X mínima para calcular a impedância interna do gerador *slack*. |
| `r0x0_max` | Relação R/X máxima para calcular a impedância interna de sequência zero do gerador *slack*. |
| `x0x_max` | Relação X0/X máxima para calcular a impedância interna de sequência zero do gerador *slack*. |

### 2. Barras

| Parâmetro | Descrição |
|---|---|
| `bus` | Nome da barra. |
| `vn_kv` | Tensão nominal da barra em kV. |
| `zone` | Definir como *`None`* para cada barra, pois não foi adotado para este projeto. |
| `in_service` | Informa se a barra está ou não em operação. Adote *`True`* caso esteja em operação e *`False`* caso contrário. |
| `type` | Referente ao tipo de barra. Adote `b` para todas as barras. |

### 3. Linhas

| Parâmetro | Descrição |
|---|---|
| `from_bus` | Barra DE. |
| `to_bus` | Barra PARA. |
| `length_km` | Comprimento da linha em km. |
| `r_ohm_per_km` | Resistência da linha em Ω/km. |
| `x_ohm_per_km` | Reatância da linha em Ω/km. |
| `c_nf_per_km` | Capacitância da linha em nF/km. |
| `g_us_per_km` | Condutância dielétrica em µS/km. |
| `max_i_ka` | Corrente térmica máxima em kA. |
| `in_service` | Informa se a linha está ou não em operação. Adote *`True`* caso esteja em operação e *`False`* caso contrário. |
| `r0_ohm_per_km` | Resistência da linha de sequência zero em Ω/km. |
| `x0_ohm_per_km` | Reatância da linha de sequência zero em Ω/km. |
| `c0_nf_per_km` | Capacitância da linha de sequência zero em nF/km. |

### 4. Cargas

| Parâmetro | Descrição |
|---|---|
| `bus` | Número do barramento ao qual a carga está conectada. |
| `p_mw` | Potência ativa da carga em MW. |
| `q_mvar` | Potência reativa da carga em MVAr. |

### 5. Transformadores

| Parâmetro | Descrição |
|---|---|
| `name` | Nome do transformador. |
| `hv_bus` | Número do barramento do lado de alta tensão. |
| `lv_bus` | Número do barramento do lado de baixa tensão. |
| `sn_mva` | Potência aparente nominal em MVA. |
| `vn_hv_kv` | Tensão do lado de alta tensão em kV. |
| `vn_lv_kv` | Tensão do lado de baixa tensão em kV. |
| `vk_percent` | Tensão relativa de curto-circuito. |
| `vkr_percent` | Parte real da tensão relativa de curto-circuito. |
| `i0_percent` | Perdas de malha aberta em porcentagem da corrente nominal. |
| `pfe_kw` | Perdas no ferro em kW. |
| `in_service` | Informa se o transformador está ou não em operação. Adote *`True`* caso esteja em operação e *`False`* caso contrário. |
| `vk0_percent` | Tensão de curto-circuito relativa de sequência zero. |
| `vkr0_percent` | Parte real da tensão de curto-circuito relativa de sequência zero. |
| `mag0_percent` | Impedância de magnetização de sequência zero. |
| `mag0_rx` | Relação R/X de ampliação de sequência zero. |
| `si0_hv_partial` | Distribuição das impedâncias de fuga de sequência zero para o lado de alta tensão. |

### 6. *Shunt*

| Parâmetro | Descrição |
|---|---|
| `bus` | Número da barra em que o elemento *shunt* será conectado. |
| `name` | Nome do elemento *shunt*. |
| `q_mvar` | Susceptância do elemento *shunt* em MVAr. |
| `p_mw` | Potência ativa do elemento *shunt* em MW. |
| `vn_kv` | Tensão nominal do elemento *shunt* em kV. |
| `step` | Passo do shunt com o qual os valores de potência são multiplicados. |
| `max_step` | Passo máximo do *shunt* com o qual os valores de potência são multiplicados. |
| `in_service` | Informa se o elemento está ou não em operação. Adote *`True`* caso esteja em operação e *`False`* caso contrário. |

  
</table>


## Instruções para preenchimento da planilha de pares de relés

Nessa planilha deve ser atribuído o valor 9997 aos relés conectados diretamente à carga.

NC representa o número do circuito e deve ser atribuído onde existe mais de uma carga.


<div align="center">
  <img width="425" height="351" alt="image" src="https://github.com/user-attachments/assets/6f591bc6-bc12-4b7e-b714-e38def35682b" />

  <p><strong>Figura 1 – Sistema elétrico com 11 barras – Estudo de Caso.</strong></p>
</div>

### Exemplo ilustrativo de disposição dos relés de proteção

| DE | PARA | NC | NOME |
|---:|---:|---:|:---|
| 1 | 2 | 1 | R1 |
| 2 | 3 | 1 | R2 |
| 3 | 4 | 1 | R3 |
| 3 | 5 | 1 | R4 |
| 4 | 9997 | 1 | R5 |
| 4 | 9997 | 2 | R6 |
| 4 | 9997 | 3 | R7 |
| 5 | 9997 | 1 | R8 |
| 5 | 9997 | 2 | R9 |
| 2 | 6 | 1 | R10 |
| 6 | 9997 | 1 | R11 |
| 6 | 7 | 2 | R12 |
| 7 | 8 | 1 | R13 |
| 7 | 9 | 1 | R14 |
| 8 | 10 | 1 | R15 |
| 8 | 11 | 1 | R16 |
| 9 | 9997 | 1 | R17 |
| 10 | 9997 | 1 | R18 |
| 11 | 9997 | 1 | R19 |

## Licenciamento e solicitação de acesso

O código-fonte desenvolvido para este projeto possui registro junto ao Instituto Nacional da Propriedade Industrial (INPI). Dessa forma, visando ao controle de utilização e à preservação dos direitos de propriedade intelectual, o acesso ao repositório é restrito.

Os interessados em acessar o código-fonte do aplicativo deverão preencher o formulário de [solicitação de acesso](https://docs.google.com/forms/d/e/1FAIpQLSdrrCgJaEivxRBRRg_1RJ55ahYz3Jgj8fD7gzHMMqVR3swswQ/viewform?usp=publish-editor), sujeito à análise e autorização dos responsáveis pelo projeto, estando o acesso condicionado à análise e à autorização dos responsáveis pelo projeto.

A disponibilização do código está condicionada à autorização prévia, não sendo permitida sua utilização, reprodução ou distribuição sem a devida permissão.

## Publicação Científica
A primeira versão do CoordRelayWebFoi apresentada no congresso internacional _XIV Latin American Congress on Electricity, Generation and Transmission- CLAGTEE 2022_ na cidade de Rio de Janeiro - RJ entre 29 de Novembro de 2022 a 01 de Dezembro de 2022, demonstrando assim, o potencial da ferramenta para o setor de energia elétrica nacional.

GUEDES, M. R.; JUNIOR, J. C. dos; BERNARDES, W. M. S. _Calculating protection devices
parameters by using open-source PandaPower software. In: THE XIV LATIN-AMERICAN
CONGRESS ON ELECTRICITY GENERATION AND TRANSMISSION-CLAGTEE2022_,
14., 2022, Rio de Janeiro - RJ. Anais eletrônicos... Guaratinguetá- SP: UNESP, 2022. p. 1-8.

## Agradecimentos
O presente trabalho foi realizado com apoio da Fundação de Amparo à Pesquisa do Estado de Minas Gerais (FAPEMIG) (Demanda Universal, APQ-2176-22, APQ-04929-22, APQ-00058-25), Conselho Nacional de Desenvolvimento Científico e Tecnológico (CNPq) (406881/2022-7, 421740/2025-6, e Processo n. SEI 23117.014956/2021-10), e do Programa de Pós-Graduação em Engenharia Elétrica (PPGEELT) da Faculdade de Engenharia Elétrica
(FEELT).
