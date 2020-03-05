Dúvidas referentes ao [estado atual](https://github.com/geru-br/keyloop/tree/3a2da5ba0a94795aba3f89ec4a0ad453236feaf1) da branch development e pontos levantados para uniformizar as implementações adicionadas pelos PRs [#6](https://github.com/geru-br/keyloop/pull/6) e [#11](https://github.com/geru-br/keyloop/pull/11). Tais questões são fundamentais para entregarmos a estória [MERCHANTS-10](https://geruteam.atlassian.net/browse/MERCHANTS-10).

## Questões

**1.** Endpont PUT `/identities/{id}` tem um schema muito parecido com os POST `/identities`. Como melhorar isso?
> Pesquisar como alterar dinamicamente os atributos `username` e `password` para alterar a obrigatoriedade. Caso não seja possível, utilizar herança para concentrar atributos comuns em um 'BaseSchema'.

**2.** Precisamos de um GET /identities (lista identidades cadastradas)?
> Não.

**3.** Permissões foram simplificadas como um atributo do tipo lista dentro do `Identity`. Como podemos melhorar essa abstração?
> Por enquanto deixaremos assim.

**4.** Endpoint POST `/auth-session` deve ter nível de detalhe do identity? (ver teste test_post_auth_session_calls_registered_identity_source)
> Ótima maneira de representação. Já está seguindo o padrão jsonapi e deve ser replicado para dos os outros endpoints

**5.** Iremos persistir a criação de auth-session? O POST `/auth-session` deve retornar um 'id' do cookie de sessão? Isso é importante, pois utilizaremos esse mesmo 'id' para fazer um GET /auth-session/{id}
> Não. Vamos retornar o cookie setado pelo pyramid como `id` do response. No endpoint GET `/auth-session/{id}` ele deve ser capaz de recuperar o Identity dado o request. No futuro, talvez devemos retornar um JWT do cookie setado na sessão ao invés do cookie, mas por enquanto vamos simplificar.

> _TODO:_ entender como funciona o [unauthenticated_userid](https://docs.pylonsproject.org/projects/pyramid/en/latest/api/authentication.html#pyramid.authentication.AuthTktAuthenticationPolicy.authenticated_userid) do pyramid security para utilizá-lo nesse endpoint. Devemos conseguir recuperar o `username` de um Identity dado um request (veja [este exemplo](https://github.com/geru-br/geru-loans-request/blob/qa/tropicalista/__init__.py#L52) de utilização no loans-request).

**6.** Teremos REALMS dinâmicos?
> Por enquanto não vamos nos preocupar com isso. Futuramente o keyloop terá uma única tabela **Realm** para persistir os reinos.

**7.** Porque ter um playground no GIP? O do keyloop já não é o suficiente?
> O GIP precisa de um playground, pois o do keyloop não possui os detalhes da tabela 'User' (geru-loans-request) à qual ele se plugará.

**8.** Porque ter um pacote 'ext' no keyloop? Utilização para o playground?
> Ele é utilizado pelo playground, mas também conterá toda a implementação funcional do GIP. O GIP é a infraestrutura onde instalaremos o keyloop. Ele terá terraform, manifestos do kubernetes, etc... O ext.pyramid do keyloop vai ter uma implementação funcional do GIP.

**9.** MERCHANTS-14: Criar endpoints de gerenciamento das permissões de usuário. Faremos um CRUD das permissões utilizando um modelo parecido com o que o GG fez?
> Sim. Como mencionado anteriormente o keyloop terá uma única tabela para armazenar os reinos e os modelos de permissão, roles, identity deverão ser implementados no no pacote **ext** do keyloop.

**10.** MERCHANTS-16: Gerenciamento de reinos (CRUD). No MVP, os REALMS não serão fixos?
> Por enquanto não precisaremos nos preocupar com isso. Deletar essa subtask

## FUTURO:
Inserir atributo 'token' no Identity que exigirá o recebimento de um token válido para finalizar a criação do identity.

## TODO:
* Padronizar views para utilizar atributo `validated` disponível no request. Ex: GET `/identities/{id}` não está pegando o 'id' dessa forma. Corrigir esta view e revisar as demais
* Adicionar response schema 204 para o DELETE /identities/id e validar no jsonapi qual o padrão desse código (responde body vazio, etc...)
* Revisar o response schema do PUT `/identities/{id}`
* POST `/auth-session` deve utilizar schemas para validar PATH e BODY (validate_realm_and_id e validate_login)
* Remover assertions duplicados de `status_code` dos testes
* Adicionar atributo `uuid` ao AuthSession e corrigir testes para que contenham o 'id' na resposta do auth-session. Revisar os demais endponts para garantir este padrão
* Melhorar view GET `/auth-session/{id}` para recurerar o Identity dado um request com cookie setado. Verificar [exemplo](https://github.com/geru-br/geru-loans-request/blob/qa/tropicalista/__init__.py#L52) de utilização no loans-request e aplicá-lo nesta view. Devemos conseguir recuperar o `username` de um Identity dado um request.
