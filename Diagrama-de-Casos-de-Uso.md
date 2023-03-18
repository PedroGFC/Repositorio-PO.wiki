# **Time iPark**

Alcir Canella Filho - 42146534

Felipe Nakandakari dos Santos - 42104701

Pedro Gomes de Farias Catarino – 42105951



## **Diagrama de Casos de Uso**

Abaixo está o diagrama de casos de uso da empresa iPark. Foram incluídos casos de uso externos de suma importância para o funcionamento do sistema (em verde). Mais abaixo, serão detalhados os atores e os casos de uso internos (em amarelo) do sistema iPark. 



**Figura 1: Diagrama de Casos de Uso do sistema iPark**

 
![image](https://user-images.githubusercontent.com/93062937/226137219-260f91ee-94b9-46e0-81e9-5ecadbf60bf1.png)





## Atores:

**Locador:**

Podendo ser pessoa física ou jurídica, é quem vai se cadastrar no aplicativo com o intuito de oferecer vagas para carros. No quadro acima, o locador irá interagir com os casos de uso Cadastro / Login e com a postagem de vagas, tendo acesso a esta última após efetuar o cadastro e subsequentemente o login.

**Locatário:**

Podendo ser também pessoa física ou jurídica, é quem interage com o sistema com o intuito de alugar vagas para veículos automotores. Esta última opção tem como dependência o cadastro e o login no sistema


## **Casos de Uso:**

**Cadastro/Login:** A partir de uma análise de dados informados ao sistema, o locador/locatário poderá logar e publicar/buscar vagas de automóveis;

**Postar Vaga:** Tendo feito um cadastro e tendo suas informações validadas, o locador poderá cadastrar vagas para locação, validando o endereço a partir de comunicação com API dos correios;

**Buscar / Alugar Vaga:** Tendo se cadastrado e logado no aplicativo, o locatário poderá acessar uma interface gráfica que possui o mapa do Google Maps embarcado, tendo acesso a vagas via barra de pesquisa ou clicando diretamente em ícones de vagas disponíveis no mapa. Ao fazer a reserva da vaga, a administradora de cartão de crédito validará o pagamento, e o mesmo será enviado ao sistema bancário.
