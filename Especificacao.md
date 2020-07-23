
[Código de exemplo desta página](https://github.com/dn32/dn32.infra.exemplos/tree/master/050-Especificacao)

#### Especificação ou Specification é um padrão de projeto que separa o código de especificação de consulta do repositório, de forma a organizar melhor as regras de negócio da aplicação

A arquitetura possui um modelo customizado de especificação que fornece duas implementações básicas.

Basicamente, o que se faz é criar especificações de consulta para cada necessidade de consulta do sistema e reutiliza-las sempre que necessário.

Especificações podem ser utilizadas à partir do *Controller* ou do *Serviço*.

##### A implementação padrão é como código abaixo:

```CSharp
public class ClientePorEmailSpec : DnEspecificacao<Cliente>
{
    public string Email { get; set; }

    public ClientePorEmailSpec AdicionarEmail(string email)
    {
        Email = email.ToLower();
        return this;
    }

    public override IQueryable<Cliente> Where(IQueryable<Cliente> query) =>
        query.Where(x => x.Email.ToLower() == Email);

    public override IOrderedQueryable<Cliente> Order(IQueryable<Cliente> query) =>
        query.OrderBy(x => x.Nome);
}
```
Ao implementar a classe *DnSpecification<T>*, deve-se informar a entidade para a qual se deseja uma especificação. No exemplo acima *Cliente* é a entidade.

**ClientePorEmailSpec** agora é a especificação de como se consulta no banco de dados a entidade *Cliente* por meio do e-mail.

Eventuais parâmetros necessários para a especificação **não devem ser passados no construtor** e sim por meio de um método criado para este propósito como no exemplo *AdicionarEmail*.

O método *Where* é de implementação obrigatória e deve nesse caso retornar a expressão Iqueryable que especifica a consulta desejada.
O método *Order* é de implementação obrigatória e deve nesse caso retornar a expressão IOrderedQueryable que especifica a ordem desejada para o retorno da consulta.

Após a criação dessa classe, usa-se no controlador ou serviço da seguinte forma:

```CSharp
[Route("/api/[controller]/[action]")]
public class ClienteController : DnController<Cliente>
{
    [HttpGet]
    public async Task<Cliente> BuscarPorEmail(string email)
    {
        var spec = CriarEspecificacao<ClientePorEmailSpec>().AdicionarEmail(email);
        return await Servico.PrimeiroOuPadraoAsync(spec);
    }
}
```
_`PrimeiroOuPadraoAsync` é um método nativo da arquitetura que retorna apenas o primeiro registro encontrado, ou null caso não encontre nenhum registro. Ha vários outro métodos como esse em [DnServico](DnServico)._

---
##### A segunda forma de implementação é para cenários em que o retorno é diferente da entidade do escopo principal.
Para tal vamos ver dois exemplos:

```CSharp
public class NomeDoClientePorEmailSpec : DnEspecificacaoAlternativa<Cliente, string>
{
    public string Email { get; set; }

    public NomeDoClientePorEmailSpec AdicionarEmail(string email)
    {
        Email = email.ToLower();
        return this;
    }

    public override IQueryable<string> Where(IQueryable<Cliente> query)
    {
        return query
                    .Where(x => x.Email.ToLower() == Email)
                    .Select(x => x.Nome);
    }

    public override IOrderedQueryable<string> Order(IQueryable<string> query) => query.OrderBy(x => x);
}
```

```CSharp
[Route("/api/[controller]/[action]")]
public class ClienteController : DnController<Cliente>
{
    [HttpGet]
    public async Task<string> NomeDoClientePorEmail(string email)
    {
        var spec = CriarEspecificacao<NomeDoClientePorEmailSpec>().AdicionarEmail(email);
        return await Servico.PrimeiroOuPadraoAlternativoAsync(spec);
    }
}
```
Note que o exemplo acima é muito parecido com o anterior, mas dessa vez retornamos apenas o Nome do cliente.

Agora o `NomeDoClientePorEmailSpec` herda de **DnEspecificacaoAlternativa** que exige dois parâmetros. O tipo de entidade de consulta e o tipo de retorno. O tipo de retorno pode ser um objeto complexo, ou um tipo primitivo como o do exemplo.

O método `Where` agora deve retornar `IQueryable<string>` e um `Select(x => x.Nome)` foi adicionado para oferecer isso.

Observe ainda que desta ver, usamos o `PrimeiroOuPadraoAlternativoAsync` no controller. Sempre que o tipo de retorno for diferente da entidade do escopo principal, um método _Alternativo_ deve ser utilizado para que a arquitetura consiga indicar que o tipo de retorno será diferente.

---
##### O último exemplo mostra uma forma mais complexa de implementação:

```CSharp
public class ClienteComEnderecoSpec : DnEspecificacaoAlternativa<Cliente, ClienteComEnderecoViewModel>
{
    public override IQueryable<ClienteComEnderecoViewModel> Where(IQueryable<Cliente> query)
    {
       var enderecos = ObterEntidade<Endereco>();

        return query
            .Join(enderecos, cliente => cliente.Id, endereco => endereco.ClienteId, (cliente, endereco) =>
                new ClienteComEnderecoViewModel
                {
                    Nome = cliente.Nome,
                    Endereco = endereco.Rua + " " + endereco.Numero
                });
    }

    public override IOrderedQueryable<ClienteComEnderecoViewModel> Order(IQueryable<ClienteComEnderecoViewModel> query) => query.OrderBy(x => x.Nome);
}
```

Para este exemplo criamos a view model:
```CSharp
public class ClienteComEnderecoViewModel
{
    public string Nome { get; set; }
    public string Endereco { get; set; }
}
```
E a entidade:
```CSharp
public class Endereco: DnEntidade
{
    [Key]
    public int Id { get; set; }

    public int ClienteId { get; set; }
    
    public string Rua { get; set; }
    
    public int Numero { get; set; }
}
```
E então chamamos da seguinte forma

```CSharp
public class ClienteController : DnController<Cliente>
{
    [HttpGet]
    public async Task<List<ClienteComEnderecoViewModel>> ListarClientesComEnderecos()
    {
        var spec = CriarEspecificacao<ClienteComEnderecoSpec>();
        return await Servico.ListarAlternativoAsync(spec);
    }
}
```

Note que o exemplo acima é parecido com o anterior, mas dessa vez retornamos *ClienteComEnderecoViewModel*.

Agora o **ClienteComEnderecoSpec** recebe `ClienteComEnderecoViewModel` como segundo parâmetro e o retorno de `Where` é `IQueryable<ClienteComEnderecoViewModel>`.

Observe ainda que por meio da instrução `var enderecos = ObterEntidade<Endereco>();` conseguimos obter a referência ao registros de *Endereco*, o que nos permite fazer Join durante nossas especificações Linq.

O sql resultante da operação de consulta acima é o seguinte:

````SQL
SELECT "c"."Nome", ("e"."Rua" || ' ') || CAST("e"."Numero" AS TEXT) AS "Endereco"
FROM "Cliente" AS "c"
INNER JOIN "Endereco" AS "e" ON "c"."Id" = "e"."ClienteId"
ORDER BY "c"."Nome"
````

---

**Muito Importante:** Jamais execute uma operação de materialização, como `First`, `FirstOrDefault`, ou `ToList` dentro de uma especificação, pois toda especificação é traduzida em linguagem de consulta e executada no banco de dados. Uma materialização nesse ponto degradaria a performance de forma drástica.
