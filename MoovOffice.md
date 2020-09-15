# MoovOffice

Projeto Integrador: 
## Desenvolvimento De Sistemas Orientado A Objetos

Integrantes:
* Eduardo Rocha   	
* Gustavo Moraes
* Jaqueline dos Santos     	
* Luan Santos
Turma B

## Requisitos do Sistema MoovOffice:

### Baseado no caso apresentado e usando a área escolhida, escrever um resumo descritivo da empresa e quais problemas ela está enfrentando atualmente.

**Resposta:** A **Tades ltda**. É uma empresa do ramo de móveis para escritório que, devido aos seus ganhos aumento de vendas de móveis para escritório durante o período de home office por conta da pandemia, conseguiu montar outras 3 filiais além de São Paulo(matriz): Campina Grande, Joinville e Brasília.
Hoje existe um sistema implantado em todas as unidades, todavia, ele não está interconectado e ninguém possui acesso aos códigos-fonte. O que dificulta e impacta diretamente os negócios. O cadastro de produtos, assim como o balanço de vendas só se dá de forma individual e manual (usando planilhas), o que dificulta o trabalho da gerência e possibilita fraudes ou erros.
Da mesma forma que não é possível para um vendedor verificar se existe um produto em estoque em uma outra filial para solicitar uma encomenda, verificar o prazo e afins…
  
### Listar no mínimo 2 tarefas realizadas pelos funcionários de cada área da empresa (retaguarda, vendas e equipe de TI), indicar a frequência da realização da tarefa (quantas vezes por hora, diariamente, semanalmente, mensalmente, etc) e descrever qual o fluxo de trabalho para que a tarefa seja realizada.

**Resposta:**

**Retaguarda:**

**Cadastrar Produto:**

A equipe de retaguarda da MoovOffice adquire matéria-prima e começa a produzir seus primeiros modelos para venda, porém para que os vendedores possam fazê-la, é necessário que a retaguarda os cadastre no sistema da respectiva unidade, com a quantidade, caractéristicas, opções de tamanho, valor... esta atividade é realizada pelo menos 3x ao dia.

**Manter Produto**

A equipe de retaguarda da Tades ltda faz as atualizações no estoque quando uma venda é feita ou produto retorna à loja. Assim como atualiza o preço, descrição e afins. Esse procedimento é feito em média 35 vezes ao dia(unidade).
Vendas

**Consultar produtos**

Os clientes dirigem-se até uma loja física e nela são atendidos por um vendedor. Os vendedores fazem a busca do produto desejado em sistema, verificam a disponibilidade de retirada imediata ou, se for o caso, a encomenda para retirada na loja ou entrega a domicílio.

**Fazer venda**

Encontrado o produto desejado, o vendedor realiza a venda, preenchendo um cadastro do cliente(se não cadastrado) e informando o meio de pagamento no sistema;

**TI**

**Cadastrar Funcionário**

Apenas a equipe de TI, pode inserir ou liberar usuários no sistema. Suas informações são fornecidas pelo RH através o e-mail. Após cadastrado, o funcionário em questão poderá acessar o sistema conforme sua alçada/permissão (leitura, cadastro, alteração...);

**Atendimento técnico**

É solicitado À equipe do TI a correção de BUGS, assim como a resolução de dúvidas. Os funcionários solicitantes entram em contato com a equipe através do telefone ou e-mail.

### Listar os principais problemas enfrentados dentro de cada área da empresa (retaguarda, vendas e equipe de TI);

**Retaguarda:** O cadastro e manutenção de produto se dá de maneira individual, o que dificulta o trabalho quando se trata, por exemplo, de um produto que será disponibilizado em todas as filiais e matriz;

**Vendas:** Não é possível para gerência contabilizar e criar estatísticas baseadas nos produtos vendidos e clientes cadastrados nas unidade no geral, tendo que consultar e extrair os dados de unidade em unidade. E além disso, o controle de vendas se dá através de planilhas, o que torna-se muito propício a erros ou fraudes.
**TI: **Não existe um canal centralizado que reúna todas as suas demandas como a liberação ou cadastro de usuários ou até mesmo a notícia de um BUG.

### Listar os principais produtos OU serviços fornecidos pelo cliente dentro da área escolhida (mínimo de 5 categorias de produtos OU 3 serviços – depende da área escolhida).

* Mesa para computador;
* Armário com chave;
* Cadeira giratória;
* Mesa de reunião;
* Cadeira comum(recepção).

### Como um sistema web rodando em um ambiente centralizado pode auxiliar no crescimento da empresa (implantação de novas filiais em diversas cidades)?

**Resposta:** 

O sistema centralizado dá um panorama geral do desempenho em números da Tades em seu âmbito geral ou em determinada filial. Tendo acesso a esses dados, poderá ser feito um estudo para a melhor colocação da empresa no mercado dos móveis para escritório e por conseguinte, também possibilitará a criação de novas filiais para a sua expansão. 
Outra vantagem ao adotar o sistema é a “padronização” de todos os departamentos da empresa, inclusive das filiais. Vendo todos os setores de sua empresa, com informações padronizadas, ficará muito mais fácil para gerir o negócio.

### Identificar e listar as principais funcionalidades que deverão ser desenvolvidas para resolver os problemas da empresa e indicar a qual área ou pessoa da empresa será beneficiada. Indicar também quem será o usuário da funcionalidade.

**Resposta:**

**Extração de relatórios unificados** - Funcionalidade que poderá mostrar dados de todas unidades ou por unidade. Quem poderá se beneficiar desta funcionalidade será a equipe de retaguarda (marketing) e a gerência vendas. Uma vez que elas poderão tomar medidas para aumento dos números, como propagandas direcionadas ou capacitar melhor os vendedores, dentre outros.

**Unificação do cadastro dos produtos** - A equipe de retaguarda não precisará fazer registro de um produto que já foi cadastrado no sistema, caso exista a disponibilidade do produto nessa dada filial, bastando apenas informar a atualização do estoque do produto.

**Registro de vendas e abate no estoque**: Os registros das vendas e o abate no estoque era realizado através de planilhas(o que não fornecia credibilidade e era altamente suscetível a fraude) e cada unidade gerava uma planilha, que era unida com as demais unidades para gerar o montante de vendas. 
Com a implementação de um sistema de vendas unificado, o vendedor faz a venda de um produto em sua respectiva unidade, e sua venda já é registrada e o sistema irá abater essa quantidade de produto no estoque. Com essa funcionalidade a equipe de vendas é beneficiada(gerência, vendedor) a equipe de retaguarda. 

**Realizar encomendas**: Caso haja demanda de um produto que não está disponível em estoque, será possível verificar se ele existe em alguma unidade próxima e seu prazo e, se for necessário, e o cliente concordar, será possível encomendar sua entrega caso haja disponibilidade da unidade desejada.
	
**Gestão de Acessos**: Será possível registrar um funcionário e determinar em qual unidade ele estará autorizado a operar e seu nível de permissão(registro, consulta, dentre outros).

### A partir das funcionalidades identificadas, listar as quatro funcionalidades mais prioritárias, classificando com o valor “1” a mais prioritária, “2” com a segunda mais prioritária, e assim por diante. Justificar o motivo da classificação.

**Resposta:**

 **Extração de relatórios unificados** - 2: É imprescindível para o crescimento organizado e expoente da organização. Pois a partir destes levantamentos, as equipes, de forma multidisciplinar poderão tomar ações efetivas.

**Unificação do cadastro dos produtos** - 3 : Com o crescimento da demanda do mercado, é imprescindível a agilidade no cadastro de novos produtos, sem precisar ter um trabalho manual pelo responsável em cada unidade em registrar um produto.

**Registro de vendas e abate no estoque** - 1: O modelo do registro de vendas era extremamente fraco. Com esse modelo será possível realizar automaticamente o registro da venda, que irá atualizar o estoque dos produtos vendidos e também irá compor o relatório de venda

**Gestão de Acesso**s - 4: Com esse modelo que irá interligar as filiais da Tades, é necessário que os colabores que são pertinentes a sua alçada e unidade.

### Quais são as vantagens que o sistema irá trazer para a área de produtos/serviços (retaguarda)?

**Resposta:**

Uma melhor organização e controle no cadastramento dos produtos de todas as filiais. O processo se tornará mais prático e fácil. Assim como será possível um melhor direcionamento estratégico do marketing da empresa, já que será possível gerar relatórios geral das filiais ou de forma individual.

 ### Quais são as vantagens que o sistema irá trazer para a área de vendas?

**Resposta:** 
Agilidade, precisão, e facilidade no gerenciamento de relatórios de produtos e das vendas, realizada por todas as filiais e de forma individual. Além disso será reduzida a possibilidade de fraudes ou erros nos cálculos cujo método de extrair dados diretamente do banco de dados e juntar aos dados das demais filiais estava suscetível.

 ### Quais são as vantagens que o sistema irá trazer para a área de TI?

**Resposta:**
Atualmente a área de TI realiza as solicitações (como por exemplo o cadastro de funcionários) através de um pedido por e-mail. O que pode abrir espaço para uma comunicação não efetiva. Então o sistema pode ajudar a centralizar e organizar as demandas que são feitas.

 ### Quais são as vantagens que o sistema irá trazer para os gerentes globais ?

**Resposta:**
Através dos recursos de relatórios online, irá agilizar a tomada de decisões pelos gerentes globais.Que poderão tomar medidas efetivas com base nos dados para alavancar e impulsionar o negócio.




