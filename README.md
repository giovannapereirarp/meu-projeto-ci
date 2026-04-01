# Validação Parte 3

A saída do comando `act -l` mostrou:

Stage 0:
- setup-e-lint

Stage 1:
- testes-unitarios
- scan-de-seguranca

Stage 2:
- build-e-deploy

Isso comprova que o DAG foi configurado corretamente utilizando a propriedade `needs`.

---

# Validação Parte 4

É possível comprovar que os jobs "testes-unitarios" e "scan-de-seguranca" rodaram em paralelo pois, durante a execução com o act, ambos iniciaram após o término do job "setup-e-lint" e suas execuções apareceram simultaneamente no terminal, cada um sendo executado em containers Docker diferentes.

Isso demonstra que não há dependência entre eles, permitindo execução paralela.
