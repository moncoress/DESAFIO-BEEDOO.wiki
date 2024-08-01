Redirecionamento: [Tabela de Casos de Teste](https://github.com/moncoress/DESAFIO-BEEDOO/blob/main/README.md#2%EF%B8%8F%E2%83%A3-tabela-de-casos-de-teste-e-evid%C3%AAncias-em-v%C3%ADdeo)

## Desenvolvendo os CTs
Para otimizar o tempo, foi utilizada a técnica de Partição de Equivalência (também conhecida como teste de caixa preta) na realização dos testes exploratórios. Essa abordagem reduziu o número de casos de teste a um nível gerenciável, garantindo uma cobertura completa.

### No que consiste a partição de equivalência?

- É um método que não requer conhecimento dos caminhos internos, estrutura ou implementação do software, o que o tornou adequado nesse contexto. 
- Ele orienta escolher **subconjuntos de testes** que encontrarão mais defeitos, do que um número equivalente de testes criados aleatoriamente.
- Os casos de teste devem cobrir todas as partições identificadas (incluindo partições **inválidas**) usando um valor de cada partição.

---

### Suponhamos que existam essas três Regras de Negócio ao cadastrar um novo curso na Beedoo:

1. O campo "Descrição do Curso" deve ter entre 100 a 400 caracteres;
2. Não podemos ultrapassar o limite de caracteres.
3. O sistema não pode aceitar o cadastro com menos de 100 caracteres no campo "Descrição do Curso".

**Exemplo:**

Caso de Teste | Entrada | Saída Esperada
-- | -- | --
CT1 | caracteres = 10 | Não deve salvar
CT2 | caracteres = 200 | Deve salvar
CT3 | caracteres = 600 | Não deve salvar
>

---

### Conclusão:
Se um caso de teste em uma classe de equivalência encontrar um defeito, é provável que todos os casos de teste na mesma classe também detectem o mesmo defeito. Da mesma forma, se um caso de teste em uma classe de equivalência não detectar um defeito, a probabilidade de que nenhum outro caso de teste na mesma classe encontre um defeito é maior.