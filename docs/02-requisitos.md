# 2. Requisitos

Este documento é uma primeira lista de trabalho. A equipe deve revisar, esclarecer e priorizar cada requisito antes da implementação.

## Requisitos funcionais iniciais

| ID | Requisito | Prioridade inicial |
|---|---|---|
| RF01 | O sistema deve permitir autenticação de usuários. | Alta |
| RF02 | O sistema deve permitir que um funcionário abra um chamado. | Alta |
| RF03 | O sistema deve gerar um identificador para cada chamado. | Alta |
| RF04 | O funcionário deve consultar seus próprios chamados. | Alta |
| RF05 | O técnico deve visualizar os chamados que pode atender. | Alta |
| RF06 | O técnico ou administrador autorizado deve atribuir um responsável ao chamado. | Alta |
| RF07 | O técnico deve atualizar o status do chamado. | Alta |
| RF08 | O sistema deve manter histórico de alterações relevantes. | Alta |
| RF09 | O administrador deve gerenciar usuários e perfis. | Média |
| RF10 | O administrador deve consultar indicadores básicos. | Média |
| RF11 | O sistema deve permitir categorizar chamados. | Média |
| RF12 | O usuário deve poder adicionar comentários ou informações ao chamado. | Média |

## Requisitos não funcionais iniciais

| ID | Requisito | Como verificar |
|---|---|---|
| RNF01 | Senhas não devem ser armazenadas em texto puro. | Revisão da implementação e configuração de segurança. |
| RNF02 | Endpoints protegidos devem validar autenticação e permissão. | Testes com usuários de perfis diferentes. |
| RNF03 | A aplicação deve validar dados recebidos. | Testes com entradas válidas e inválidas. |
| RNF04 | Erros devem retornar respostas compreensíveis e consistentes. | Testes da API. |
| RNF05 | A documentação deve explicar como executar e testar o projeto. | Uma pessoa externa deve conseguir seguir o README. |
| RNF06 | O sistema deve funcionar em navegadores modernos e em telas menores. | Testes manuais responsivos. |

## Perguntas que a equipe precisa responder

- Um funcionário pode editar um chamado depois de enviá-lo?
- Quem pode cancelar um chamado?
- Um técnico pode atender chamados que não foram atribuídos a ele?
- Quais prioridades existirão?
- Quais status existirão e quais transições serão permitidas?
- O funcionário poderá reabrir um chamado concluído?
- Quais dados pessoais realmente precisamos guardar?

## Como escrever um requisito melhor

Evitem frases vagas como “o sistema deve ser rápido” ou “deve ser fácil”.

Prefiram requisitos verificáveis, por exemplo: “Um funcionário autenticado só pode consultar chamados que ele próprio abriu”. Depois, definam um teste que comprove esse comportamento.
