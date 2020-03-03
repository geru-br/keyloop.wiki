/PUT identities/id tem um schema muito parecido com required=True
    - Pesquisar como alterar dinamicamente se o atributo é obrigatório ou não.
    Caso não seja possível, utilizar herança para concentrar atributos comuns em um 'BaseSchema'

Precisamos de um GET /identities (lista identidades cadastradas)?
    Não

Permissões foram simplificadas como um atributo do tipo lista dentro do identity. Como podemos melhorar essa abstração?
    Podemos deixar assim

POST /auth-session deve ter nível de detalhe do identity? (ver teste test_post_auth_session_calls_registered_identity_source)
    Ótima maneira de representação

Iremos persistir a criação de auth-session? O POS /auth-session deve retornar um 'id' do cookie de sessão?
Isso é importante, pois utilizaremos esse mesmo 'id' para fazer um GET /auth-session/{id}
    Vamos retornar o cookie setado pelo pyramid. No futuro, talvez retorne um JWT do cookie setado na sessão.

    TODO: adicionar chamada 'unauthenticated_userid' para recuperar o username e o identity de maneira correta

    Entender como funciona o 'unauthenticated_userid' do pyramid security. Talvez, o authentication policy sabe buscar no request
    o que o remember setou.

Faz sentido o 'id' da chamada GET /auth-session/{id} ser o 'id' do identity?
    Não precisaremos persistir o id do auth-session

Teremos REALMS dinâmicos?
    Por enquanto não vamos nos preocupar com isso

    Ideia para futuro: teremos uma tabela de reinos. O keyloop terá uma única tabela (reinos)

MERCHANTS-16: Gerenciamento de reinos (CRUD). No MVP, os REALMS não serão fixos?
    Por enquanto não precisaremos nos preocupar com isso. Deletar essa subtask

MERCHANTS-14: Criar endpoint de gerenciamento das permissões de usuário
    Faremos um CRUD das permissões utilizando um modelo parecido com o que o GG fez?

Porque ter um playground no GIP? O do keyloop já não é o suficiente?
    O GIP precisa de um playground, pois o playground do keyloop não possui os detalhes da tabela 'User' (geru-loans-request) à qual ele se plugará

Porque ter um pacote 'ext' no keyloop? Utilização para o playground?
    Ele é utilizado pelo playground, mas também conterá toda a implementação funcional do GIP.
    
    O GIP é a infraestrutura onde instalaremos o keyloop. Ele terá terraform, manifestos do kubernetes, etc...
    O ext.pyramid do keyloop vai ter uma implementação funcional do GIP.

FUTURO:
    - Inserir atributo 'token' no Identity que exigirá o recebimento de um token válido para finalizar a criação.

==============
TODO:
    - GET /identities/id pega i 'id' do validated
    - Adicionar response schema 204 para o DELETE /identities/id e validar no jsonapi qual o padrão desse código (responde body vazio, etc...)
    - Revisar o response schema do PUT /identities/id
    - POST /auth-session deve utilizar schemas para validar PATH e BODY (validate_realm_and_id e validate_login)
    - Remover status_code/assertions dos testes
    - Adicionar atributo 'uuid' ao AuthSession e corrigir testes para que contenham o 'id' na resposta do auth-session
