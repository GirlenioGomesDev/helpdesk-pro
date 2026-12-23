# 4. Regras de negócio

As regras abaixo são hipóteses para discussão, não decisões fechadas.

1. Todo chamado deve possuir um identificador único.
2. Todo chamado deve estar associado ao usuário que o abriu.
3. Todo chamado deve possuir título, descrição, categoria, prioridade e status.
4. Um chamado novo começa com status inicial definido pela equipe.
5. Apenas perfis autorizados podem atribuir um técnico.
6. Toda mudança importante de status deve gerar histórico.
7. Um funcionário só pode visualizar os chamados permitidos ao seu perfil.
8. Um chamado concluído não deve ser alterado livremente; a política de reabertura precisa ser definida.
9. A prioridade deve usar um conjunto controlado de valores, não texto livre.
10. A API deve validar as regras mesmo que a interface já tenha validações.

## Decisões pendentes

- Lista oficial de status.
- Lista oficial de prioridades.
- Quem pode cancelar e reabrir.
- Se comentários podem ser editados ou excluídos.
- Se um chamado pode ter mais de um técnico.
- Se anexos farão parte do MVP.
- Como tratar chamados sem responsável.

Registrem cada decisão em `08-registro-de-decisoes.md`, incluindo o motivo.
