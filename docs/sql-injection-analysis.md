Análise de Vulnerabilidade: SQL Injection
1. Contexto
Este documento apresenta uma simulação educacional e controlada de análise de vulnerabilidade realizada pelo GuardAI.

O cenário utiliza um trecho de código inseguro que constrói uma consulta SQL por meio da concatenação direta de uma entrada fornecida pelo usuário.

2. Código analisado
usuario = input("Informe o nome do usuário: ")

consulta = "SELECT * FROM usuarios WHERE nome = '" + usuario + "'"

cursor.execute(consulta)
3. Vulnerabilidade identificada
O código apresenta uma possível vulnerabilidade de SQL Injection.

A entrada fornecida pelo usuário é concatenada diretamente à consulta SQL, permitindo que seu conteúdo altere a estrutura lógica da instrução enviada ao banco de dados.

4. Evidência técnica
O valor da variável usuario é inserido na consulta sem parametrização:

consulta = "SELECT * FROM usuarios WHERE nome = '" + usuario + "'"
Não existe separação segura entre a instrução SQL e o dado fornecido pelo usuário.

5. Classificação
Vulnerabilidade: SQL Injection
OWASP Top 10: A03:2021 – Injection
CWE: CWE-89
Severidade estimada: Alta
Probabilidade de exploração: Alta, caso o campo esteja acessível a usuários não confiáveis
A severidade pode variar conforme as permissões da conta utilizada no banco de dados, os dados acessíveis e os controles adicionais existentes.

6. Impactos potenciais
A vulnerabilidade pode permitir:

Acesso não autorizado a informações
Exposição de dados sensíveis
Alteração ou exclusão de registros
Contorno de controles de autenticação
Comprometimento da integridade dos dados
Impacto sobre a disponibilidade da aplicação
7. Código corrigido
O código deve utilizar uma consulta parametrizada:

usuario = input("Informe o nome do usuário: ")

consulta = "SELECT * FROM usuarios WHERE nome = %s"

cursor.execute(consulta, (usuario,))
A sintaxe do marcador pode variar conforme o driver utilizado para conexão com o banco de dados.

8. Recomendações
Substituir concatenações por consultas parametrizadas.
Aplicar o princípio do menor privilégio à conta do banco.
Validar entradas conforme o formato esperado.
Não apresentar erros detalhados do banco aos usuários.
Registrar e monitorar tentativas anormais de consulta.
Revisar outros pontos da aplicação que constroem consultas SQL.
Realizar testes de segurança após a correção.
9. Validação da correção
Após implementar a consulta parametrizada:

Executar testes em ambiente controlado.
Confirmar que entradas são tratadas somente como dados.
Verificar os logs da aplicação e do banco.
Confirmar que as consultas continuam funcionando.
Realizar uma nova revisão do código.
10. Conclusão
A análise identificou uma possível vulnerabilidade de SQL Injection causada pela concatenação direta de entrada não confiável.

A principal correção é utilizar consultas parametrizadas, combinadas com privilégio mínimo, validação de entradas, tratamento seguro de erros e monitoramento.
