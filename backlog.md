### Priorização Backlog
 
A priorização do dos requisitos foi realizado por meio da aplicação do método MoSCoW. Este método é uma técnica que tem por objetivo encontrar um entendimento em comum entre as partes interessadas sobre a importância que elas atribuem a cada requisito.

- Must Have (Tenho que fazer): São itens essenciais para o projeto.

- Should Have (Devo fazer): São itens críticos para o projeto.

- Could Have (Poderia fazer): São itens desejáveis para o projeto.

- Would Have (Não vou fazer): São itens que podem ser incluídos no projeto.


#### A versão inicial do backlog, levantada por meio de técnicas de elicitação encontra-se abaixo:


'#' | Descrição | Ator | Detalhamento|Priorização
---|----------|-------|---------------|--------------
1 | Cadastrar Enfermeiro | Administrador | Cadastrar enfermeiro que possui vinculo com a clinica (Dados pessoais) e que estara vinculado a pelo menos 1 idoso| Should Have
2 | Cadastrar Idoso | Administrador | Cadastrar Idoso (Dados Pessoais + Pulseiro com QR code + restrições ou observações existentes)|Must Have
3 | Cadastrar Receita | Administrador | Cadastrar receituário médico sempre que houver alterações (Horário e Medicações) será controlada por meio de vigência e estará vinculada ao idoso| Must Have
4 | Cadastrar Medicação | Administrador | Cadastrar medicação (Dados e quantidades) estará vinculada à receita|Must Have
5 | Gerar Ficha de acompanhamento do Idoso | Sistema | Cada Idoso estará vinculado a uma ficha de acompanhamento que será composta por observações realizadas pelo enfermeiro acompanhante do idoso e realizara a descrição de atividades relacionadas a medicação.| Should Have
6 | Notificar Enfermeiro | Maquina/Sistema | Enviar Notificação para enfermeiro sobre medicação disponível para entrega ao idoso, caso o idoso possua alguma restrição o enfermeiro será informado no momento da notificação.|Must Have
7 | Realizar Leitura de QR code | Sistema | Validar entrega de medicamento por meio do vinculamento do QR code da embalagem da medicação que ao sistema realizar a leitura abrirá a ficha do paciente permitindo que o mesmo adicione alguma observação caso exista e para que seja possivel fechar a notificação o enfermeiro deve finalizar realizando a leitura do QR code presente na pulseira do idoso| should Have
8 | Cadastrar Familiar | Familiar | Cadastrar familiar para que seja possivel acompanhar o andamento do idoso na casa (Dados Pessoais) Estará vinculado a um ou mais idosos| Should Have
9 | Notificar Familiar sobre entrega de medição diária | Sistema | Notificar Familiar sempre que ocorrer o horario da medicação, bem como se ela foi ou não entregue ao idoso e se ocorreu alguma observação|Should Have
10 | Notificar Famliar sobre Medicação | Sistema | Realizar verificação diária (Realizar cálculo) para que seja possivel notificar o familiar quando a medicação estiver se esgotando com antecedência para que não afete a dosagem diária do idoso|Should Have
11 | Emitir Relatórios Diários, Semanais e Mensais | Sistema | Gerar relatórios Diários, Semanais e Mensais para que seja possivel ser solicitado pelo familiar na aba de acompanhamento| Could Have
12 | Emitir requisição de Medicação | Sistema | Emitir em tempo real as requisições para liberação de medicação de acordo com horários e dosagem do idoso vinculado a um enfermeiro| Must Have
12 | Receber requisições de liberação da medicação | Máquina | Receber notificação e liberar embalagem com QR code contendo a medicação requisitada| Must Have