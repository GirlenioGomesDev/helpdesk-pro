# 3. Perfis e permissões

A proposta inicial tem três perfis. A equipe deve validar se esses papéis fazem sentido para o público escolhido.

## Funcionário

Objetivo: solicitar suporte e acompanhar as próprias solicitações.

Permissões propostas:
- abrir chamado;
- consultar os próprios chamados;
- acompanhar status e histórico;
- acrescentar informações, conforme as regras definidas.

## Técnico

Objetivo: resolver solicitações de suporte.

Permissões propostas:
- consultar chamados atribuídos a si;
- atualizar o andamento;
- registrar diagnóstico e solução;
- adicionar comentários técnicos;
- concluir atendimento, conforme as regras.

## Administrador

Objetivo: administrar a operação.

Permissões propostas:
- consultar todos os chamados;
- gerenciar usuários e perfis;
- atribuir responsáveis;
- administrar categorias;
- consultar indicadores.

## Cuidados importantes

- Esconder um botão na interface não é segurança suficiente.
- A API também precisa validar se o usuário pode executar a ação.
- Um usuário não deve conseguir alterar o identificador de outro usuário na requisição para acessar dados alheios.
- O perfil e as permissões devem ser definidos no backend, não confiados ao navegador.

## Atividade da equipe

Criem uma matriz final de permissões antes da implementação. Para cada ação, indiquem se Funcionário, Técnico e Administrador podem executá-la.
