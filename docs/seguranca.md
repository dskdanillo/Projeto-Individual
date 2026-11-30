# Segurança da aplicação

## Proteções implementadas

- **Senhas protegidas:** armazenadas em formato de hash, não em texto legível; a verificação é feita pelo sistema durante o login.


- **Proteção CSRF:** formulários enviados por POST incluem um token aleatório associado à sessão. O servidor valida o token antes de processar a ação.


- **Acesso por perfil:** páginas de clientes e administradores exigem login e conferem o perfil da conta. Contas inativas não são autenticadas.


- **Sessões:** o identificador da sessão é renovado após o login. O cookie da sessão usa `HttpOnly` e `SameSite=Lax`.


- **Consultas ao banco:** o sistema usa consultas preparadas do PDO para parametrizar dados enviados pelo usuário.


- **Saída HTML:** a função de escape converte caracteres especiais antes de exibir conteúdo em HTML.


- **Recuperação de senha:** solicitações são limitadas por e-mail e IP; esses dados são armazenados como hashes. A senha temporária é aleatória e salva no banco em formato de hash.


