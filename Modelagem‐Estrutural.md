# Modelagem Estrutural

## Diagrama de Classes

Usuario: representa os usuários do sistema.

Item: representa os objetos/serviços cadastrados.

Proposta: entidade principal da negociação (com autorrelacionamento para contrapropostas).

Historico: registra a auditoria das trocas de status.

Avaliacao: armazena notas e comentários após a conclusão.

Status (Enum): lista de estados possíveis no modelo conceitual.