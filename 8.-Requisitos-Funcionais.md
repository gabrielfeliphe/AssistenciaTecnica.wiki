### Entradas
* R.F. 01 - Cadastro de Funcionários: tem como o propósito registrar novos funcionários, aplicando seus níveis de acesso dentro do sistema. Dados necessários: matrícula, senha, função, e-mail. Usuários:  Administrador.
* R.F. 02 - Cadastro de Cliente: tem como propósito cadastrar o cliente na base de dados, para posteriormente no orçamento resgatar as informações. Dados necessários: Nome, CPF,  telefone, e-mail Usuários:  Recepção.

### Processos
* R.F. 03 - Autenticação de usuário: tem como propósito autenticar o acesso ao sistema, verificando se o usuário pode acessá-lo e, caso possa, o direcionando para a página principal de seu perfil de acesso. Dados necessários: matrícula, senha, nível de permissão. Usuários: todos os níveis de usuário.
* R.F. 04 - Recuperar senha: tem como propósito recuperar a senha de acesso sistema de determinado usuário, enviando por e-mail. Dados necessários: matricula, e-mail. Usuários:  Administrador, Recepção, Manutenção, Almoxarife;
* R.F. 05 - Abertura Orçamento: Faz a abertura de um orçamento no sistema, informando os dados do equipamento do cliente, defeitos e vinculando o cadastro do cliente ao equipamento. Dados necessários: Cadastro de cliente, nome do equipamento, modelo ou código, defeito apresentado, garantia, data. Usuários:  Recepção.
* R.F. 06 - Realizar orçamento: Contém a descrição dos serviços prestados pelo técnico de manutenção e peças utilizadas. Dados necessários: orçamento, validade, peças/serviços, valor por peça/serviço, observações. Usuários:  Manutenção
* R.F. 07 - Aprovar Orçamento: Faz a finalização do orçamento do sistema, o permitindo virar uma OS. Dados necessários: orçamento. Usuários:  Recepção.
* R.F. 08 - Rejeitar orçamento: Rejeita o orçamento no sistema. Dados necessários: orçamento. Usuários:  Recepção.
* R.F. 09 - Verificar item no inventário: Permite ao almoxarife verificar os orçamentos aprovados e indicar que as peças necessárias estão disponíveis, liberando a realização da manutenção. Dados necessários: orçamento. Usuários:  Almoxarife.
* R.F. 10 - Consultar Ordens de Serviço: Faz a consulta das ordens de serviço em aberto e permite ao profissional indicar o término do serviço. Dados necessários: Ordens de serviço. Usuários:  Manutenção.
* R.F. 11 - Editar orçamento: Disponível através do “Consultar ordens de serviço”. Caso detectado mais algum problema além dos já orçados no equipamento do cliente, é feita a edição do orçamento colocando a nova avaria do equipamento. Dados necessários:orçamento, validade, peças/serviços, valor por peça/serviço, observações. Usuários:  Manutenção.
* R.F. 12 - Finalizar Ordem de Serviço: Faz a finalização da ordem de serviço após o contato com o cliente e entrega do equipamento, caso não consiga fazer a entrega do equipamento após 90 dias da finalização da manutenção se torna um produto abandonado e finaliza o OS. Dados necessários: Ordem de Serviço, data. Usuários:  Recepção.
* R.F. 13 - Abandono de produto: Disponível através do “Finalizar ordem de serviço”. Muda o status do produto para abandonado. Dados necessários: Data, Ordem de serviço. Usuários:  Recepção.

### Saídas
* R.F. 14 - Consulta  de orçamentos e Ordens de serviço: Consulta contendo todos os orçamentos e ordens de serviço de forma resumida. Dados necessários: valor, cliente, equipamento, data. Usuários:  Administração, Recepção, Manutenção.
* R.F. 15 -Visualização detalhada orçamento ou OS: Faz a consulta da visualização detalhada de orçamentos e ordens de serviço. Dados necessários: Cliente, Equipamento, Data, validade, Observações, peças, valor, garantia. Usuários: Administração, Recepção,Manutenção.