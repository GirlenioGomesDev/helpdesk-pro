# 5. Fluxos principais

Descrevam e desenhem os fluxos antes de construir as telas.

## Fluxo A — Abrir chamado

1. Funcionário acessa a plataforma.
2. Realiza autenticação.
3. Abre a área de novo chamado.
4. Preenche os campos obrigatórios.
5. Envia a solicitação.
6. O sistema valida as informações.
7. O chamado é registrado e recebe um identificador.
8. O funcionário visualiza a confirmação e pode acompanhar o chamado.

Perguntas: quais campos são obrigatórios? O que acontece se a API estiver indisponível? Como evitar envio duplicado?

## Fluxo B — Atender chamado

1. Técnico autentica-se.
2. Consulta os chamados disponíveis ou atribuídos.
3. Abre um chamado.
4. Registra o diagnóstico.
5. Atualiza o status conforme as regras.
6. Registra a solução.
7. Conclui o atendimento.
8. O histórico fica disponível para consulta.

## Fluxo C — Administrar chamados

1. Administrador autentica-se.
2. Consulta a visão geral.
3. Filtra chamados.
4. Atribui um responsável ou altera dados permitidos.
5. Acompanha os indicadores.

## Atividade

Para cada fluxo, desenhem:
- caminho normal;
- campos inválidos;
- usuário sem permissão;
- falha de conexão;
- tentativa de executar a mesma ação mais de uma vez.
